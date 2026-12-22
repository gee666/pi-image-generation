## Summary
- Generate and reference-edit raster artwork inside Pi, saving original PNGs and returning previews.
- Default to the Codex subscription; explicit settings select an OpenAI provider or paid API key without fallback.
- Gate `image_gen` and the `imagegen` skill on credentials and trusted-project settings.
- Use Pi lifecycle, tool, credential, branch-history, image-resize, and file-mutation APIs.
- No internal Pi imports; low-level exported helpers and session/tool-result shapes remain compatibility risks.
- The undocumented ChatGPT image backend, provider auth changes, and live model behavior are the main weak points.

## Intent
Keep image creation and iterative edits in the current conversation, regardless of
its model provider. Reuse originals (not previews), preserve PNG alpha, and never
overwrite an existing artifact. Do not silently switch accounts, retry billable
requests, or substitute SVG/code for requested raster artwork.
History: initial subscription tool/skill (629324c), configurable credentials and
trust-aware whole-file overrides (3e2d6b9), host peer dependencies (68d2aed).

## Pi integration (public APIs)
The package manifest loads `src/index.ts`; the skill is discovered dynamically.
`session_start`, `registerTool`, and `resources_discover` control availability.
Tool schemas use TypeBox's JSON Schema subset, validated/coerced by Pi's
pi-schema validator. Context supplies cwd, project trust, warnings,
`modelRegistry.getProviderAuthStatus/getProviderAuth/getProvider`, and
`sessionManager.getBranch()`. Pi owns OAuth refresh, locking, and persistence.
Root exports `readStoredCredential`, `getAgentDir`, `CONFIG_DIR_NAME`,
`resizeImage`, and `withFileMutationQueue` support auth, settings, previews,
and exclusive output writes. `/reload` refreshes tool/skill availability.

## Internal Pi APIs
No private/deep imports or undocumented internal Pi APIs are used by runtime code.
Some root-exported helpers above have little narrative documentation; track their
signatures and behavior. Recent-image selection relies on session entry shapes
and this extension's `toolResult.details.savedPath` convention.
Tests additionally use exported SDK loaders, sessions, runtimes, and runners.

## Weak points
ChatGPT `/backend-api/codex/images/*` is an undocumented external backend, not a
Pi internal API. JWT routing claims and provider origin/auth resolution can change.
Paid requests use fixed OpenAI Images endpoints; there is no service fallback.
Compaction may remove recent references; explicit artifact paths are safer.
Timeouts or transport failures can still consume allowance. Preview availability
depends on Pi resizing; the original file is the durable deliverable.

## Tests
`npm run test:evergreen` runs latest-Pi installation/typecheck, unit and integration
tests (`npm test`), then real-CLI e2e (`npm run test:e2e`). No lint is configured.
Existing tests protect credential isolation, trust, dynamic skill discovery,
request limits, branch selection, non-overwrite behavior, PNG bytes, and alpha.
`test/workflow.integration.test.ts` exercises real Pi loading and tool dispatch:
generate → recent-original edit, previews, retained originals, and fail-closed
settings changes/collisions before another upload.
`test/e2e/cli.test.ts` runs `$EVERGREEN_PI_BIN` (or `pi` on PATH), stdin ignored,
with `$EVERGREEN_E2E_MODEL`. It checks skill reading before tool use, generation,
recent-image editing, saved PNGs, and alpha. Model credentials/catalog are copied
to a disposable agent directory; model calls are live and sessions are retained
until cleanup. Only image responses are mocked: no image charges or quality test.

## Relevant changelog topics
Watch tool registration/dispatch and lifecycle ordering, resource discovery and
skill commands, project trust/config paths, provider credential resolution and
OAuth refresh, session branch/message formats, resizeImage, file mutation queues,
and CLI JSON events/model selection. Tested against Pi 1.11.0.

Pi 1.11.0 compatibility: typed image models, `imageModelOverrides`, and
API-based routing apply to Pi's own model requests; `image_gen` still uses fixed
OpenAI endpoints and explicit model IDs. The `read` tool's new source path is
display text; recent references use image blocks or `image_gen`'s saved path,
not that text. Pi owns auth checks and OAuth refresh across session replacement;
the tool resolves auth through the current context at execution time.

Pi 1.8.0 compatibility: the OpenRouter image API split and codemode image session
ID fix do not affect `image_gen`, which calls OpenAI endpoints directly. Pi owns
repeat Codex login; the extension resolves the stored credential through Pi.
`/tree` owns selection and summaries; recent-image lookup reads the resulting
active branch via `getBranch()`, including user and custom message images.

Pi 1.7.0 compatibility: `image_gen` makes direct OpenAI requests and does not
use `models.generateImages()`, so Radius support, OpenRouter sizing options,
and OpenRouter error/usage fixes do not change this tool. Pi's Kitty fix applies
to the display of native preview blocks without extension changes.

Pi 1.6.1 compatibility: named API-provider gating uses `configured`, not the
presence of a `stored` source. Failed stored `!command` auth disables availability;
Pi owns command retries through `/login`, and the extension does not cache status.
Codex thinking/websocket fixes and large-image session parsing remain host-owned.

Pi 1.6 compatibility: previews remain native image blocks; unsupported-image
warnings, Kitty redraws, and overlay placement belong to Pi, not this extension.
Conversation-model defaults, reasoning levels, and Codex maxTokens are host-owned;
image requests retain explicit image model selection and independent credentials.
Auth gating registers only this tool and never replaces the active tool list, so
other extension/MCP tools remain available. The real-loader test checks retention
of an unrelated tool with image generation both enabled and disabled.
