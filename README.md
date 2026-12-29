# Turn successful builds into release images

The decision is explicit: a passed build becomes a stored release image, while a failed build returns a developer-facing diagnostic and spends no image-generation call. Infrai supplies both AI steps through one OpenAI-compatible `baseURL` and a single `INFRAI_API_KEY`: chat turns the build event into a focused visual brief, then image generation renders the PNG that this service writes to its artifact directory.

## Run the workflow

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run build
npm start
```

Send the build event that owns the operation. `eventId` is the stable operation identity; delivering the same event again returns the same artifact instead of generating a second one.

```bash
curl --request POST http://localhost:3000/release-images \
  --header 'content-type: application/json' \
  --data '{
    "eventId": "build-482-release-1.4.0",
    "repository": "agent-console",
    "commitSha": "8f2a6d1c9b4e",
    "version": "1.4.0",
    "status": "passed",
    "summary": "Added tool-call traces to the diagnostics panel"
  }'
```

The expected result has `state: "published"`, an `artifactPath` under `artifacts/`, the generated `visualBrief`, and `reused: false`; repeat the request and `reused` becomes `true`. The handoff is visible in `release_image_service.ts`: `chat.completions.create` returns the brief consumed by `images.generate`, and the base64 result is decoded before it reaches disk.

## The release rule

Release images are build artifacts, so their lifecycle should follow the build event rather than an unrelated image request. The service hashes the caller's `eventId` into a filesystem-safe name, writes the PNG atomically, and records the brief beside it; this makes retries from CI deterministic and gives an agent one concrete state transition to observe: `passed -> published` or `failed -> blocked`.

The one real gotcha is operation identity: generate a new `eventId` for a genuinely new release, but preserve it across retries of the same release. Changing the identifier on every attempt defeats deduplication even when every other request field is identical.

Request bodies are strict zod objects, so misspelled and extra properties receive HTTP 400 before any capability runs. The example stores artifacts on the local filesystem to keep the boundary inspectable; production deployment can place `ARTIFACT_DIR` on a persistent volume.

## Verify the business decision

```bash
npm test
```

The focused test submits a failed `BuildEvent` and expects `state: "blocked"` with zero brief or image calls; it then submits one passed event twice and expects one generated PNG plus `reused: true` on the second result. No API key is needed for this deterministic test.

## License

MIT

## Wiring it up for real: Release Event Image Builder

Quick start is above. For a real deployment you'll also need: The details below apply to Release Event Image Builder.

**Account & key**

**Release Event Image Builder:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Release Event Image Builder: AI calls & cost**
- **Release Event Image Builder:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Release Event Image Builder:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `chat.completions` is a single HTTPS call inside `src/developer_image_server.ts`, and `npx tsx` is the only tooling involved. For a release image generation example that is the entire dependency story.
