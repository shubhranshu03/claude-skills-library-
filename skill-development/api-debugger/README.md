# API Debugger

Systematically diagnose and fix failing API requests.

## What It Does

This skill analyzes API requests, headers, and responses to pinpoint the exact cause of HTTP errors, CORS issues, or malformed payloads, providing an actionable fix and a cURL command for verification.

## Tasks It Handles

- Debugging 4xx and 5xx HTTP errors
- Resolving CORS issues
- Fixing authentication (JWT/OAuth) failures
- Correcting malformed JSON payloads

## Inputs

| Input | Required | Default |
|---|---|---|
| API endpoint (URL/Method) | Yes | — |
| Request data (Headers/Body) | Yes | — |
| Error message/response | Yes | — |
| Client/Server code | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
