The GraphAI endpoints in `/video`, `/image`, `/voice`, and `/translation` are primarily designed for the purpose of processing videos and use a common token-based caching logic. This page will describe the logic of tokens and caching, and provide an example of how these endpoints can be used.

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

# Example usage

1. Call /video/retrieve_url with video url → video_token
2. Call /video/detect_slides with video_token → list of slide_tokens
3. Call /video/extract_audio with video_token → audio_token
4. Call /image/extract_text with slide_token → Text extracted from slide
5. Call /voice/transcribe with audio_token → Transcript and subtitles for audio
6. Call /translation/detect_language with slide or audio text → Text language
7. Call /translation/translate with the text (+ src and tgt lang) → Translated text