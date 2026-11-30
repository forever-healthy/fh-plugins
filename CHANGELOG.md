# Forever Healthy Plugins — Change Log


### v0.2.4 — 2026-11-30

* Resync from evipedia-mcp 0.1.34: the search ranks a review's own name above a
  keyword match again; server version tracked to 0.1.34 (both plugin manifests
  stamped accordingly)
* The marketplace has a description


### v0.2.3 — 2026-11-30

* Resync from evipedia-mcp 0.1.33: the server's search description no longer
  promises a search by category; server version tracked to 0.1.33 (both plugin
  manifests stamped accordingly)


### v0.2.2 — 2026-11-29

* `/demo` skill: resync from evipedia-mcp — step 9 names the write tool by its
  current name, `suggest_review` (renamed from `suggest_intervention` in server
  0.1.29); server version tracked to 0.1.32 (both plugin manifests stamped
  accordingly)


### v0.2.1 — 2026-08-19

* `/demo` skill: resync from evipedia-mcp — adds a `list_updates` step (change
  feed; bare call now bounded to the last 7 days / 100 entries) and renumbers the
  remaining steps; server version tracked to 0.1.28 (both plugin manifests
  stamped accordingly)


### v0.2.0 — 2026-07-17

* New plugin **`evipedia-remote`** — connects to the hosted Evipedia MCP server at
  `https://mcp.evipedia.ai/mcp` over HTTP (no local Node.js needed). Same MCP tools
  and bundled `/demo` skill as `evipedia`; the two differ only in transport.


### v0.1.4 — 2026-07-17

* `/demo` skill: resync from evipedia-mcp — no content change; server version
  tracked to 0.1.26 (plugin manifest stamped accordingly)


### v0.1.3 — 2026-07-16

* `/demo` skill: resync from evipedia-mcp — tightened wording; tool-prefix
  handling condensed to "use the tools as named, whatever their prefix"


### v0.1.2 — 2026-07-16

* `/demo` skill: resync from evipedia-mcp (skill version scheme moved to semver)


### v0.1.1 — 2026-07-16

* `/demo` skill: recognize the evipedia MCP tools when reached over the Claude
  desktop / Cowork bridge (`mcp__remote-devices__plugin_evipedia_evipedia__*`),
  not only the direct `mcp__evipedia__*` form


### v0.1.0 — 2026-07-12

* Initial public marketplace structure
* Ships the `evipedia` plugin (Evipedia MCP server + `/demo` skill)
