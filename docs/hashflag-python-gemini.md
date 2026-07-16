# Google Gemini Integration

> **The bar:** you can wire a real endpoint to Gemini and get back text, streamed tokens, validated JSON, or a read of an image, a PDF, or a video — and when Gemini calls a tool you wrote, you handle it without the whole thing falling over.

Most of what you build from here forward has an AI model sitting somewhere in the request path. That model is not magic and it is not a chatbot toy. It is an HTTP dependency with latency, cost, failure modes, and an output you cannot fully trust until you validate it. Treating it like any other service you have to babysit in production is the whole game.

This module walks Gemini from the first authenticated call to a multimodal endpoint that streams responses and reaches out to your own functions. Learn it the way you would learn any external system: know the knobs, know the costs, and know what happens when it hands you garbage.

## 17.1 Gemini API Fundamentals

*Objective: connect to a Gemini model and configure how it behaves.*

Gemini ships in variants, and picking the wrong one burns money and time. `Pro` is the heavyweight — deeper reasoning, higher cost, slower. `Flash` is the workhorse — fast and cheap, and good enough for the large majority of endpoints you will build. Default to Flash and only reach for Pro when a task genuinely needs the extra reasoning.

Authentication is an API key, which means it is a secret. It belongs in an environment variable, never in source, never in a commit. You configure a `GenerativeModel` once with the model name and your generation settings, then reuse it. Spinning up a fresh client per request is the same mistake as `new PrismaClient()` in every file — wasteful and sloppy.

The generation parameters control the shape of the output. `temperature` is the big one: low for deterministic, factual work; higher when you want variety. `top_p` and `top_k` narrow the pool of tokens the model samples from. Safety settings let you tune how aggressively Gemini blocks content — the gotcha is that overly strict defaults will silently refuse legitimate requests, so know they exist before you spend an hour debugging an empty response.

**Drill:**

- Load your key from an env var and configure a `GenerativeModel`
- Instantiate both a `Flash` and a `Pro` model and compare latency on the same prompt
- Set `temperature`, `top_p`, and `top_k` and watch the output change
- Inspect and adjust `safety_settings`

## 17.2 Text Generation

*Objective: generate text with Gemini across the calling patterns you will actually use.*

The basic call gives you text back. The first real decision is synchronous versus asynchronous — a blocking call is fine for a script, but inside a request handler serving users you want async so one slow model call does not tie up the whole worker.

Streaming is where the user experience lives. `generate_content_stream()` yields tokens as they are produced instead of making the user stare at a spinner for ten seconds. For any user-facing generation, stream it. Chat sessions carry context across turns so the model remembers what was said earlier, and system instructions set the model's role and rules up front instead of you re-explaining in every prompt.

Tokens are money. Every request and response is billed by token count, so `count_tokens()` before you send is how you estimate cost and stay inside limits. The classic self-taught mistake is shipping a feature that works great in testing and then watching the bill explode because nobody counted tokens on real traffic.

**Drill:**

- Generate text synchronously, then convert the call to async
- Stream a response with `generate_content_stream()`
- Start a chat session and hold context across several turns
- Set a system instruction to fix the model's role
- Call `count_tokens()` and estimate the cost of a request

## 17.3 Structured Output

*Objective: get reliable, validated JSON out of Gemini instead of prose you have to parse.*

When your code needs data — not a paragraph — you tell Gemini to return JSON by setting `response_mime_type` to `'application/json'`. That alone stops the model from wrapping the answer in chatty markdown. Pairing it with a `response_schema` defined as a Pydantic model constrains the shape so the fields you expect are the fields you get.

Constrained does not mean guaranteed. The model can still hand back something that fails validation, so you parse the response through your Pydantic model and catch the error rather than assuming success. This is the same discipline as validating an API request body — you never trust input just because it usually looks right.

Fallback strategies are the part beginners skip. When validation fails, decide up front what happens: retry with a tighter prompt, return a safe default, or surface a clean error to the caller. A structured-output feature without a fallback path is a production incident waiting for its moment.

**Drill:**

- Set `response_mime_type` to `'application/json'`
- Define a `response_schema` with a Pydantic model
- Validate the response and catch schema validation errors
- Write a fallback path for when validation fails

## 17.4 Multimodal Capabilities

*Objective: process images, documents, video, and audio — not just text.*

Gemini takes more than strings. You can hand it an image and ask what is in it, feed it a PDF or document and have it pull out structured facts, or pass video and get a description of what happens across frames. Audio transcription turns speech into text you can then process like any other input.

The reason this matters on real projects is that the messy inputs users actually have — a scanned form, a screenshot, a recorded call — become things your code can reason about without a separate OCR or transcription service bolted on. One model, several input types.

Combining modalities is where it gets powerful and where costs climb. You can send an image and a question together, or a document plus instructions. The gotcha is size: media eats tokens fast, so count them and lean on `Flash` unless the task truly needs `Pro`.

**Drill:**

- Send an image and ask the model to describe it
- Process a PDF or document and extract structured fields
- Pass a video and summarize what happens
- Transcribe an audio clip
- Combine an image and a text prompt in one request

## 17.5 Function Calling

*Objective: let Gemini call your own tools to reach data and actions it cannot see on its own.*

Function calling is how the model reaches outside itself. You write function declarations — name, description, parameters — that tell Gemini what tools exist. When a prompt needs one, the model does not run your code; it returns a structured request saying "call this function with these arguments." Your job is to handle that call, run the real function, and feed the result back so the model can finish its answer.

Real assistants need more than one tool, so multi-tool orchestration and parallel calling matter: Gemini can ask for several functions at once, and you dispatch them together instead of one slow round trip at a time. Think of the declarations as a menu — the model picks, you cook.

Error handling is non-negotiable here. Your function can fail, the arguments can be wrong, an external service can time out. When it does, you return that failure to the model cleanly so it can recover or explain, rather than crashing the whole exchange. A tool that has no failure story will take the endpoint down with it.

**Drill:**

- Write a function declaration with typed parameters
- Detect a function-call request and dispatch the real function
- Feed the function result back and get a final answer
- Orchestrate multiple tools and handle parallel calls
- Return tool errors to the model gracefully

## 17.6 Hands-On Lab: Multimodal Assistant

*Objective: build an assistant endpoint that accepts multiple input types, calls your tools, and streams its answers.*

!!! tip "What you ship"
    A working assistant endpoint that ties the whole module together:

    - A multimodal endpoint that accepts text plus at least one of image, PDF, or audio
    - Function calling wired in so the assistant can answer data queries against a tool you wrote
    - Streaming responses so the caller sees tokens as they arrive, not after a long wait
    - Graceful error handling across the board — bad input, failed tool calls, and schema validation failures all return clean errors instead of crashing

!!! note "On the VWC codebase"
    This module teaches Gemini through Python and the App Router patterns common in AI tutorials. The Vets Who Code production app runs the **Pages Router**, so when you bring these ideas home, an AI endpoint lives in `src/pages/api/` as a Pages Router API handler rather than an App Router route handler, and any server-side data the model needs is fetched through `getServerSideProps` or `getStaticProps` — not React Server Components. Keep secrets like the Gemini API key in environment variables, and wrap the handler with the RBAC helpers the same way you would any other API route.
