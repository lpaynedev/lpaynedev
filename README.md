# Luke Payne

**Backend software engineer · Python, FastAPI, TypeScript and Node.js**

At ADNET Systems, I built and tested Python backend services and APIs. At Verint, I shipped customer-facing features for a B2B SaaS product and made legacy code easier to maintain. My earlier work included Python data pipelines and C++ simulation software.

I’m based in Virginia and looking for a fully remote U.S. engineering role without required travel.

[Résumé](https://lukepayne.web.app/resume/) · [Portfolio](https://lukepayne.web.app/) · [LinkedIn](https://www.linkedin.com/in/lukepaynesci/) · [Project index](https://github.com/lpaynedev/lpaynedev/blob/main/PROJECTS.md)

## Independent projects

**[Earth Science Dataset Search](https://github.com/lpaynedev/NASA_CMR_AGENT)** · Python, FastAPI

How should a search API behave when its upstream catalog is slow or unavailable? I built an independent prototype that turns questions into searches of public Earth science metadata. It caches collection lookups, retries failed requests and opens a circuit breaker after repeated failures. [Read the client](https://github.com/lpaynedev/NASA_CMR_AGENT/blob/main/cmr_agent/cmr/client.py) · [Inspect the tests](https://github.com/lpaynedev/NASA_CMR_AGENT/tree/main/tests)

**[Fuguely](https://lukepayne.web.app/projects/fuguely/)** · TypeScript, Next.js, Firestore

When a student cancels one lesson, the teacher should be able to offer that slot without disturbing next week’s booking. I separated single cancellations from changes to the recurring series in this scheduling prototype. The [case study](https://lukepayne.web.app/projects/fuguely/) explains the workflow. The current source is private.

**[LLM Tool Calling Lab](https://github.com/lpaynedev/llm-tool-calling-lab)** · Python, Ollama, scikit-learn

I tested whether asking a local model to plan before using tools improved its answers. Both prompts passed structural checks in 40 of 48 conversations. After checking the answers against the evidence, the baseline passed **33/48** and the planning version **31/48**. The comparison used 24 synthetic datasets, repeated runs and unblinded AI review. [Read the results](https://github.com/lpaynedev/llm-tool-calling-lab/blob/v0.1.0/RESULTS.md) · [Inspect the experimental release](https://github.com/lpaynedev/llm-tool-calling-lab/releases/tag/v0.1.0)
