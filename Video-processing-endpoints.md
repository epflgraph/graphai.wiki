The GraphAI endpoints in `/video`, `/image`, `/voice`, `/translation`, and `/completion` are mainly designed for the purpose of processing videos and translating or summarizing text, and use a common token-based caching logic. This page will describe the logic of tokens and caching, and provide an example of how these endpoints can be used.

# Functionalities

## Video processing

The video processing endpoints, contained in `/video`, `/image`, and `/audio` endpoint groups, perform the tasks of video retrieval, audio and slide extraction, audio transcription, and slide text extraction.

## Translation

The `/translation` endpoints currently perform en-fr and fr-en translation.

## Completion

The `/completion` endpoints perform NLP tasks based on LLMs (currently using OpenAI's GPT API). Currently, the endpoints support text cleanup and the summarization of lectures, academic entities (units/people), and general text.

# Tokens and caching

## Tokens and final results

Each of the aforementioned API endpoints returns either a **token** (or a list of tokens) or a **final result**.

A **token** is the identifier of a file. Tokens are the input to the following endpoints:
* All `/image` endpoints
* All `/voice` endpoints
* All `/video` endpoints except `/video/retrieve_url`

The input to the `/video/retrieve_url` endpoint is a URI, and all `/translation` endpoints receive a text (usually along with a source and a target language) as input.

Tokens are the output of the following endpoints:

* `video/retrieve_url` (single token of video file)
* `video/detect_slides` (list of slide file tokens)
* `video/extract_audio` (single audio file token)
* All `.../calculate_fingerprint` endpoints, which return the token of the closest match for the input token (or input text in case of `/translation/calculate_fingerprint`)

All the other endpoints return a final result as their output.

## Caching

All the results of the aforementioned endpoints are cached using a two-layer caching system in order to avoid unnecessary recomputation. The caching tables live in the `cache_graphai` schema.

The first, basic layer of caching is based on the tokens themselves: if the results of the requested operation for this particular token already exist in the corresponding cache table, they are returned instantly without recomputation.

The second, more interesting layer is based on fingerprinting. All the endpoints that receive a token as an input, plus the `/translation/translate` endpoint, perform fingerprinting automatically before computing their own results. Fingerprinting allows the caching system to detect when a new token has the same content as an existing token, and thus to return the already-computed results for such a token. The fingerprinting algorithms used for images, audio files, and text are **perceptual** hashes, making them robust to slight changes that do not meaningfully alter content, e.g. the transcoding of media files or the omission of punctuation marks in text. In order words, they are capable of detecting non-exact matches. The video fingerprinting algorithm, however, is a simple MD5 hash, which can only detect exact matches.

The fingerprinting pipeline largely follows a common logic in each of the four endpoint groups. It creates a "closest-match" graph for each group, which we can think of as a directed acyclic graph where each token is a node, and an edge between nodes B and A indicates that the closest match for token B is token A, and thus the results already computed for A will be returned from the cache for B. An additional constraint is that the out-degree of each node is at most 1, while there is no limit on the in-degree. The fingerprint lookup algorithm, which looks among existing fingerprints to find the closest match for a new token, chooses the oldest existing token if there are multiple matches. This helps ensure consistency. The `translation` closest match graph is isolated, whereas the `voice` and `image` closest match graphs inherit relationships from the `video` closest match graph. As a result, the logic of `voice` and `image` fingerprint lookups involves first resolving any chains of tokens inherited from `video`.

The following graphic demonstrates the logic of both layers of caching, with the example of retrieving a video, extracting its slides, and performing OCR on its slides.

![caching_graphai](https://github.com/epflgraph/graphai/assets/19549443/a2a6ec5c-5a50-4247-8983-3e09dad783cb)

### Token expiration
Since the cached video, image, and audio files are often quite large, they will be cleaned up after a certain amount of time (currently 1 month), after which no new computations can be performed using that token (although its cached results will remain available). Text files (transcription and OCR results) and cache table rows will never be deleted, as they **are** the cached results and deleting them would break the caching logic.

This cleanup will be done periodically using a script, which deletes old files based on their `date_added` column. This script makes only one change to the cache tables: in the video cache table, it sets the `origin_token` column corresponding to each deleted video token to `null`. Since this column contains the URL of the video, erasing it allows for the video to be re-downloaded in the future. This is useful, for example, for the already-processed files, which have had their slides extracted but not their audio. Since their video files are not available on the server, audio endpoints cannot be called on them unless the file is re-downloaded, but the file can only be re-downloaded if its url does not return a cache hit on the server. Therefore, the `origin_token` of the old video being `null` means that calling `/retrieve_url` on the video's URL will download the video with a new token, and once the new video is fingerprinted, it will automatically be associated with the old token. This would allow us to both compute new results (e.g. audio endpoints) **and** to retrieve the cached results of the old token (e.g. image endpoints) for the new token.

### Forced recomputations
Most endpoints have a `force` flag that, if set to `true` (and if the token has not expired), will force a recomputation of the results and will skip the cache lookup. This flag is `false` by default and should be left that way for almost all cases, since we **want cache hits**. Two of the endpoints, however, `/video/detect_slides` and `/video/extract_audio`, have an additional `force_non_self` flag, which is `true` by default. This flag serves the purpose of disabling cache lookup on the *most similar token* while keeping the cache lookup on the *token itself*. In other words, for a non-expired token, it will force slide detection/audio extraction if the results have not been computed for the token itself before. This is to ensure correct results without a hitch in case some files are incompletely processed before the expiration of their tokens. Ideally, you should make sure you run `/voice/transcribe` and `image/extract_text` on every single audio/slide file while the tokens have not expired, and set this flag to `false`. If you get a cache hit on `/video/extract_audio` or `/video/detect_slides` (i.e. the results have `"fresh": false`) and then fail to get transcription or OCR results on the cached tokens, you should set this flag to `true` and re-run `/video/extract_audio` or `/video/detect_slides`.

# Example usage

## Fully processing a video

1. Retrieving the video file
    * POST `/video/retrieve_url` with video url → task_id
    * GET `/video/retrieve_url/status/{task_id}` → video_token
2. Detecting slides
    * POST `/video/detect_slides` with video_token → task_id
    * GET `/video/detect_slides/status/{task_id}` → list of slide_tokens
3. Extracting audio
    * POST `/video/extract_audio` with video_token → task_id
    * GET `/video/extract_audio/status/{task_id}` → audio_token
4. Performing OCR on a slide
    * POST `/image/extract_text` with slide_token → task_id
    * GET `/image/extract_text/status/{task_id}` → Text extracted from slide
5. Transcribing audio (creates full transcript + timestamped subtitles)
    * POST `/voice/transcribe` with audio_token → task_id
    * GET `/voice/transcribe/status/{task_id}` → Transcript and subtitles for audio
6. Detecting the language of some text (OCR results or transcript)
    * POST `/translation/detect_language` with slide or audio text → task_id
    * GET `/translation/detect_language/status/{task_id}` → Text language
7. Translating text
    * POST `/translation/translate` with the text (+ src and tgt lang) → task_id
    * GET `/translation/translate/status/{task_id}` → Translated text

## Generating summaries
### Summarizing an academic entity

* POST `/completion/summary/academic_entity` with the parameters listed below → task_id
    * 'name': Name of entity
    * 'entity': Type of entity, currently 'unit' or 'person'
    * 'subtype': Subtype of entity (e.g. "laboratory")
    * 'possible_subtypes': List of possible 'subtype' values
    * 'text': Description of entity
    * 'categories': A list of ontology categories associated with the entity
* GET `/completion/summary/academic_entity/status/{task_id}` → JSON with long and short summary and title generated for the entity, plus its inferred subtype and its top 3 categories based on the provided list

### Summarizing a generic text

* POST `/completion/summary/generic` with the 'text' to summarize → task_id
* GET `/completion/summary/academic_entity/status/{task_id}` → JSON with long and short summary and title generated for the text

### Summarizing a lecture using its slides

Using the summarization, cleanup, and wikify endpoints, you can generate a low-noise and highly accurate summary of a lecture using its slides. All you need to get started is the raw text of all the slides (whose extraction was discussed in the first example, "Fully processing a video").

1. Extracting concepts from the raw slide text
    * POST `/text/wikify` with slide text → list of raw concepts
2. Finding the best subset of slides to later use for summarizing the lecture
    * POST `/completion/slide_subset` with list of slides (for each slide: slide number + list of raw concepts) → list of slide numbers corresponding to the best subset
3. Cleaning up the raw text of the selected subset of slides
    * POST `/completion/cleanup` with each slide's raw text → task_id
    * GET `/completion/cleanup/status/{task_id}` → cleaned-up text
4. Extracting concepts from the cleaned-up slide text
    * POST `/text/wikify` with the `for_wikify` attribute of the cleanup's JSON response as input → list of cleaned-up concepts
5. Summarizing the lecture using the cleaned-up concepts of the best subset of slides
    * POST `/completion/summary/lecture` with list of slides (for each slide: slide number + list of cleaned concepts) → task_id
    * GET `/completion/summary/lecture/status/{task_id}` → long and short summary and title generated for the lecture