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


