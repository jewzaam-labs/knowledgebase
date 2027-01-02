# Knowledgebase

Discoveries, vendor quirks, tool internals, API taxonomies — facts about how
things work that don't fit the prescriptive shape of a coding standard.

Companion to [jewzaam/standards](https://github.com/jewzaam/standards).

## What lives here vs in standards

| | Knowledgebase | Standards |
|---|---|---|
| Shape | **Descriptive** — "this is how X works" | **Prescriptive** — "do it this way" |
| Examples | Vendor APIs, K8s gotchas, tool internals, error envelopes, taxonomies | Style, naming, project structure, required Makefile targets, testing patterns |
| Reader question | "What do I need to know about X?" | "How do I do Y in this project?" |
| Stays stable when | Underlying vendor / tool changes | Team conventions evolve |

Rule of thumb: if removing the document would make a vendor / API / tool harder
to use, it belongs here. If removing it would make project structure inconsistent,
it belongs in standards.

## Related repos

- **[jewzaam/standards](https://github.com/jewzaam/standards)** — prescriptive
  coding/build/test standards. Cross-linked from individual KB pages where the
  two overlap (e.g., `fabcheck.md` here is the tool internals; the opt-in steps
  and Make target live in standards).
- **[jewzaam/gws-cli-notes](https://github.com/jewzaam/gws-cli-notes)** —
  topically part of this knowledgebase (`gws` CLI usage facts, quirks, examples)
  but kept as its own repo because it is large, gws-specific, and shared with
  collaborators outside the standards/knowledgebase split.

## Usage

Reference in your project:

```markdown
This project's discoveries live in the [Knowledgebase](https://github.com/jewzaam/knowledgebase).
```

## [Astrophotography](astrophotography/)

| Doc | Description |
|---|---|
| [Pegasus FocusCube v2](astrophotography/pegasus-focuscube-v2.md) | Published enclosure, shaft, gearing and bracket drawing figures; the hole and shaft positions that are not published; pulling images out of vendor PDFs without poppler |
| [PixInsight headless automation](astrophotography/pixinsight-headless-automation.md) | Running PixInsight 1.9.6 scripts without the GUI: command-line flags, settings slots, PJSR gotchas, loading the Canon Banding Reduction engine, RC-Astro BlurX/NoiseX/StarX timings and parameters, PixelMath symbols, MMT layers, stars-layer behaviour, UI Automation and DPI traps |

## [Build and CI/CD](build/)

| Doc | Description |
|---|---|
| [fabcheck](build/fabcheck.md) | Fabcheck tool internals: language coverage, dist-name resolution modes, gaps |
| [GitLab Container Registry](build/gitlab-container-registry.md) | Resolving an image tag to a manifest digest via the GitLab Container Registry API; repository-id path requirement; multi-arch tag size/revision fields |
| [GitHub App Service Identity](build/github-app-service-identity.md) | App installation token flow, bot login vs App slug, fine-grained PAT repository limits, draft PRs skipping automatic review, commit statuses only superseded, per-owner installation scope, requested-reviewers permissions |
| [GitHub Actions Required Checks](build/github-actions-required-checks.md) | `pull_request_review_thread` not a workflow trigger, merge-ref workflow file, same-name check runs accumulating, required check pending until it runs, skipped jobs passing, `mergeStateStatus`/`mergeable` values |
| [GitHub Actions Billing](build/github-actions-billing.md) | Free org included minutes and rates, budget hard cap, billing-block job failure symptom, usage report CSV, private-repo Free plan limits, self-hosted charge postponed |
| [GitHub Actions Reusable Workflows](build/github-actions-reusable-workflows.md) | Reusable workflow location and own-repo checkout via `job.workflow_*`, org secrets on GitHub Free, `create-github-app-token` v3, App bot pushes, `workflow_call`-only gives no PR check |
| [GHCR Publishing](build/ghcr-publish.md) | Why fine-grained PATs fail, classic PAT scoping, OCI label linkage mechanics, first-publish-private behavior |
| [Pinned raw GitHub Fetch](build/pinned-raw-github-fetch.md) | Anonymous SHA-pinned raw.githubusercontent.com fetch 404s on private repos; alternatives |
| [GitHub Workflow and Review Gates](build/github-workflow-and-review-gates.md) | `pull_request_review_thread` is not a workflow trigger, PR author cannot self-approve, code-owner review of author-only files |
| [PyInstaller Windows Installer](build/pyinstaller-windows-installer.md) | PyInstaller/Inno Setup behaviors: astropy hook vs pytest, `copy_metadata`, hiddenimports, GUI+console exes, Inno Setup missing from GitHub Windows runners, conflicting `git+` pins |
| [Local Workflow Testing](build/local-workflow-testing.md) | How act works, runner image internals, security risks, runner-image differences from GitHub-hosted |

## [Claude Code](claude-code/)

| Doc | Description |
|---|---|
| [Agent SDK Usage Data](claude-code/agent-sdk-usage-data.md) | Extracting cost, token, context, and rate-limit data from the Agent SDK |
| [Instruction File Loading](claude-code/instruction-loading.md) | What loads at start, after `/compact`, on `--resume` and in sub-agents |
| [Headless Session IDs](claude-code/headless-session-ids.md) | `claude -p --session-id` chooses the id, `--resume` continues it; busy-session behavior, resume from another cwd, kill then resume, `-c` picks newest session in cwd; retries reusing one id fail with "already in use" |
| [Headless Mid-Turn Messages and Interrupt](claude-code/headless-injection-and-interrupt.md) | stream-json message folding, interrupt control request, spawn latency and cost |
| [Headless Write Enforcement](claude-code/headless-write-enforcement.md) | `--settings` PreToolUse hooks in bypass mode, Bash hole, allowlist vs denylist |
| [Hook State Transitions](claude-code/hook-state-transitions.md) | Hook event types, state machines, and configuration |
| [Model Restrictions](claude-code/model-restrictions.md) | `availableModels` allowlist scope and prefix matching, managed-only `deniedModels`, `enforceAvailableModels` scope conflict, the Default picker row and why no key hides it, precedence chain, gateway discovery `claude`/`anthropic` substring filter, `modelOverrides` key rules |
| [npm install](claude-code/npm-install.md) | `--ignore-scripts` leaves no native binary; run `install.cjs` explicitly; Containerfile `FROM` takes no trailing comment |
| [OAuth Tokens](claude-code/oauth-tokens.md) | Anthropic OAuth token taxonomy, endpoint compatibility, error-envelope quirks, `~/.claude.json` auth-file requirement, K8s Secret tmpfs reset, `claude -p` from a Bash tool or hook not inheriting `CLAUDE_CODE_OAUTH_TOKEN` |
| [Plugins](claude-code/plugins.md) | Plugin caching behavior, env vars, marketplace mechanics |
| [Settings Rewrites](claude-code/settings-json-rewrites.md) | What survives a `settings.json` rewrite: top-level unknown keys yes, nested hook/rule keys no, command strings and their shell comments yes |
| [OTEL Native Telemetry](claude-code/otel-native-telemetry.md) | Native OTEL event types, labels, query_source taxonomy, session state derivation signals |
| [Skills](claude-code/skills.md) | Permission enforcement detail, shell injection mechanics, `disable-model-invocation` under headless `-p` |
| [Workflow Structured Output](claude-code/workflow-structured-output.md) | Workflow `args` global failure, `agent(schema:)` mechanism, Ajv validation, schema constraints |
| [Headless stream-json Sessions](claude-code/headless-stream-json-sessions.md) | Persistent `claude -p` session, context size from last API call, AskUserQuestion control requests, `--session-id`/`--resume` errors, `--strict-mcp-config`, usage-limit windows, exit 0 on failed work, background Bash waits |
| [Sub-agent Commits and Git Bash](claude-code/subagent-commit-and-git-bash.md) | Hook-denied sub-agent commits, Git Bash heredoc, UNC path and `/tmp` gotchas |
| [WebSearch and Sub-Agent Tools](claude-code/websearch-and-subagent-tools.md) | WebSearch server-side execution vs WebFetch client-side egress, per-session search budget, non-verbatim results, sub-agent permission-prompt visibility, Bash output visibility |
| [Caveman Plugin Default Mode](claude-code/caveman-plugin-default-mode.md) | Default-mode resolution order; headless `sdk-` sessions start inactive unless `CAVEMAN_DEFAULT_MODE` is set in the environment; per-session mode files |

## [Codex CLI](codex-code/)

| Doc | Description |
|---|---|
| [OTEL Native Telemetry](codex-code/otel-native-telemetry.md) | Codex hook/config file locations, project trust scoping, hook payload fields, `codex_turn_token_usage_sum` histogram token_type values, native OTEL export behavior, managed app-server environment sharing across clients |
| [Model Context Window](codex-code/model-context-window.md) | Catalog `context_window` vs `max_context_window` per model; `model_context_window` is the only key that moves it (i64, no feature flag, no `model_max_output_tokens`); no client-side clamp; `model_auto_compact_token_limit`/`_scope` derived from the effective window (`total` vs `body_after_prefix`); `model_catalog_json` override; no offline read-back of either effective value |
| [Skills and Plugins](codex-code/skills-and-plugins.md) | `.agents/skills` discovery scopes, initial-list truncation budget, Agent Skills frontmatter vs Claude Code's dialect, absent `!`-injection, `request_user_input` and its `default_mode_request_user_input` flag (plus fallbacks if removed) vs the unshipped `ask_user_question`, plugin-namespaced `$plugin:skill` invocation, `.codex-plugin/plugin.json` and marketplace sources, `codex exec` structured-output behavior |
| [Structured Outputs](codex-code/structured-outputs.md) | `--output-schema` JSON Schema subset accepted by the OpenAI Responses API; rejection is server-side and happens before the agent runs; supported/unsupported keywords, structural rules, size limits; adapting a schema without losing validation; contrast with Claude Code's inverse support matrix |

## [Common](common/)

| Doc | Description |
|---|---|
| [Atlassian API Authentication](common/atlassian-api-auth.md) | Token types, scoping, URL routing, auth methods, network policy granularity |
| [Commit Conventions](common/commit-conventions.md) | Commit type taxonomy evolution from AngularJS through Angular to Conventional Commits; why `chore` and `style` persist |
| [Bash jsonpath Escaping](common/bash-jsonpath-escaping.md) | `${f//./\.}` in a double-quoted kubectl jsonpath loses the backslash on bash 5.x, empty output |
| [CRLF Line Endings Under WSL](common/crlf-wsl.md) | CRLF silently breaks bash scripts; detection via `file`, one-off `dos2unix`, durable `.gitattributes` prevention |
| [gdbus GVariant Escaping](common/gdbus-gvariant-escaping.md) | gdbus GVariant double-escaping of quotes in D-Bus extension output, JSON parsing fix |
| [flock inherited descriptor](common/flock-inherited-descriptor.md) | `flock FILE CMD` lets CMD inherit the lock; `-o` closes the descriptor so killing flock releases it |
| [GitHub Stacked PRs](common/github-stacked-prs.md) | `gh stack link`, fork PRs cannot be stacked, automatic retarget |
| [Google OIDC sub](common/google-oidc-sub.md) | `sub` is a large decimal string, identical across OAuth clients of one account |
| [Google OAuth tokens and Calendar sync](common/google-oauth-refresh-tokens-and-calendar-sync.md) | Refresh-token expiry (7 days in Testing, other causes, token cap), Calendar `syncToken` incremental sync, WorkManager 15-minute minimum |
| [Git Worktrees](common/git-worktrees.md) | One branch per worktree (exact error), isolation, dirty-worktree removal needs `--force` |
| [Git Remote Discovery](common/git-remote-discovery.md) | Why `origin`/`upstream` are conventions not contracts |
| [Mermaid Rendering](common/mermaid-rendering.md) | Node placement via connections, style color inheritance, subgraph nesting contrast, legend rendering, label quoting, C4 label overlap, `erDiagram` attribute columns |
| [GitHub Search, Labels and PR Create](common/github-search-labels-and-pr-create.md) | `/search/issues` qualifiers and limits, `updated_at` change gating, implicit grey labels, `gh pr create --head` on a non-fork |
| [GitHub Search, App Tokens and Commit Binding](common/github-search-and-app-tokens.md) | `advanced_search=true` for OR, App installation rate limits and token cache, `markPullRequestReadyForReview` needs contents write, no server push time, binding an approval to a commit via review `commit_id` |
| [GitHub Projects v2 and gh](common/github-projects-v2-and-gh.md) | Polling cost, single-select option replacement, view API limits, `since` filters, rate limits, `gh` quoting on PowerShell 5.1, `--attach`, submitted reviews clearing review requests |
| [PowerShell 5.1 Traps](common/powershell-5-1-traps.md) | `ConvertFrom-Json` array unrolling, case-insensitive variables, ANSI source, `Set-Content` BOM |
| [SQLite foreign_keys PRAGMA](common/sqlite-foreign-keys-pragma.md) | `PRAGMA foreign_keys` silently ignored inside a transaction; table rebuild order |
| [GNU tar mtime Handling](common/tar-mtime.md) | Default format stores whole-second mtimes (extraction truncates nanoseconds), `--newer` tests mtime or ctime while `--newer-mtime` tests mtime only, filtering without traversal effect, consequences for mtime-based delta transfers |
| [Windows 11 and PowerShell 5.1](common/windows-11-and-powershell-5-1.md) | Windows 11 Home gaps, `conhost --headless`, whisper.cpp on Windows, PowerShell 5.1 traps, slow `Get-CimInstance` under load |
| [VS Code / GNOME Window Calls](common/vscode-gnome-window-calls.md) | `wm_class` is `com.microsoft.VSCode` not `code`; shared pid across windows makes terminal-tab attribution unobservable; `List` response shape, null-title guard, title-to-workspace extraction; `gdbus` vs `psutil.children(recursive=True)` call cost |
| [OpenSCAD CLI 2021.01](common/openscad-cli-2021.md) | `-D` string quoting, no `--backend`, headless PNG renders, 2D SVG export, `rotate_extrude(angle)`, slow CGAL STL export of unions with text |
| [S3 Bucket-Count Limits](common/s3-bucket-count-limits.md) | MinIO, Amazon S3 and Cloudflare R2 bucket limits; global S3 bucket namespace; bucket-per-tenant design consequences |
| [MinIO Policy and Distribution](common/minio-policy-and-distribution.md) | Policy wildcard `*` matching `/`, `?` pinning, `mc admin user info` fields, binary/image distribution failures |

## [Containers](containers/)

| Doc | Description |
|---|---|
| [OpenShell](containers/openshell.md) | Proxy architecture (HTTP/1.1 CONNECT, no gRPC), host.containers.internal resolution, TLS fingerprint impersonation surviving the CONNECT tunnel, Xvfb extracted via apt failing on xkbcomp path; provider credential placeholder, snap CLI private `/tmp` breaking uploads; v0.1.13 sandbox DNS answering only exact rule hosts (no search domains), plaintext credential injection, immutable profile ids |
| [Codex Nested Sandbox Under OpenShell](containers/openshell-codex-nested-sandbox.md) | Nested Codex read-only Bubblewrap fails under OpenShell process policy; use `danger-full-access` inside the outer sandbox and report launch failures |
| [Podman Rootless Networking](containers/podman-rootless-networking.md) | Pasta TAP vs interface-copy mode, rootless-netns debugging, bridge data path, pasta version regressions |
| [Terminal Multiplexers in Sandboxes](containers/terminal-multiplexers-in-sandboxes.md) | screen/tmux/dtach inside Landlock-enforced sandboxes: `/dev/pts` PTY fix, terminal emulation vs Claude Code TUI, dtach raw passthrough as working solution |

## [Discord](discord/)

| Doc | Description |
|---|---|
| [Bot REST API](discord/bot-rest-api.md) | Send/reaction endpoints, headers, limits, permission bits, intents, polls, voice messages, upload limits |
| [Developer Portal and Client](discord/developer-portal-and-client.md) | Private application install-link quirk, Developer Mode location, Copy User ID in the Windows app |
| [Threads](discord/threads.md) | Docs-sourced: auto-unarchive, permissions, archive durations, limits, deletion |
| [Thread titles](discord/thread-titles.md) | Card thread titles only change on board status; attention is a bell reaction, not a title emoji |

## [.NET](dotnet/)

| Doc | Description |
|---|---|
| [Windows UI Testing](dotnet/windows-ui-testing.md) | FlaUI.UIA3, xUnit v3 parallelization, WinForms AccessibleName |
| [NINA Plugin](dotnet/nina-plugin.md) | NINA 3.x C# plugin: build, MEF, mediators, options, HTTP, logging, publishing |

## [3D Printing](3d-printing/)

| Doc | Description |
|---|---|
| [OpenSCAD Mesh Gotchas](3d-printing/openscad-mesh-gotchas.md) | STL artifacts from touching faces, thin overlaps, vertices on cut planes and mismatched facets; `$fn` and `use`; parse limits; Git Bash path traps; checking an STL without a slicer |

## [Astro](astro/)

| Doc | Description |
|---|---|
| [Gaia TAP Star Counts](astro/gaia-tap.md) | Querying Gaia DR3 star counts through the ESA TAP service: request shape, box search, which ADQL forms failed |
| [Weather Forecast APIs](astro/weather-forecast-apis.md) | weather.gov, Open-Meteo, MET Norway, 7Timer astro and Astrospheric compared: coverage, fields, usage terms |
| [Plate Solving](astro/plate-solving.md) | ASTAP CLI and databases, astrometry.net under Cygwin, tetra3rs thresholds, scale hypotheses for processed jpgs |
| [Object Lookup Services](astro/object-lookup-services.md) | SIMBAD mirror and TAP quirks, CDS Sesame, closed AstroBin API |
| [NINA Target Scheduler](astro/nina-target-scheduler.md) | Target Scheduler plugin: which filter is taken first, exposure template fields, checking external database edits with the plugin's own API and planner |
| [NINA Planetarium Integration](astro/nina-planetarium-integration.md) | Stellarium coordinate transfer in NINA 3.2: HTTP endpoints, fields, failure case, one-way, closed enum, rotation reset, `Host` header allow-list |
| [NINA Sequence Files](astro/nina-sequence-files.md) | Generating and checking NINA 3.2 sequence JSON with NINA's own classes, instruction types, file pattern tokens, UI automation limits |
| [PixInsight XISF astrometric solution](astro/pixinsight-xisf-astrometric-solution.md) | WBPP/ImageSolver solution stored as XISF properties, header layout, Float32 pixel data, master-to-jpg rotation matching |

## [Kubernetes](kubernetes/)

| Doc | Description |
|---|---|
| [ApplicationSet Safety](kubernetes/applicationset-safety.md) | Argo CD cascade-delete behavior, Go template missing-key semantics |
| [Argo CD Prune Leftovers](kubernetes/argocd-prune-leftovers.md) | Without automated prune, objects removed from git stay live; delete manually |
| [k3s Network Policy](kubernetes/k3s-network-policy.md) | Embedded kube-router: denial is `Connection refused`, unconfirmed podSelector-only peer reports |
| [Argo CD Sync Drift](kubernetes/argocd-sync-drift.md) | Four causes of perpetual OutOfSync: ignoreDifferences group stripping, kubeseal timestamp drift, Synced-vs-unchanged distinction, Grafana datasource UID preservation |
| [cert-manager Cluster CA](kubernetes/cert-manager-cluster-ca.md) | One cluster-scoped CA for several namespaces; namespaced Issuer limits; CA key rotation policy; tenant edit rights vs privileged certificates |
| [HTTPS for Tailnet-Only Hosts](kubernetes/cert-manager-dns01-private-hosts.md) | DNS-01 provider limits (Namecheap API/DDNS, Cloudflare Free subdomain zones), Cloudflare token scopes, `.dev` HSTS, Secret-mount ordering, Google OAuth client and consent facts, ID token `amr` claim |
| [Cloudflare Tunnel](kubernetes/cloudflare-tunnel.md) | Remotely managed tunnel setup, `TUNNEL_TOKEN` connector, published routes, CNAME target, UID 65532, `/ready` |
| [ConfigMap Reload](kubernetes/configmap-reload.md) | Why kubelet doesn't restart on CM/Secret content change; Reloader direct-mount gotcha |
| [GitOps Polling vs Webhooks](kubernetes/gitops-polling-vs-webhooks.md) | Argo CD default 3-min poll latency; webhook setup |
| [GUI Desktop Containers](kubernetes/gui-desktop-containers.md) | Rootless VNC/noVNC image compatibility under PSA restricted; reading an entrypoint's `id -u` branch to tell whether a root-`USER` image runs rootless; PixInsight installer-skip and package gaps |
| [Helm Values](kubernetes/helm-values.md) | Helm silent-ignore behavior, grafana subchart failure mode |
| [Image Tag Immutability](kubernetes/image-tag-immutability.md) | Tags are build identifiers; kubelet `IfNotPresent` cache behavior |
| [Job Sync Hooks](kubernetes/job-sync-hooks.md) | Jobs are immutable; Argo CD sync hooks for delete-and-recreate |
| [kubectl run Entrypoints](kubernetes/kubectl-run-entrypoints.md) | Match `kubectl run -- <args>` to image's ENTRYPOINT shape |
| [Longhorn Volume Behavior](kubernetes/longhorn-volume-behavior.md) | Thin provisioning vs scheduling reservation; failure symptoms when nominal budget exhausted; Helm hot-update limitation; space reclamation via Trim Filesystem vs in-pod fstrim; ad-hoc Backup admission webhook EOF on 1.11.x; RWO PVC on two same-node pods, zero-downtime rolling update |
| [Longhorn Multipath LUN Claims](kubernetes/longhorn-multipath-lun-claims.md) | multipathd maps Longhorn tgt replica LUNs as dm devices; mkfs "in use by the system" refusal; WWID blacklist drop-in fix |
| [OpenShell Helm Chart](kubernetes/openshell-helm-chart.md) | chart named `helm-chart` so `nameOverride` decides resource names; `fullnameOverride` renames resources but NOT selector labels (StatefulSet rename hazard); `lookup`-based credential KEK regenerates under `helm template`/Argo; agent-sandbox preflight `fail`; silently-ignored `service.annotations`; manylinux_2_39-only wheels; no CLI/gateway version negotiation |
| [Tailscale Kubernetes Operator](kubernetes/tailscale-operator.md) | ClusterIP Service exposure, port=tailnet-port mapping, port 443 for portless URLs, L4 TCP passthrough (no TLS termination) |
| [PodSecurity Restricted Pod](kubernetes/podsecurity-restricted-pod.md) | Admission-rejection wall-of-text format and why it surfaces only at admission |
| [Restricted-Pod Child Sandboxing](kubernetes/restricted-pod-child-sandboxing.md) | Namespace sandboxes blocked by RuntimeDefault seccomp under `restricted`, Landlock allowed, node check for Landlock |
| [OOMKilled Process Group](kubernetes/oomkilled-process-group.md) | OOMKilled kills all container processes, requeue crash loop, emptyDir survival |
| [Resource Limits](kubernetes/resource-limits.md) | CFS bandwidth controller throttling mechanics; why CPU limits hurt |

## [Observability](observability/)

| Doc | Description |
|---|---|
| [Loki Recording Rules](observability/loki-recording-rules.md) | LogQL recording rule gotchas: timestamp comparison, count_over_time grouping, ruler remote_write config format |
| [Prometheus Rules and Alertmanager](observability/prometheus-alertmanager-rules.md) | Rule validation webhook failing Argo CD sync, alert label identity and re-paging, PagerDuty maintenance mode, deleted-rule resolve, exporter refresh-interval race |
| [Vector kubernetes_logs Namespace Exclusion](observability/vector-kubernetes-logs-exclude-namespace.md) | `extra_field_selector` dropping a namespace |
| [Readiness Probes](observability/readiness-probes.md) | Why mission-capability vs dependency split matters (ServiceMonitor scrape gaps) |

## [OpenCode](opencode/)

| Doc | Description |
|---|---|
| [OpenCode permissions](opencode/permissions.md) | OpenCode V2 permission model: default allow base policy, catch-all ask, `external_directory` as an independent check, glob semantics with no regex or negation, limited `~`/`$HOME` expansion, relative vs absolute resources, why blanket `edit * allow` is not a safe boundary, Plan agent shell behavior |
| [OpenCode skills](opencode/skills.md) | Skill discovery including Claude-compatible directories, skills as model-loaded rather than slash commands, absent `!` command injection |
| [OpenCode plugins](opencode/plugins.md) | V2 plugin shape and loading paths, tool/permission/shell/session hooks, mutable `permission.evaluate`, external-guard bridge, absent lifecycle and exit-code protocol |
| [OpenCode vs Claude Code](opencode/vs-claude-code.md) | Harness differences: permission prompt transparency, annotating allow/deny, editing a saved rule, default posture, precedence, modes vs agents, hooks vs plugins, instruction files, isolation |

## [Python](python/)

| Doc | Description |
|---|---|
| [Cross-Platform](python/cross-platform.md) | Microsoft Store alias mechanism; SAC blocks pip .exe shims |
| [Tkinter](python/tkinter.md) | Menu keyboard shortcuts: underline parameter is visual only, XWayland focus issues, bind_all() requirement, toplevel `<Key>` handler starving bind_all, deriving shortcuts from underline, dock-type/overrideredirect windows not taking click focus; text tag bindings vs embedded widgets for row controls; synthesizing clicks on text tags |
| [Web Frameworks](python/web-frameworks.md) | FastAPI/uvicorn HTTPS with self-signed certs; browser acceptance, curl -k, dev vs production TLS; uvicorn behind a reverse proxy: client address and scheme need `FORWARDED_ALLOW_IPS` |
| [Pillow](python/pillow.md) | Decompression-bomb guard is process-global with two thresholds (warning, error at twice the limit); bare `Image.open` is order-dependent |
| [faster-whisper and av](python/faster-whisper-av.md) | `faster-whisper` 1.2.1 fails with `av` 19 (`metadata_errors` keyword removed); cap `av<19` |
| [ddgs Metasearch](python/ddgs-metasearch.md) | `ddgs` is a nine-backend metasearch layer; `ENGINES` registry; silent fallback on bad backend names; result diversity per call vs across calls; wikipedia/grokipedia as lookups; yahoo is Bing-powered; TLS fingerprint as anti-bot discriminator |

## [Node.js](node/)

| Doc | Description |
|---|---|
| [TypeScript and Type Stripping](node/typescript-native-and-type-stripping.md) | Node 26 runs `.ts` directly, TypeScript 7 native compiler with `--ignore-scripts`, tsconfig flags, `node --test` coverage |
| [Windows Named Pipes](node/windows-named-pipes.md) | No ACL on named pipes from Node; names enumerable by local users |

## [Web](web/)

| Doc | Description |
|---|---|
| [Ad Blocker Class Names](web/ad-blocker-class-names.md) | EasyList hides `ad-` prefixed classes; dialogs render empty only with an ad blocker |
| [Aladin Lite Image Layers](web/aladin-lite-image-layers.md) | JPEG or PNG only; PNG alpha blends over lower layers |
| [Cookie Scoping](web/cookie-scoping.md) | `__Host-` prefix requirements, path-limited cookies lose it, same-site across hosts, separate host for privileged pages |
| [file:// Navigation](web/file-url-navigation.md) | http(s) pages cannot navigate to `file://` or UNC links |
| [MediaRecorder Formats](web/mediarecorder-formats.md) | No common recording format across browsers; probe and sniff |

## Guiding Principles

1. **Faithful to source** — record what was observed, not what should have been
2. **Cite provenance** — link to the issue, PR, or repo that surfaced the fact
3. **Date verification** — facts decay; note when a claim was verified
4. **Cross-link** — if a fact has a prescriptive companion in standards, link both ways
