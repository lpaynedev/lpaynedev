# Project index

I’ve grouped my independent projects by the engineering problem they explore. Dates point to surviving implementation or release evidence. Several repositories received documentation and maintenance updates in September 2026, so the latest push can be much newer than the work.

[My profile](https://github.com/lpaynedev) · [Professional experience](https://lukepayne.web.app/resume/) · [Portfolio](https://lukepayne.web.app/)

## Backend and product engineering

| Work | What to inspect |
| --- | --- |
| [Fuguely](https://lukepayne.web.app/projects/fuguely/) · scheduling prototype | One cancellation opens a lesson slot while later bookings stay on the calendar. The [2022 availability work](https://github.com/lpaynedev/fuguely-site/commit/eaa7426372ca776efef8b9e6012d29cb1d69d40e) belongs to an earlier implementation. The case study describes the later private prototype. |
| [Dungeons Fortress Crawler](https://github.com/lpaynedev/Dungeons-Fortress-Crawler) · 2023 | A historical Discord prototype separates generated narration from Python game rules and persistent state. The README preserves a gameplay image. |
| [Smart Image Insights](https://github.com/lpaynedev/smart-image-insights) · 2025 | A TypeScript client reads detections and captions from a Python service. [Response tests](https://github.com/lpaynedev/smart-image-insights/blob/main/scripts/analysis-response.test.mjs) distinguish missing confidence from a real zero. |
| [Earth Science Dataset Search](https://github.com/lpaynedev/NASA_CMR_AGENT) · 2025 | Independent FastAPI prototype using NASA’s public metadata catalog. [Tests](https://github.com/lpaynedev/NASA_CMR_AGENT/tree/main/tests) cover caching, failure handling and fallback behavior. Results describe catalog records, not scientific measurements. |

## Applied AI and experiments

| Work | What to inspect |
| --- | --- |
| [AutoAgent](https://github.com/lpaynedev/AutoAgent) · 2025 | A local code-review prototype retrieves previous examples. [Vector tests](https://github.com/lpaynedev/AutoAgent/blob/main/tests/vector-store.test.cjs) exercise ranking and failure handling. This continues the earlier AutoCritic experiment. |
| [Brain in Computer](https://github.com/lpaynedev/BiC) · September 2026 | A small learner runs a [CPU demo](https://github.com/lpaynedev/BiC/blob/main/docs/PUBLIC_DEMO.md) without its tutor. The [controlled comparison](https://github.com/lpaynedev/BiC/blob/main/docs/SHARED_RATE_RESULTS.md) shows where unfamiliar combinations still failed. |
| [LLM Tool Calling Lab](https://github.com/lpaynedev/llm-tool-calling-lab) · September 2026 | The [v0.1.0 comparison](https://github.com/lpaynedev/llm-tool-calling-lab/blob/v0.1.0/RESULTS.md) separates successful tool calls from answers grounded in the results. |
| [Evolutionary Coding Lab](https://github.com/lpaynedev/evolutionary-coding-lab) · December 2026 | Run `python replay.py` to compare two saved word counters. One more practice check passes. Both versions pass the same eight held-out checks. |

For the site itself, see the [Next.js portfolio source](https://github.com/lpaynedev/portfolio-website).
