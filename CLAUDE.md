# Knowledgebase Repository

Descriptive companion to [jewzaam/standards](https://github.com/jewzaam/standards).
Facts, vendor quirks, tool internals, API taxonomies, and discoveries. AI agents
read these when working in any project that needs background on a vendor / tool
behavior captured here.

The full organized index with section descriptions is in
[README.md](README.md). Every file is also linked directly below for
tool-based lookup.

Run `make help` for available validation targets.

## What lives here vs in standards

- **Here (knowledgebase):** descriptive — "this is how X works", vendor quirks,
  API facts, tool internals, discovered gotchas, error envelopes, taxonomies.
- **Standards:** prescriptive — "do it this way", project style/structure,
  required targets, naming conventions, testing patterns.

Quick decision rule: if the doc tells you *what to do in your code* it belongs
in standards. If it tells you *how the outside world behaves* it belongs here.

## Related repos

- **[jewzaam/standards](https://github.com/jewzaam/standards)** — prescriptive
  rules. Many KB docs cross-link to a standards counterpart (the prescriptive
  side of a hybrid topic).
- **[jewzaam/gws-cli-notes](https://github.com/jewzaam/gws-cli-notes)** — gws
  CLI facts and usage. Conceptually a sub-area of this knowledgebase but kept
  as its own repo because of size and shared external audience.

## Maintaining this file

Every non-infrastructure file in this repo must be linked directly from this
file. No file should require traversing intermediate documents to discover.

Run `make test-reachability` (or `python scripts/reachability.py --check`) to
verify. It fails if any content file is missing a direct link from CLAUDE.md
or README.md.

When adding a new knowledgebase doc:

1. Add the file under the appropriate section directory
2. Add a direct link here with a short description
3. Add a link in [README.md](README.md) under the matching section
4. If the topic has a prescriptive companion in standards, cross-link both ways
5. Run `make test-reachability` to confirm

## Astrophotography

- [astrophotography/pixinsight-headless-automation.md](astrophotography/pixinsight-headless-automation.md) — PixInsight 1.9.6 headless runs: `--automation-mode --run` flags and settings slots, silent-failure traps in PJSR scripts, `#define` macros vs `eval`, loading the Canon Banding Reduction engine without its dialog, RC-Astro BlurX/NoiseX/StarX parameters and CPU timings, PixelMath `symbols`, MMT layer array, near-zero stars layers, GUI automation on scaled displays
- [astrophotography/pegasus-focuscube-v2.md](astrophotography/pegasus-focuscube-v2.md) — FocusCube v2 published geometry (56 x 63 x 39 mm, 5 mm shaft, step counts, bracket drawing sizes), the cube hole and shaft positions Pegasus does not publish, extracting images from vendor PDFs without poppler

## Build and CI/CD

- [build/ghcr-publish.md](build/ghcr-publish.md) — why fine-grained PATs fail, classic PAT scoping, OCI label linkage mechanics, first-publish-private behavior, anonymous digest check 401 on a private first-push package
- [build/pinned-raw-github-fetch.md](build/pinned-raw-github-fetch.md) — anonymous raw.githubusercontent.com SHA-pinned fetch returns 404 for private repos; token fetch or vendoring instead
- [build/local-workflow-testing.md](build/local-workflow-testing.md) — how act works, runner image internals, security risks, runner-image differences from GitHub-hosted
- [build/fabcheck.md](build/fabcheck.md) — fabcheck tool internals: language coverage, dist-name resolution modes, known gaps
- [build/pyinstaller-windows-installer.md](build/pyinstaller-windows-installer.md) — PyInstaller/Inno Setup Windows installer behaviors: astropy hook failing with pytest installed, `copy_metadata` for importlib.metadata version reads, hiddenimports for run-time imports, one-Analysis GUI+console exes, Linux binutils need, Inno Setup absent from GitHub Windows runners, conflicting `git+` pins
- [build/github-workflow-and-review-gates.md](build/github-workflow-and-review-gates.md) — `pull_request_review_thread` is not a workflow trigger (workflow-file-issue failed run on every push), PR author cannot self-approve, code-owner review of author-only files needs admin bypass, jobs not started on payment failure or spending limit (check-run annotation)
- [build/gitlab-container-registry.md](build/gitlab-container-registry.md) — resolving an image tag to a manifest digest via the GitLab Container Registry API
- [build/github-app-service-identity.md](build/github-app-service-identity.md) — GitHub App installation token flow (RS256 JWT, 1 hour token, no `GET /user`), bot login vs App slug and `[bot]` suffix, fine-grained PAT repository selection and 50-repo cap, no automatic review while a PR is draft, commit statuses only superseded, private-App install limits, one installation id per owner, `repository_selection`, requested-reviewers permissions
- [build/github-actions-required-checks.md](build/github-actions-required-checks.md) — `pull_request_review_thread` is not a workflow trigger (invalid workflow file, zero jobs, no check), workflow file taken from the PR merge ref, same-name check runs accumulating until rerun, "Waiting for status to be reported" blocking merge, `pull_request_review` triggers leaving the check pending, skipped jobs passing a required check, polling vs event waits, `mergeStateStatus` BLOCKED and `mergeable` UNKNOWN, `required_review_thread_resolution` ruleset gate, labels not head-bound
- [build/github-actions-billing.md](build/github-actions-billing.md) — Free org 2,000 included minutes, Linux/Windows rates, budget hard cap, jobs failing in 2-3 s with the "recent account payments have failed" message, usage report CSV columns and `net_amount` 0, no rulesets/merge queue on private Free repos, self-hosted runner charge postponed
- [build/github-actions-reusable-workflows.md](build/github-actions-reusable-workflows.md) — reusable workflow must sit in `.github/workflows/`, `job.workflow_repository`/`job.workflow_sha` for its own checkout, org secrets unavailable to private repos on GitHub Free, `create-github-app-token` v3 `client-id` and OIDC, App bot pushes into the target repo, `workflow_call`-only workflows give no PR check

## Claude Code

- [claude-code/agent-sdk-usage-data.md](claude-code/agent-sdk-usage-data.md) — extracting cost, token, context, and rate-limit data from the Agent SDK
- [claude-code/headless-stream-json-sessions.md](claude-code/headless-stream-json-sessions.md) — `claude -p` stream-json persistent session (one process, many messages, mid-turn folding), context size from the last API call, AskUserQuestion via `--permission-prompt-tool stdio`, `--session-id` vs `--resume` errors, `claude -p` exit 0 on failed work, background Bash waits, plugin MCP servers and `--strict-mcp-config`, variadic `--channels`, what bypass mode still prompts for, usage-limit windows and status line fields, sub-agent model resolution order
- [claude-code/hook-state-transitions.md](claude-code/hook-state-transitions.md) — hook event types, state machines, configuration, `Stop` vs `StopFailure`, fail-open on unstartable hooks
- [claude-code/instruction-loading.md](claude-code/instruction-loading.md) — which instruction files load at start, after `/compact`, on `--resume` and in sub-agents (CLAUDE.md and rules re-read from disk; append-system-prompt stale; Explore/Plan need a SubagentStart hook)
- [claude-code/headless-session-ids.md](claude-code/headless-session-ids.md) — `claude -p --session-id` chooses the id, `--resume` continues it; second process on a busy id, resume from another cwd or worktree, kill mid-turn then resume, retries reusing one id failing with "already in use"
- [claude-code/headless-injection-and-interrupt.md](claude-code/headless-injection-and-interrupt.md) — stream-json mid-turn message folding (reaction only between steps, sub-agent not cancelled), the interrupt control request (~120 ms, process survives, interrupt before the first tool loses the turn), spawn-to-init latency and haiku cost per run
- [claude-code/headless-write-enforcement.md](claude-code/headless-write-enforcement.md) — `--settings` PreToolUse hooks in headless bypass mode, exit 2 vs JSON deny, Edit/Write matcher not covering Bash, Bash denylist bypass vs allowlist, `--disallowedTools`, untested areas
- [claude-code/model-restrictions.md](claude-code/model-restrictions.md) — `availableModels` allowlist scope and entry matching, managed-only `deniedModels`, `enforceAvailableModels` scope conflict, the Default picker row, precedence chain, gateway discovery `claude`/`anthropic` substring filter, `modelOverrides` key rules
- [claude-code/npm-install.md](claude-code/npm-install.md) — `npm install --ignore-scripts` of the Claude Code package leaves no native binary; run its `install.cjs` explicitly; Containerfile `FROM` takes no trailing comment
- [claude-code/oauth-tokens.md](claude-code/oauth-tokens.md) — Anthropic OAuth token taxonomy, endpoint compatibility, error-envelope quirks, `~/.claude.json` auth-file requirement, K8s Secret tmpfs reset, `claude -p` from a Bash tool or hook not inheriting `CLAUDE_CODE_OAUTH_TOKEN`
- [claude-code/plugins.md](claude-code/plugins.md) — plugin caching, env vars, marketplace mechanics
- [claude-code/settings-json-rewrites.md](claude-code/settings-json-rewrites.md) — Claude Code rewrites `settings.json`: unknown keys survive only at the top level, nested hook/rule keys are dropped, hook command strings (and their shell comments) survive
- [claude-code/subagent-commit-and-git-bash.md](claude-code/subagent-commit-and-git-bash.md) — hook-denied sub-agent commits, Git Bash heredoc `\n`, UNC path and `/tmp` gotchas
- [claude-code/skills.md](claude-code/skills.md) — permission enforcement detail, shell injection mechanics, `disable-model-invocation` under headless `-p`
- [claude-code/otel-native-telemetry.md](claude-code/otel-native-telemetry.md) — native OTEL event types, labels, query_source taxonomy, session state derivation signals
- [claude-code/workflow-structured-output.md](claude-code/workflow-structured-output.md) — Workflow tool `args` global failure, `agent(schema:)` StructuredOutput mechanism, Ajv validation, schema constraint support matrix
- [claude-code/websearch-and-subagent-tools.md](claude-code/websearch-and-subagent-tools.md) — WebSearch server-side execution vs WebFetch client-side egress, per-session search budget, non-verbatim results, sub-agent permission-prompt visibility, Bash output visibility
- [claude-code/caveman-plugin-default-mode.md](claude-code/caveman-plugin-default-mode.md) — caveman plugin 4.2.0 default-mode resolution (env, repo config, user config), headless `sdk-` sessions start inactive unless `CAVEMAN_DEFAULT_MODE` is in the environment, per-session mode files

## Codex CLI

- [codex-code/otel-native-telemetry.md](codex-code/otel-native-telemetry.md) — Codex hook/config file locations, project trust scoping, hook payload fields, `codex_turn_token_usage_sum` histogram token_type values, native OTEL export behavior, managed app-server environment sharing across clients
- [codex-code/model-context-window.md](codex-code/model-context-window.md) — catalog `context_window` vs `max_context_window` per model, the `model_context_window` config key (i64, no feature flag, no `model_max_output_tokens`), absent client-side clamp, `model_auto_compact_token_limit`/`_scope` riding on the effective window, `model_catalog_json` override, no offline way to read either effective value
- [codex-code/skills-and-plugins.md](codex-code/skills-and-plugins.md) — `.agents/skills` discovery scopes, initial-list truncation budget, Agent Skills frontmatter vs Claude Code's dialect, absent `!`-injection, `request_user_input` as the AskUserQuestion counterpart (Plan-only by default, `default_mode_request_user_input` config flag to get Default mode, root-thread-only, max 3 questions, fallbacks if the flag goes) vs the unshipped `ask_user_question`, plugin-namespaced `$plugin:skill` invocation vs bare `$skill`, `.codex-plugin/plugin.json` and marketplace sources (legacy `.claude-plugin/` read, silent skip on unresolvable source), `codex exec` JSONL/`--output-schema` behavior and its token-only usage data, plus the separate authenticated app-server `account/usage/read` per-thread Enterprise usage/cost estimate (`estimatedUsageUsdMicros`)
- [codex-code/structured-outputs.md](codex-code/structured-outputs.md) — `--output-schema` JSON Schema subset actually accepted by the OpenAI Responses API (rejection happens server-side, before the agent runs), supported/unsupported keyword lists, root/required/`additionalProperties` structural rules, size limits, adapting a schema without losing validation, contrast with Claude Code's inverse support matrix

## OpenCode

- [opencode/permissions.md](opencode/permissions.md) — permission model: base `*:* allow`, catch-all `*:* ask` flip, `external_directory` checked separately from read/edit so a blanket edit allow leaks into dynamically approved dirs, glob semantics with no regex or negation, `~`/`$HOME`-only expansion, relative-vs-absolute resources and why `edit * allow` + `edit /* ask` is not a safe project boundary, Plan agent's unrestricted shell
- [opencode/skills.md](opencode/skills.md) — skill discovery from `~/.claude/skills` and `.claude/skills`, skills are not slash commands, absent `!` command injection so Claude skills silently lose their pre-flight, skill permission gating by ID
- [opencode/plugins.md](opencode/plugins.md) — V2 plugin shape and loading paths, `tool.execute.before`/`after`, mutable `permission.evaluate` effect, shell/session hooks, external-guard bridge pattern, absent lifecycle/exit-code protocol, and unverified loader details
- [opencode/vs-claude-code.md](opencode/vs-claude-code.md) — harness differences, centered on permission interaction: Claude shows the exact rule and accepts a note on allow or deny, OpenCode's "Allow always" persists a tool-chosen pattern with no pre-save edit; also default posture, rule precedence, modes vs agents, hooks vs plugins, instruction files and skills, and isolation gaps

## Containers

- [containers/openshell-codex-nested-sandbox.md](containers/openshell-codex-nested-sandbox.md) — OpenShell blocks the nested user namespace required by Codex read-only Bubblewrap; use `danger-full-access` inside the outer sandbox and surface launch failures instead of empty results
- [containers/openshell.md](containers/openshell.md) — OpenShell proxy architecture (HTTP/1.1 CONNECT, no gRPC), proxy chaining limits, host.containers.internal resolution, TLS fingerprint impersonation surviving the CONNECT tunnel opaquely, opt-in fetch-service for hosts outside policy, `/sandbox/.env` OTEL_RESOURCE_ATTRIBUTES leaking into tests, narrower git commit.gpgsign override, Xvfb extracted via apt failing on xkbcomp path, `sandbox exec` buffering stdin until EOF (deadlocking rsync-over-exec), provider credential placeholder, snap CLI private `/tmp` breaking uploads, "denied" grep matching zero-count summaries; v0.1.13 in-cluster service reach (no DNS search domains, proxy env stripped, `allowed_ips`, plaintext credential injection, immutable profile ids, repeatable `--provider`)
- [containers/podman-rootless-networking.md](containers/podman-rootless-networking.md) — pasta TAP vs interface-copy mode, rootless-netns debugging, bridge data path, pasta version regressions
- [containers/terminal-multiplexers-in-sandboxes.md](containers/terminal-multiplexers-in-sandboxes.md) — screen/tmux/dtach inside Landlock-enforced sandboxes: `/dev/pts` PTY fix, terminal emulation vs Claude Code TUI, dtach raw passthrough as working solution

## Common

- [common/atlassian-api-auth.md](common/atlassian-api-auth.md) — Atlassian API token types, scoping, URL routing, auth methods, and network policy granularity
- [common/commit-conventions.md](common/commit-conventions.md) — commit type taxonomy evolution from AngularJS through Angular to Conventional Commits; why `chore` and `style` persist despite Angular dropping them
- [common/crlf-wsl.md](common/crlf-wsl.md) — CRLF line endings silently break bash scripts under WSL; detection, one-off fix, and durable `.gitattributes` prevention
- [common/bash-jsonpath-escaping.md](common/bash-jsonpath-escaping.md) — `${f//./\.}` inside a double-quoted kubectl jsonpath loses the backslash on bash 5.x, giving empty output and 0-byte files
- [common/gdbus-gvariant-escaping.md](common/gdbus-gvariant-escaping.md) — gdbus GVariant double-escaping of quotes in D-Bus extension output, JSON parsing fix
- [common/flock-inherited-descriptor.md](common/flock-inherited-descriptor.md) — util-linux `flock FILE CMD`: CMD inherits the locked descriptor so killing flock does not release the lock; `-o` closes it first
- [common/google-oidc-sub.md](common/google-oidc-sub.md) — Google OIDC `sub` is a large decimal string, identical across OAuth clients of one account
- [common/google-oauth-refresh-tokens-and-calendar-sync.md](common/google-oauth-refresh-tokens-and-calendar-sync.md) — Google refresh-token expiry (7 days in Testing, other causes, 100-token cap), Calendar `syncToken` incremental sync, WorkManager 15-minute minimum
- [common/git-worktrees.md](common/git-worktrees.md) — one branch per worktree (exact error), worktree isolation, removing a dirty worktree needs `--force`
- [common/github-search-labels-and-pr-create.md](common/github-search-labels-and-pr-create.md) — `GET /search/issues` `user:` vs `repo:` qualifiers and the unchecked qualifier length, `updated_at` moving on push but not on thread resolution (change-gated polling), implicit `ededed` label creation and its permissions, `gh pr create --head` failing when the user repo is not a fork
- [common/github-stacked-prs.md](common/github-stacked-prs.md) — `gh stack link`, fork PRs cannot be stacked, automatic retarget after the bottom PR merges
- [common/git-remote-discovery.md](common/git-remote-discovery.md) — why `origin`/`upstream` are conventions not contracts
- [common/mermaid-rendering.md](common/mermaid-rendering.md) — Mermaid rendering behaviors: node placement via connections, style color inheritance, subgraph nesting contrast, legend rendering, label quoting, C4 label overlap, `erDiagram` attribute columns
- [common/github-search-and-app-tokens.md](common/github-search-and-app-tokens.md) — search OR needs `advanced_search=true` (repeated `repo:` ANDed there), App installation rate-limit buckets, `markPullRequestReadyForReview` needs contents write and per-installation acceptance
- [common/github-projects-v2-and-gh.md](common/github-projects-v2-and-gh.md) — Projects v2 polling cost, single-select option replacement keeping item values, view API limits, `since` filters, rate-limit behavior, `gh` quoting on PowerShell 5.1, `--attach` uploads, submitted reviews clearing review requests, PR review comments paginating at 30
- [common/powershell-5-1-traps.md](common/powershell-5-1-traps.md) — `ConvertFrom-Json` array unrolling, case-insensitive variables, ANSI source without BOM, `Set-Content` BOM
- [common/sqlite-foreign-keys-pragma.md](common/sqlite-foreign-keys-pragma.md) — `PRAGMA foreign_keys` is silently ignored inside a transaction; table rebuilds set it OFF before `BEGIN` and run `foreign_key_check` before `COMMIT`
- [common/tar-mtime.md](common/tar-mtime.md) — GNU tar mtime handling: default format stores whole seconds (extraction truncates nanoseconds), `--newer` tests mtime or ctime while `--newer-mtime` tests mtime only, filtering does not affect directory traversal, consequences for mtime-based delta transfers
- [common/windows-11-and-powershell-5-1.md](common/windows-11-and-powershell-5-1.md) — Windows 11 Home missing features, `conhost --headless`, whisper-cli VC runtime exit code, Autologon, whisper.cpp Windows releases/model speed, `Get-CimInstance Win32_Process` slow under load, PowerShell 5.1 ExitCode/stderr/BOM/alias traps, Git Bash (MSYS2) argument path conversion (openssl -subj), Schannel curl.exe and private CAs, Python CRLF writes
- [common/vscode-gnome-window-calls.md](common/vscode-gnome-window-calls.md) — GNOME `window-calls` extension facts for VS Code windows: `wm_class` is `com.microsoft.VSCode` not `code`, shared pid across windows making terminal-tab attribution unobservable, `List` response shape and null-title guard, title-to-workspace extraction, `gdbus` vs `psutil.children(recursive=True)` call cost
- [common/openscad-cli-2021.md](common/openscad-cli-2021.md) — OpenSCAD 2021.01 command line: `-D` strings, no `--backend`, headless PNG with `--camera`, 2D SVG export, `rotate_extrude(angle)`, CGAL STL export of unions with text taking minutes
- [common/s3-bucket-count-limits.md](common/s3-bucket-count-limits.md) — bucket-count limits of MinIO (500,000), Amazon S3 (10,000 default), Cloudflare R2 (1,000,000); global S3 namespace; bucket-per-tenant design consequences
- [common/minio-policy-and-distribution.md](common/minio-policy-and-distribution.md) — MinIO policy `Resource` `*` also matching `/` and `?` pinning, `mc admin user info` fields and idempotent policy attach, `dl.min.io` 410 and quay 401 with workarounds

Standards counterpart: [standards/common/documentation-diagrams.md](https://github.com/jewzaam/standards/blob/main/common/documentation-diagrams.md) — prescriptive rules for diagram structure

## Discord

- [discord/bot-rest-api.md](discord/bot-rest-api.md) — message send and reaction endpoints, required headers and limits, permission bits (summing to the invite value), invite URL, Message Content intent and application flags, poll limits, voice message flag and format, upload size limits
- [discord/developer-portal-and-client.md](discord/developer-portal-and-client.md) — private application needs Install Link set to None, Developer Mode location, Copy User ID in the Windows app
- [discord/threads.md](discord/threads.md) — docs-sourced thread facts: auto-unarchive on message unless locked, permissions for posting/un-archiving, `auto_archive_duration` values, name length, unstated rename/creation limits, deletion
- [discord/thread-titles.md](discord/thread-titles.md) — card thread titles carry only `#NN [State] title` and are renamed only on board status change (channel-rename limits); attention is a bell reaction on the thread starter, reconciled after restart

## .NET

- [dotnet/windows-ui-testing.md](dotnet/windows-ui-testing.md) — FlaUI.UIA3 on net10.0-windows, xUnit v3 missing `Parallelization` attribute, WinForms `AccessibleName` as UIA Name
- [dotnet/nina-plugin.md](dotnet/nina-plugin.md) — NINA 3.x C# plugin: build, MEF, mediators, options, HTTP, logging, publishing

## Astronomy data services

- [astro/gaia-tap.md](astro/gaia-tap.md) — Gaia DR3 star counts through the ESA TAP sync endpoint: request shape, box search, which ADQL forms failed
- [astro/weather-forecast-apis.md](astro/weather-forecast-apis.md) — hourly forecast APIs compared: weather.gov, Open-Meteo, MET Norway, 7Timer astro, Astrospheric (coverage, fields, terms)
- [astro/plate-solving.md](astro/plate-solving.md) — ASTAP CLI flags and one-line `.wcs`, database choice and hint sensitivity, brightness-based quad matching failing on stretched jpgs, silent database installers; astrometry.net under Cygwin (build, flags, index series, top-down row flip); tetra3rs thresholds and Gaia limits; scale hypotheses for processed jpgs
- [astro/object-lookup-services.md](astro/object-lookup-services.md) — SIMBAD CfA mirror vs CDS 404, Sesame output, SIMBAD TAP case-sensitive LIKE and padded identifiers, size columns, closed AstroBin API and Cloudflare block
- [astro/nina-target-scheduler.md](astro/nina-target-scheduler.md) — NINA Target Scheduler 5.9.6.1: filter order is exposure plan creation order (not template order), override and smart exposure order, exposure template fields and limits, non-nullable columns, read-only HTTP API and plan preview for checking external database edits, firewall prompt when the API starts
- [astro/nina-planetarium-integration.md](astro/nina-planetarium-integration.md) — NINA 3.2 Stellarium coordinate transfer: plain-HTTP GETs, fields read, 404 when nothing selected, one-way only, closed planetarium enum, rotation reset to 0 and the `Oculars` rotation property, `/api/main/view` coordinates, `Host` header allow-list
- [astro/nina-sequence-files.md](astro/nina-sequence-files.md) — NINA 3.2 sequence JSON: building it with NINA's own classes, instruction names seen, TakeManyExposures structure, binning $ref sharing, target-name file-pattern token, UI Automation cannot see tab content
- [astro/pixinsight-xisf-astrometric-solution.md](astro/pixinsight-xisf-astrometric-solution.md) — XISF masters store the WBPP/ImageSolver solution as `PCL:AstrometricSolution:*` properties (base64 doubles in the XML header), header layout, Float32 attachment pixel data, finding the rotation between a master and a processed jpg by star-only correlation

## Kubernetes

- [kubernetes/argocd-prune-leftovers.md](kubernetes/argocd-prune-leftovers.md) — Argo CD Application without automated prune leaves live objects behind after manifests leave git; delete manually
- [kubernetes/k3s-network-policy.md](kubernetes/k3s-network-policy.md) — k3s embedded kube-router NetworkPolicy: denial shows as `Connection refused` not a timeout; unconfirmed field reports on podSelector-only same-namespace peers
- [kubernetes/applicationset-safety.md](kubernetes/applicationset-safety.md) — Argo CD ApplicationSet safety defaults: `preserveResourcesOnDeletion: true` for stateful generators, `goTemplateOptions: [missingkey=error]` for Go templates
- [kubernetes/argocd-sync-drift.md](kubernetes/argocd-sync-drift.md) — five causes of perpetual Argo CD OutOfSync: `ignoreDifferences` group-key stripping, kubeseal null-timestamp drift, Synced-vs-unchanged-resource distinction, StatefulSet `volumeClaimTemplates` apiVersion/kind fill, Grafana datasource UID name-match preservation; hand-edited resource kept by `ignoreDifferences` + `RespectIgnoreDifferences=true`, `subPath` mounts never update; with `prune: false` a resource or Application removed from git stays (`requiresPruning`, `ComparisonError`), CloudNativePG `Cluster` drift from omitted defaulted list-item fields
- [kubernetes/cert-manager-cluster-ca.md](kubernetes/cert-manager-cluster-ca.md) — one cluster-scoped cert-manager CA issuing into several namespaces: namespaced Issuer limits, ClusterIssuer CA secret in the cluster resource namespace, `rotationPolicy: Never` on the CA, tenant `edit` roles being able to request privileged-subject certificates (`aggregateClusterRoles`)
- [kubernetes/cert-manager-dns01-private-hosts.md](kubernetes/cert-manager-dns01-private-hosts.md) — HTTPS for tailnet-only hosts: DNS-01 provider limits (Namecheap API/DDNS, Cloudflare Free subdomain zones), Cloudflare token scopes, `.dev` HSTS, Secret-mount ordering, Google OAuth client and consent facts, ID token `amr` claim
- [kubernetes/cloudflare-tunnel.md](kubernetes/cloudflare-tunnel.md) — remotely managed Cloudflare Tunnel: dashboard setup, `TUNNEL_TOKEN` connector in Kubernetes, published routes, CNAME to `cfargotunnel.com`, UID 65532, `/ready` metrics endpoint
- [kubernetes/configmap-reload.md](kubernetes/configmap-reload.md) — why the kubelet doesn't restart Pods on CM/Secret content change; Reloader direct-mount gotcha; volume propagation delay up to 1-2 minutes
- [kubernetes/gitops-polling-vs-webhooks.md](kubernetes/gitops-polling-vs-webhooks.md) — pair GitOps polling with webhooks day 1 (Argo CD, Flux)
- [kubernetes/gui-desktop-containers.md](kubernetes/gui-desktop-containers.md) — rootless VNC/noVNC images under PSA restricted (accetto fails, kasmweb works); why a root `USER` line doesn't settle rootless capability (read the entrypoint's `id -u` branch); PixInsight installer-skip and system-package gaps
- [kubernetes/helm-values.md](kubernetes/helm-values.md) — verify Helm value overrides with `helm template` before pushing
- [kubernetes/image-tag-immutability.md](kubernetes/image-tag-immutability.md) — tags are build identifiers, not versions; rotate the tag or pin by digest per build (kubelet `IfNotPresent` caches by tag); path-filtered image workflows build only the touched image
- [kubernetes/job-sync-hooks.md](kubernetes/job-sync-hooks.md) — Jobs are immutable; use Argo CD sync hooks for delete-and-recreate
- [kubernetes/kubectl-run-entrypoints.md](kubernetes/kubectl-run-entrypoints.md) — match `kubectl run -- <args>` to the image's ENTRYPOINT shape
- [kubernetes/longhorn-volume-behavior.md](kubernetes/longhorn-volume-behavior.md) — thin provisioning vs scheduling reservation at op%=100; failure symptoms when nominal budget exhausted; Helm defaultSettings hot-update limitation; space reclamation via Trim Filesystem action vs in-pod fstrim (blocked by restricted PSA); ad-hoc Backup admission webhook EOF on 1.11.x; RWO PVC shared by two pods on the same node, zero-downtime rolling updates with self-affinity
- [kubernetes/longhorn-multipath-lun-claims.md](kubernetes/longhorn-multipath-lun-claims.md) — multipathd claims Longhorn tgt LUNs when their WWID prefix is in /etc/multipath/wwids; mke2fs then refuses "apparently in use by the system"; conf.d WWID blacklist fix
- [kubernetes/openshell-helm-chart.md](kubernetes/openshell-helm-chart.md) — NVIDIA OpenShell Helm chart: chart named `helm-chart` so `nameOverride` decides resource names; `fullnameOverride` renames resources but NOT selector labels (StatefulSet rename hazard); `lookup`-based credential KEK regenerates under `helm template`/Argo; agent-sandbox preflight `fail`; silently-ignored `service.annotations`; manylinux_2_39-only wheels; no CLI/gateway version negotiation; unpullable workload image reported as `ConfigurationPending`; `policy lint` absent in CLI 0.1.9; profile in use by a provider cannot be deleted; workspace modes (`shared` cannot use a separate sandbox namespace, `operator` mode setup, controller RBAC); `gateway add` overwrites the mTLS dir; snap CLI config path; PKI: certgen hook never stores the CA key, chart cert-manager mode is namespaced, external TLS Secrets path, `OU=operator` identity
- [kubernetes/tailscale-operator.md](kubernetes/tailscale-operator.md) — Tailscale K8s operator: ClusterIP Service exposure, port=tailnet-port mapping, port 443 for portless URLs, L4 TCP passthrough (no TLS termination)
- [kubernetes/oomkilled-process-group.md](kubernetes/oomkilled-process-group.md) — OOMKilled kills every process of the container (cgroup v2), requeue-on-start crash loop, emptyDir survival, other containers stay Ready
- [kubernetes/podsecurity-restricted-pod.md](kubernetes/podsecurity-restricted-pod.md) — admission-rejection wall-of-text format and why it surfaces only at admission
- [kubernetes/restricted-pod-child-sandboxing.md](kubernetes/restricted-pod-child-sandboxing.md) — under PSA `restricted` and containerd RuntimeDefault seccomp: `unshare`/`mount`/`clone` namespace flags blocked (no bubblewrap), uid change blocked, Landlock syscalls allowed; checking Landlock on a node
- [kubernetes/resource-limits.md](kubernetes/resource-limits.md) — CFS bandwidth controller throttling mechanics; why CPU limits hurt

## Observability

- [observability/prometheus-alertmanager-rules.md](observability/prometheus-alertmanager-rules.md) — invalid PrometheusRule rejected by the operator webhook and failing the whole Argo CD sync (`vector(time())`), Alertmanager label identity and no re-page on identical labels, PagerDuty maintenance mode drops events, deleted-rule resolve path, exporters sleeping a refresh interval after a racy first poll
- [observability/vector-kubernetes-logs-exclude-namespace.md](observability/vector-kubernetes-logs-exclude-namespace.md) — `extra_field_selector` to drop a namespace from `kubernetes_logs`
- [observability/readiness-probes.md](observability/readiness-probes.md) — why mission-capability vs dependency split matters (ServiceMonitor scrape gaps)
- [observability/loki-recording-rules.md](observability/loki-recording-rules.md) — LogQL recording rule gotchas: timestamp comparison, count_over_time grouping, ruler remote_write config format

## Python

- [python/cross-platform.md](python/cross-platform.md) — Microsoft Store alias mechanism; Smart App Control blocking pip .exe shims
- [python/tkinter.md](python/tkinter.md) — Tkinter menu keyboard shortcuts (underline parameter is visual only, XWayland focus issues, bind_all() requirement, toplevel `<Key>` handler returning "break" starves bind_all, deriving shortcuts from entry underline + invoke(), dock-type/overrideredirect windows not taking click focus), Unicode rendering (supplementary plane broken on Linux), Canvas scroll events (embedded widgets consume events), ttk.Notebook scroll-to-change-tab behavior, text tag bindings vs embedded widgets for row controls (line-height and widget-count cost, tag_bind replaces rather than accumulates), synthesizing clicks on text tags (Motion first, ButtonPress/Release pair)
- [python/web-frameworks.md](python/web-frameworks.md) — FastAPI/uvicorn HTTPS with self-signed certs (browser acceptance requirement, curl -k flag, dev vs production TLS); uvicorn behind a reverse proxy (`FORWARDED_ALLOW_IPS` default is loopback only, so `request.client.host` is the ingress pod and `request.url.scheme` is `http`)
- [python/pillow.md](python/pillow.md) — Pillow decompression-bomb guard: process-global `MAX_IMAGE_PIXELS`, warning above the limit and error above twice it, order-dependent behavior of bare `Image.open`
- [python/faster-whisper-av.md](python/faster-whisper-av.md) — `faster-whisper` 1.2.1 fails with `av` 19 (`open() got an unexpected keyword argument 'metadata_errors'`; its metadata only says `av>=11`); `av` 16.1/17.1/18.1.1 accept the keyword; cap `av<19`
- [python/ddgs-metasearch.md](python/ddgs-metasearch.md) — `ddgs` is a nine-backend metasearch layer not a DuckDuckGo client; `ENGINES` registry; silent fallback on unknown backend names; per-call vs cross-call result diversity; wikipedia/grokipedia as lookups not indexes; yahoo backend is Bing-powered; backend availability volatility; TLS fingerprint as the anti-bot discriminator

## 3D printing

- [3d-printing/openscad-mesh-gotchas.md](3d-printing/openscad-mesh-gotchas.md) — OpenSCAD STL artifacts (touching faces, thin overlaps, vertices on cut planes, mismatched facets), `$fn` not inherited through `use`, `offset()` segments, parse limits, Git Bash path traps for `openscad.exe` and Python, STL checking without a slicer, model sites that block plain fetches

## Node.js

- [node/typescript-native-and-type-stripping.md](node/typescript-native-and-type-stripping.md) — Node 26 runs `.ts` directly (type stripping, erasable syntax, `.ts` import extensions), TypeScript 7 native compiler installs with `--ignore-scripts`, tsconfig flags, `node --test` coverage thresholds
- [node/windows-named-pipes.md](node/windows-named-pipes.md) — Node cannot set a named-pipe ACL on Windows; pipe names are enumerable by other local users

## Web

- [web/ad-blocker-class-names.md](web/ad-blocker-class-names.md) — EasyList cosmetic rules hide `ad-` prefixed classes (`.ad-head`, `.ad-body`, `.ad-bar`): dialogs render empty only with an ad blocker
- [web/aladin-lite-image-layers.md](web/aladin-lite-image-layers.md) — Aladin Lite 3.9.4 image layers take JPEG or PNG only; PNG alpha blends even with `imgFormat` jpeg
- [web/cookie-scoping.md](web/cookie-scoping.md) — `__Host-` prefix requires `Secure`, no `Domain`, `Path=/`; path-limited cookies cannot use it; same-site scoping across hosts; separate host name for privileged pages
- [web/file-url-navigation.md](web/file-url-navigation.md) — http(s) pages cannot navigate to `file://` or UNC links; silent click, "Not allowed to load local resource"
- [web/mediarecorder-formats.md](web/mediarecorder-formats.md) — MediaRecorder has no common audio format across Chromium, Firefox and Safari; probe `isTypeSupported` and sniff the real container
