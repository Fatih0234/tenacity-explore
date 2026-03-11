# Tenacity Notes

**Mode:** fast exploration

## What This Library Is For

Tenacity adds retry behavior around code that can fail for temporary reasons.

Typical first uses:

- retrying flaky network or API calls
- handling short-lived rate limits or connection resets
- retrying until a function returns a usable result

It is a general-purpose retry library, so the same ideas work for normal functions, retry blocks, and async code.

## Why It Exists

Plain retry loops are easy to write badly. They tend to mix business logic with:

- how many times to try
- how long to wait
- which failures are retryable
- what should happen on the last failure

Tenacity exists to make that policy explicit and reusable. The official docs also note that it grew out of the older `retrying` project and adds newer functionality instead of keeping strict API compatibility.

## Mental Model

The first useful mental model is:

- your function does the work
- Tenacity wraps it with a retry policy
- the policy answers four questions:
  - when should retries stop?
  - how long should each wait be?
  - which exceptions or results should trigger another try?
  - what should happen after the final failed attempt?

For a fast first pass, think of Tenacity as "policy around a flaky operation."

## Core Concepts To Understand First

### 1. `@retry`

The decorator is the smallest way to make retry behavior real.

### 2. Stop conditions

`stop_after_attempt(...)` and `stop_after_delay(...)` are the beginner-friendly starting points.

### 3. Wait strategies

Tenacity lets you express fixed waits, exponential backoff, and jitter without hand-writing sleep loops.

### 4. Retry predicates

You can retry based on exceptions, results, or combinations of both.

### 5. Final-failure behavior and visibility

`reraise=True`, `statistics`, and callbacks such as `before_sleep` shape how retries are observed and how failures surface.

## Minimal Setup / Install Notes

Use `uv` for the first pass:

```bash
uv venv
source .venv/bin/activate
uv pip install tenacity
```

That is enough for the notebook examples in this lab.

## What To Ignore For Now

These are real features, but they are not needed for the first useful 5-10%:

- custom callback functions built around full `RetryCallState`
- patching retry behavior in tests with `retry_with(...)`
- disabling retries with `enabled=False`
- Trio, Tornado, and custom sleep functions
- generator-specific caveats

Async support matters, but the first pass can stay sync-first.

## Notebook Plan / Learning Flow

Use a self-contained notebook with one fake flaky operation:

1. explain why retries exist at all
2. show one minimal decorated function that fails twice and then succeeds
3. separate stop, wait, and retry decisions into named policy pieces
4. show a result-based retry example
5. show the `Retrying` iterator API to make attempt state visible
6. end with practical patterns, caveats, and one strong project direction

This keeps the notebook readable without support files.

## Support-File Strategy

No `repo_discovery.md` is needed for this lab because the official docs and the main official repository are already clear.

No `mini_project/` is needed either. Tenacity examples are short enough that the notebook can stay fully self-contained, which is better for a fast exploration.

No extra `data/` or `assets/` folder is justified.

## What The Learner Should Understand By The End

After the first pass, the learner should be able to say:

- I understand when Tenacity is more useful than a hand-written retry loop.
- I can define a basic retry policy with stop, wait, and retry conditions.
- I know how `reraise=True` changes the final error behavior.
- I know the difference between decorator-based retry and `Retrying`.
- I know where to look next in the official docs for async and callback-heavy cases.

## Project Ideas

Main project idea:

Wrap a small API client call with Tenacity so it:

- retries only on temporary network failures
- uses exponential backoff with jitter
- logs before sleeping
- raises the original exception after the last allowed attempt

This is a strong first project because it mirrors the kind of flaky boundary Tenacity is built for.

## Sources

Official docs:

- Tenacity docs home: <https://tenacity.readthedocs.io/en/latest/>
- API reference: <https://tenacity.readthedocs.io/en/latest/api.html>

Official repository docs and metadata:

- Tenacity repository: <https://github.com/jd/tenacity>
- Main docs source / README path: <https://github.com/jd/tenacity/blob/master/doc/source/index.rst>

These are the main sources for this lab. Start with the docs home page examples, then use the API reference when you want the exact predicate or wait helper names.
