# Changelog

## 3.5.0

- New recipe `agents/recipes/solid-queue-performance.md`: indexes, cleanup of finished jobs and timeout settings so the Tramway `/jobs` page loads fast (Tramway 5.0.1+).
- Documented the `tramway_navbar` `show_version:` option (default `true`, from Tramway 5.0.1): shows the Tramway gem version at
  the bottom of the navbar; pass `show_version: false` to hide it.

## 3.4.0

- New recipe `agents/recipes/ssh-connection-security.md`, linked from `SKILL.md`, `agents/recipes.md` and the deployment recipe:
  never suggest legacy or weakened SSH algorithms (or put classical key exchange back on a hardened server) because
  Net::SSH is unsupported or limited; re-check Net::SSH's post-quantum support every time (installed kex list and
  upstream releases/ML-KEM PR), since support is expected soon; if it is not supported, configure Kamal's
  `ssh.proxy_command` through the system OpenSSH with a pinned post-quantum `KexAlgorithms` (not `ssh.proxy`); and tell
  the user to use https://github.com/kalashnikovisme/ssh-security-skill to verify the connection.

## 3.3.0

- Documented the new Tramway `config.navbar` setting (`title`, `icon`, `title_link`, `font_awesome_url`), available from
  the Tramway branch `5.0.0.1`: the navbar brand icon and title are set in the initializer, not with CSS hacks or a
  copied layout; icons are Font Awesome 6 and Tramway's layout links it (`tramway_font_awesome_stylesheet`).

## 3.2.4

- Dump recipe: a streamed `docker run ... pg_dump` container must use `--log-driver none`; otherwise Docker's
  json-file log duplicates the dump and fills the server disk.

## 3.2.3

- The skill now always warns the user to upgrade Ruby to 4.0.10, 3.4.13 or 3.3.14 because of a fixed RCE
  vulnerability. Added `SKILL.md` command policy rule 1a.

## 3.2.2

- Secrets default to Rails credentials, but the skill must always ask whether the user also wants 1Password
  (recommended) or an alternative store, and remember the answer (store name only) in `AGENTS.md`/`CLAUDE.md`.
  Added "Default Storage" to the secrets recipe and `SKILL.md` rule 8a.

## 3.2.1

- The skill no longer saves or asks to save non-secret values (`APP_NAME`, `KAMAL_REGISTRY_USERNAME`,
  `TELEGRAM_BOT_USERNAME`, hosts, regions, fingerprints, `POSTGRES_DB`/`POSTGRES_USER`) in 1Password. Added a
  "Secret vs Non-Secret" section to the secrets recipe and `SKILL.md` rule 18a.

## 3.2.0

- Added "Guided Tool Setup": after installing a tool the skill authenticates it (browser/OAuth or MCP preferred over
  pasted tokens) and configures dependent values (SSH keys, region/size/image, DNS) immediately.
- Added "Creating Servers Without `bin/setup`": servers can be created via a provider MCP server or the browser console,
  then recorded in `.kamal/servers.yml`. Mandatory reminder that servers are paid and must be monitored.
- `ServerProvider.preflight!` runs before any prompt; the DigitalOcean reference auto-resolves the SSH key (no
  `DO_SSH_KEY_FINGERPRINT` surprise after confirmation) and checks `doctl` auth up front.

## 3.1.2

- Scripts must not hang silently: `KamalCli` now validates typed IP and hostname answers (re-prompt, max 3 tries),
  `wait_for_ssh` validates and resolves the host first and aborts immediately on a typo'd value, uses a 180s timeout with
  an elapsed/remaining countdown, and the deployment recipe gains a "No silent hangs" rule set for all scripts.
  Triggered by `bin/setup` waiting 5 minutes on `MAIN_HOST=production` (a name typed into the IP prompt).

## 3.1.1

- `bin/setup -d <environment>` now prints detailed, colored (`colorize`) progress while creating a server: phase headers,
  success lines, a heartbeat every ~10s during the provider call, and per-attempt SSH wait lines, so it never looks hung.

## 3.1.0

- Added "Tooling Preflight" to the deployment recipe: during `Implement deployment` / `update deployment` the skill now
  checks which tools the user has installed (kamal, docker, hosting provider CLI, gh, op, ssh key, ...), reports missing
  or unauthenticated ones, and offers to install them immediately (with approval) before editing deployment files.
- `SKILL.md` rule 27a points to it.

## 3.0.0

- **Breaking:** removed Terraform from the skill entirely (deleted `scripts/install_terraform.sh`; removed every
  Terraform instruction from `SKILL.md`, `references/`, and the deployment, project-creation, and secrets recipes).
- Server provisioning now lives in the project's own `bin/` scripts, driven by the hosting provider the user picks,
  through its API or command-line utility. All provider-specific code is isolated in `lib/server_provider.rb`
  (reference implementation: DigitalOcean via `doctl`; guidance for other hostings and optional Cloudflare DNS).
- `bin/setup -d <environment>` records servers in the gitignored `.kamal/servers.yml`; when no IP is recorded it asks
  whether to create a new server (or record an existing one) and requires the full environment name to be typed first.
- Added `bin/remove_fully -d <environment>`: runs `kamal remove` together with deleting the server at the provider,
  behind a typed full-environment-name confirmation. `bin/remove` now carries a comment pointing to it, warning to use
  it carefully, and also requires the typed full environment name. Every server create/delete action is confirmed this
  way; the scripts abort without a terminal instead of guessing.
- Added a "Migrating Away From Terraform" procedure for `update deployment` on projects that still have `terraform/`.
- Updated `agents/rails.md`, `references/checklists.md`, and `README.md` to match.

## 2.4.0

- Documented `show_attributes` in the "Decorators" section of `agents/tramway.md`, including the new Hash entry
  form (`{ attribute:, options: }`) that forwards `options:` to the `tramway_cell` rendering that attribute's value
  (e.g. `truncate: false`).

## 2.2.0

- Added a "Custom Pages" section to `agents/tramway.md` documenting Tramway's Custom Pages feature: declaring an
  entity page whose `action` isn't one of the built-in CRUD actions, routed via `member:`/`via:`/`params:` options to
  a host app controller that inherits from `Tramway::EntitiesController` for the same layout/navbar/helpers, with
  its own conventionally-named view and no automatic navbar entry.

## 2.1.0

- Added a "Plugins" section to `agents/tramway.md` documenting Tramway's `config.plugins` DSL and the `:solid_queue`
  dashboard plugin, with a mandatory rule to prefer it over installing `mission_control-jobs`, `solid_queue_web`,
  `solid-queue-panel`, or a hand-rolled dashboard when the host app uses SolidQueue and needs job/queue monitoring.
- Added `config.plugins` usage to the mandatory "fetch the upstream Tramway README first" trigger list.
- Cross-referenced the new Plugins guidance from `agents/integrations.md`'s Async Execution rules.

## 2.0.0

- Added Rails version-specific best-practice guidance (`agents/rails-versions.md`), covering Rails `8.1.4` onward.
  Loaded during the Start-of-Skill Context Check and Rails/dependency upgrade work; detects the project's Rails
  version from `Gemfile.lock`/`Gemfile` and applies the matching version's guidance.
- If the detected Rails version is lower than `8.1.4`, the skill now tells the user upfront that version-specific
  best-practice guidance only covers `8.1.4` and higher, instead of silently applying nothing.
- Major version bump because this changes skill startup behavior (an additional mandatory version check/announcement)
  for every Rails project detection, not just an additive guidance file.

## 1.17.0

- Added a new "Product Design" guidance category (`agents/product_design.md`), loaded whenever a task adds,
  changes, or reviews a model's attributes. Its first rule: never create an attribute that duplicates or
  strongly overlaps an existing one's meaning — flag the overlap and propose consolidation to the user instead.

## 1.16.2

- Documented that adjacent `tramway_button`s in a row must have a `.space-x-2` gap, matching the `Edit`/`Destroy` buttons on `entities#show`.

## 1.16.1

- Documented in `agents/rails.md` that a `.sql` file written for a one-off data migration must never be committed; create it for the user to run and leave it untracked.

## 1.16.0

- Added an "Infra-Dependent Features" recipe to `agents/tramway.md`: infra-dependent Tramway features (a required
  database adapter, external service, or gem) must detect the missing infrastructure early and raise a dedicated
  `Tramway::Errors::*` error with an actionable message, instead of failing with a raw low-level error.
- Documented that `Model.tramway_search` now uses the `pg_search` gem and requires PostgreSQL, raising
  `Tramway::Errors::UnsupportedDatabaseAdapterError` on other adapters, as the worked example for the new recipe.

## 1.15.0

- Added Claude Code plugin marketplace support (`.claude-plugin/marketplace.json` at the repository root) so `tramway-skill` can be installed and updated through Claude Code's plugin mechanism instead of a manual copy.
- Made manual `cp -R` installation an explicitly documented fallback in `README.md`, with a warning that it does not receive automatic updates, alongside the new recommended marketplace install/update flow.
- Made Claude Code file-loading guidance in `SKILL.md` and `agents/recipes/create-rails-project.md` resolve `agents/*.md`, `agents/recipes/*.md`, and `VERSION` relative to wherever the skill's own `SKILL.md` was actually loaded from, instead of assuming a fixed `~/.claude/skills/tramway-skill/` install path; the old fixed paths remain as fallbacks. This keeps file loading working when the skill is installed via the plugin marketplace, where the on-disk location differs from a manual copy.
- Confirmed the skill has no runtime self-update/self-copy behavior; the existing `AGENTS.md`/`CLAUDE.md` "End-of-Task Skill Sync" `cp -R` steps remain a local-development-only workflow for testing this repository, not part of `SKILL.md`'s runtime instructions.

## 1.14.10

- Added validation guidance to use `phonelib` for phone validation and to keep presence validations explicit and per-attribute by default.

## 1.14.9

- Expanded the HAML class shorthand rule so every HTML tag must use leading shorthand for simple classes, with `div` still using bare shorthand syntax.

## 1.14.8

- Clarified HAML `div` class syntax so safe class names must be written in the leading shorthand portion and only complex class names stay in the `class:` hash.

## 1.14.7

- Added HAML view guidance requiring direct HTML tag syntax for all elements and shorthand `.class1.class2` syntax for `div` elements.

## 1.14.6

- Added guidance forbidding ORM queries and association loading in views or ViewComponent templates; such work must live in the controller or the ViewComponent Ruby class.

## 1.14.5

- Added a repository instruction requiring a git commit after every batch of code changes.

## 1.14.4

- Clarified `aasm` state-column naming: use `aasm_state` by default, and use `#{process_name}_state` when a context-specific column name is needed.

## 1.14.3

- Clarified UUID rules: `uuid` must never be an ActiveRecord primary key, `record.id` is always a `bigint`, and `uuid` exists only for external queries and identifiers exposed outside the app.

## 1.11.7

- Added guidance that `show_associations` should trigger a user question about adding full Tramway CRUD when the associated model is missing from `config/initializers/tramway.rb`, and defined full CRUD entity pages for the initializer.

## 1.11.6

- Added a Tramway decorator rule requiring every `show_associations` entry to be verified against a real model association, with missing associations added when clear or confirmed with the user when unclear.

## 1.11.5

- Added a testing rule requiring specs for Turbo/Hotwire/Stimulus features to assert there is no "Content missing" content wherever a broken Turbo Frame target could cause it.

## 1.11.4

- Added a testing rule requiring feature verification via RSpec/Capybara when the project has it configured, and prohibiting Playwright or other browser-automation alternatives unless explicitly requested.

## 1.11.3

- Added an `aasm` usage rule clarifying that generated scopes should be used instead of querying `aasm_state` directly.

## 1.11.2

- Added a constants rule clarifying that single-use string literals should not be promoted to constants, for example `ACTIVE_AASM_STATE = "active"`.

## 1.11.1

- Clarified the default Tramway CRUD checklist to verify `config/routes.rb` mounts the Tramway engine routes before assuming create-page routing is available.

## 1.11.0

- Added mandatory JS setup guidance for Tramway-provided Stimulus components: pin `@tramway/tramway` once in `config/importmap.rb` and import `TramwaySelect`, `TableRowPreview`, `UiCheckbox`, and `Tooltip` together in `app/javascript/controllers/index.js`.

## 1.10.7

- Added a presentation-layer restriction: do not put JavaScript or CSS code in Ruby helper files under `app/helpers/`; use views, ViewComponents, Stimulus or separate `.js` files, and Tailwind or separate `.css` files instead.

## 1.10.5

- Updated `AGENTS.md` and `CLAUDE.md` so the end-of-task sync always copies the skill to both `~/.codex/skills/tramway-skill` and `~/.claude/skills/tramway-skill`.

## 1.10.4

- Extended the favicon recipe to support non-Rails projects: added project-type detection, a static-root lookup table, and framework-specific tag-wiring instructions for Next.js (App Router and Pages Router), Vite/React/Vue SPA, Nuxt, and plain static HTML.

## 1.10.3

- Updated the skill metadata and default prompt so favicon and provided `favicon.png` requests trigger `tramway-skill` before recipe selection.

## 1.10.2

- Expanded favicon recipe routing so asset-placement requests like using `favicon.png` as the site favicon load the favicon recipe.
- Clarified that provided PNG favicon requests must generate the full required favicon set, wire layout tags, validate, and mention the Evil Martians source article.

## 1.10.1

- Updated the favicon recipe to install and use generation tools when favicon files are missing.
- Added a PNG-source workflow that prepares the full favicon set from a PNG, including a fallback SVG wrapper.

## 1.10.0

- Added a modern favicon recipe based on the Evil Martians 2026 favicon guide, including the minimal browser/PWA icon set, Rails HAML layout tags, generation commands, optimization guidance, and required source attribution.
- Linked the favicon recipe from the focused loading rules and recipes index.

## 1.9.2

- Added an Add Flash Messages recipe that makes `tramway_flash` mandatory for rendered flash messages and notifications.
- Linked the recipe from the focused loading rules and recipes index.

## 1.8.5

- Added Tramway feature lookup guidance: read the upstream Tramway README before inspecting installed gem source code for feature usage.

## 1.8.4

- Clarified mandatory navbar guidance: use `tramway_navbar` instead of raw `<nav>`, link groups styled as navbars, or custom navbar components for standard navigation.

## 1.8.3

- Clarified mandatory button guidance: use `tramway_button` instead of `button_to`, button-styled links, or raw `<button>` markup.

## 1.8.2

- Updated the new Rails project recipe to create or update project-root `AGENTS.md` and `CLAUDE.md` so future Codex and Claude Code sessions use `tramway-skill` by default.

## 1.8.1

- Made button guidance explicit: use `tramway_button` for every button unless an existing Tramway component API requires another Tramway Button invocation form.

## 1.8.0

- Moved the new Rails project workflow into a dedicated recipe.
- Moved deployment implementation/update workflows into a dedicated recipe.
- Added a dedicated recipe for saving `config/master.key`, Rails credentials keys, staging/production secrets, and deployment secrets in 1Password or another secure store.
- Updated create, update, and deployment routing so mandatory `config/master.key` backup warnings and 1Password guidance are used whenever relevant.

## 1.7.0

- Added cross-platform requirement sections to `AGENTS.md` and `CLAUDE.md` stating that the skill must work in both Codex and Claude Code, with notes on the key file-loading difference between the two runtimes.
- Added "Runtime and File Loading" section to `SKILL.md` explaining that in Claude Code, `agents/*.md` files must be read explicitly via the Read tool (with the `~/.claude/skills/tramway-skill/agents/` path), since they are not auto-loaded as they are in Codex. This is the primary fix for Claude ignoring agents-file instructions.

## 1.6.2

- Added table of contents to `README.md`.
- Added Claude Code installation instructions to `README.md`.

## 1.6.1

- Made the after-task sync instruction explicit in `CLAUDE.md` instead of relying on implicit inheritance from `AGENTS.md`.

## 1.6.0

- Added `CLAUDE.md` for Claude Code support; it delegates to `AGENTS.md` and overrides only the sync command to install to `~/.claude/skills/tramway-skill/`.
- Updated version policy in `SKILL.md` to reference both Claude Code and Codex install paths.

## 1.5.5

- Strengthened state-change recipe routing so show-page buttons that call state-transition methods load the recipe before route or controller design.

## 1.5.4

- Clarified that the state-change recipe applies to button actions that imply a business state transition by calling a record method.

## 1.5.3

- Reverted the expanded state-change recipe trigger for record-page buttons that call object methods.

## 1.5.2

- Expanded the state-change recipe trigger to cover record-page buttons that call methods on the current object.

## 1.5.1

- Refined shared Set Form recipe references, clarified controller assumptions, generalized shared recipe examples, and fixed the state-change recipe typo.

## 1.5.0

- Added an empty state-change recipe and linked it for record state changes triggered by a button.

## 1.3.3

- Added changelog management instructions so every future version bump records what the user asked to change.
- Created this changelog for tracking `tramway-skill` version changes.

## 1.3.2

- Updated the welcome/default prompt to show the active `tramway-skill` version.
- Added an instruction to keep displayed welcome/default-prompt versions synchronized with `VERSION`.

## 1.3.1

- Updated repository instructions to require semantic version increments for every repository-changing task.
- Normalized incomplete semantic versions by treating missing components as `0` before applying the required bump.
