# ReelProfileAPI

**ReelProfileAPI** is a structured public Instagram Profile and Reels metadata JSON API (Phase 0 pre-launch specification). Every endpoint separates slow-changing **Profile Objects** (`GET /v1/instagram/profile`) from high-velocity **Reels Objects** (`GET /v1/instagram/reels`), joined deterministically by `author_handle`.

> ReelProfileAPI is an independent data API service unaffiliated with Meta Platforms, Inc. or Instagram.

## Key Links

- Official site: https://reelprofileapi.com/
- REST contract preview: https://reelprofileapi.com/docs/
- Streamable HTTP MCP guide (`com.reelprofileapi`): https://reelprofileapi.com/mcp/
- Free Real Cost Estimator: https://reelprofileapi.com/tools/pricing-estimator/
- OpenAPI 3.1 JSON: https://reelprofileapi.com/openapi.json
- `llms.txt`: https://reelprofileapi.com/llms.txt
- Public specs repository: https://github.com/reelprofileapi/docs

## Scope & Repository Policy

- Public metadata JSON only: counters, captions, hashtags, audio attribution metadata, and UTC observation timestamps. Binary video downloading and private account access are outside scope.
- Planned non-expiring PAYG credits billed on HTTP 200 responses only (`400`, `403`, `404`, `429`, `5xx`, and empty results cost `0` credits).
- Product source code is private. This GitHub organization hosts public documentation, OpenAPI specifications, and MCP metadata only.
