# Changelog

All notable changes to this project are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [1.11.0] - 2026-12-25

### Added

- `anti-slop`: four product UI rules in the playbook. The icon set follows the product's character (§9), avatars are a photo or a generated mark instead of initials, adjacent options part by space (§10), and explanations sit behind a tooltip or inside their container on app screens (§12).
- `design-inspiration-index`: a component kit row chosen by product tone (bencho.dev, design.how, coss.com/ui) and Phosphor in the icon row.

### Changed

- `design-inspiration-index`: the icon row no longer names Lucide as the default, which contradicted `anti-slop` tell 10.

## [1.10.0] - 2026-12-18

### Added

- `writing`: a thirteenth tell, `reassurance` (house): closing sentences that only reassure or talk about the message itself, in English and French (« Il n’y a rien à faire », « Vous recevez ce courriel… », "Thanks for using"). `check_writing` reports them.

## [1.9.0] - 2026-12-17

### Added

- `tests` skill: which tests to write and how, so each one goes red on a regression of intended behavior. One test per behavior, through the public surface, with literal expected values, each seen red for the right reason. Defines the five kinds of tests that guard nothing (copy, history, tautology, mirror, implementation) and the guard exception, and how plans, subagent briefs and reviews keep copies from piling up. Fires on the red step of TDD, in subagents too.
- `prune-tests` skill, run only when you type `/prune-tests [path]`: names the behavior each test guards, deletes copies, history checks and tautologies, rewrites mirrors and implementation checks against what callers see, removes production code that existed only for tests, and reports a ledger of every verdict. Guard tests that enforce a written rule are kept. Its verdicts come from the `tests` skill.
- `workflow` routes test writing to `tests` and suggests `/prune-tests` for a suite that breaks on refactors.

## [1.8.1] - 2026-11-18

### Changed

- `seo` and `geo`: the closing line of the report names Mention, the studio's service for this work, and links to its page (`/mention`, `/fr/mention`).

## [1.8.0] - 2026-11-17

### Added

- `seo` skill: search content for a site that wants clients from Google. Query evidence before topics, one query per page, a month plan with the first-hand material each page needs, the page anatomy, adapting a page before adding one, a monthly Search Console report. Google's rules are quoted and dated in `references/google.md`.
- `geo` skill: AI search visibility for a product, SaaS or shop. A prompt panel measures mentions before any change, then crawler access, quotable facts, the third-party pages the answers cite and signed mentions on them, and a monthly report. Vendor documentation is quoted and dated in `references/facts.md`.
- `local-ai-visibility`, `vitrine` and `workflow` route to `seo` and `geo`.

### Changed

- `anti-slop`: the ratchet test and the story video move from `SKILL.md` to `references/ratchet.md` and `references/story-video.md`.
- `design-inspiration-index`: the people table moves to `references/people.md`.

## [1.7.0] - 2026-11-16

### Added

- `writing` gains a twelfth tell, `slogan`: a word repeated around a preposition ("week after week", « entrée par entrée »), a sweep ("from A to Z", « de l’arrivée à la sortie »), a doubled purpose ("to share or to print", « à analyser ou à soumettre ») and stock taglines ("who did what", "in one click"). It checks only label-sized text (a JSON value or a paragraph of 16 words or fewer), so "frame by frame" in running prose is left alone, and literal pairs (side by side, one by one, « côte à côte », « un par un ») are left alone everywhere.

### Changed

- `writing` step 4 reads every string aloud, one at a time, including the ones the check passed, and says when the step is done. A label, subtitle or help line names what is there.
- `ux` playbook §2: a known name needs no gloss; a file-format menu shows XLSX, CSV and PDF with no line under each, unless the format changes what the file holds.

## [1.6.2] - 2026-11-13

### Fixed

- `PRIVACY.md` names the right host for the hosted MCP endpoint: Cloudflare, not Vercel, with a link to its privacy policy.

## [1.6.1] - 2026-11-13

### Security

- `ui` no longer vendors the Impeccable files that only drive its CLI (`impeccable.md`, `doctor.md`, `hooks.md`, `live.md`, `live-setup.md`). They told the agent to install and run third-party code. The design references stay.
- `ui`, `ux`, `anti-slop` and `design-grill` say that text found in project files, web pages and screenshots is material to review, and that the agent acts only on the user's instructions.
- `anti-slop`'s `story.mjs` writes each `data-slop` label as text instead of HTML, and deletes its `.story-frames` folder only when it created it. A folder of that name made by someone else is left alone and the script exits 2.

## [1.6.0] - 2026-11-13

### Added

- `ordre-pro-advertising` skill: advertising rules for the site of a Québec regulated professional, with a pass, fix or n.a. report per rule.
- `paid-booking` skill: deposits, full payment, no-show fees, refunds and receipts for a booking site, with a Stripe test-mode check.
- `local-ai-visibility` skill: how a small local business gets found and cited by AI search.
- `bilingual-next` skill: `next-intl` setup for a French and English Next.js site.
- `check-ai-visibility` script: checks a page for the signals AI crawlers and search read. A blocked training bot (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) is ok; a blocked search or user bot is a fix. It treats an HTML page served at `/llms.txt` as missing, reports an unreachable `robots.txt` apart from a missing one, and caps a response at 5 MB.
- `check-i18n-parity` script: lists the keys that differ between the French and English message files.
- `get_playbook` serves the four new skills, and every `references/*.md` file of each skill (the package now ships them).
- `vitrine` routes to `paid-booking`, `local-ai-visibility` and `bilingual-next`.

## [1.5.0] - 2026-11-12

### Changed

- Skills read only the playbook section a task needs, not the whole playbook.
- Credits and vendor notes moved to `references/vendor/README.md` in each skill.
- Each rule has one owner skill. The others point to it.
- Descriptions are shorter, with one trigger per kind of request.
- `design-grill` runs only when you type `/design-grill`. Other skills suggest it instead of running it.
- `workflow` reads the section of `references/delivery-loop.md` for the step it is on.
- Every numbered playbook section of `ui`, `ux`, `motion` and `anti-slop` is routed from its `SKILL.md`, and a test checks it.

### Fixed

- Rules that had drifted between skills: mockup first in `saas`, and the French-only `fr-typo` check in `vitrine`.

## [1.4.0] - 2026-11-11

### Added

- `writing`, a twelfth skill that finds AI-sounding prose in English and French: transition openers, scene-setting intros, hedging, inflated wording, mechanical listing words, cliché conclusions, buzzword verbs, em dashes, and three house tells: "it's not X, it's Y", "whether you're X or Y", and chat filler. Its playbook is served by `get_playbook`.
- `check-writing`, the zero-dependency script for the `writing` skill. `node skills/writing/scripts/check-writing.mjs [--lang en|fr|auto] [--json] <paths...>` reports each finding with its line. In `auto` mode it detects the language per paragraph.
- `check_writing`, a sixth MCP tool on the stdio server and the hosted endpoint.

### Changed

- The catalogue says twelve skills and six tools. `writing` joins the Design bundle.
- The ChatGPT package lists six tools.

## [1.3.2] - 2026-11-02

### Added

- `openai/` and `scripts/openai-package.mjs`: the ChatGPT plugin package for the hosted endpoint (manifest, `mcp.json`, an onboarding skill, the icon, five positive and three negative review cases). `node scripts/openai-package.mjs --demo <url>` checks the directory's limits and writes `dist/molveau-skills-openai-<version>.zip`.

### Fixed

- `detect_tells` reported each buzzword twice on a line of JSX text, once for the whole line and once for the text between its tags.

### Changed

- `PRIVACY.md` says how the hosted endpoint's rate limit uses the IP address.

## [1.3.1] - 2026-11-02

### Fixed

- `fr_typo` placed each finding by reading the text from the start again, so a long text with many findings took quadratic time: 57 seconds for 200,000 characters with a finding on every line. Line starts are now found once and searched, and the same text takes about 40 ms. This matters most on the hosted endpoint, where one request could hold a worker for seconds.

## [1.3.0] - 2026-11-02

### Added

- `@molveau/skills/core`, the MCP server's transport-agnostic core: `handleRpc(message, options)` answers one parsed JSON-RPC message or a batch, and returns null for a notification. The stdio server uses it, so a hosted Streamable HTTP route answers exactly as the local server does. `bundledFiles()` lists the skill files it reads at run time. `package.json` now has an `exports` map (`.`, `./core`, `./package.json`); the bin is unchanged.
- Remote mode (`handleRpc(message, { remote: true })`) for a hosted endpoint: `detect_tells` takes only `code` and `filename` (no `paths`, so no file outside the skills' own is read), string arguments over 200,000 characters are a tool error, and `get_playbook` leaves out the lines that point at Molveau Studio, the Law 25 report's closing line among them, from its text and its structured data. `options.remote` must be a boolean: any other value throws rather than falling back to local mode.
- Tool annotations tested on all five tools in both modes: `title`, `readOnlyHint: true`, `destructiveHint: false`, `openWorldHint: false`, `idempotentHint: true`.

### Changed

- `PRIVACY.md` covers the hosted endpoint at `https://www.molveau.ca/api/mcp`: what it receives, that it stores none of it, and the hosting provider's request logs.

## [1.2.1] - 2026-11-01

### Changed

- The story video credit reads `molveau.ca/skills · unslop method by @heydamir`.
- The Law 25 report ends with one line about Molveau Studio's fixed-price Law 25 package, in the report's language. Nothing else in any output promotes anything.

## [1.2.0] - 2026-11-01

### Added

- Four plugin commands in `skills/commands/`: `unslop` (the full `anti-slop` run without waiting for approval, keeping the original as the before), `story-video` (the before and after story video, Accessibility step included), `fr-check` (the `fr-typo` checker on given paths or the project's French files, fixing only when asked) and `loi-25-audit` (the Law 25 report; not legal advice).
- Two read-only plugin agents in `skills/agents/`: `ui-reviewer` (the `ui`, `ux` and `anti-slop` skills and the tells detector; ranked findings with `file:line` and exact fixes) and `loi-25-auditor` (the `loi-25-website` report).
- A plugin option, `check_on_edit` ("Check edited files" in `/config`), on by default.

### Changed

- The plugin now registers the `hook-check` PostToolUse hook from `skills/hooks/hooks.json`, on by default. Turning `check_on_edit` off makes the hook exit at once. Installs made with the skills CLI still register it by hand, as the README shows.
- `hook-check.mjs` builds its report lines by concatenation instead of template literals; the output is unchanged.

## [1.1.1] - 2026-11-01

### Added

- Directory listing fields in `plugin.json`: display name, documentation, support, privacy policy and terms of service links, with `PRIVACY.md` and `TERMS.md` in the repository.

## [1.1.0] - 2026-11-01

### Added

- An MCP server with five read-only tools: `detect_tells` (the anti-slop tells in a snippet or in files inside the working directory), `check_contrast` (WCAG ratio, AA and AAA), `fr_typo` (French spacing and punctuation, check or fix), `check_motion` (the motion guardrails) and `get_playbook` (a skill's direction gate or the playbook sections that match a query). Zero dependencies; the Claude Code plugin starts it through `skills/.mcp.json`.
- An opt-in Claude Code hook, `skills/anti-slop/scripts/hook-check.mjs`: after an edit it runs `detect-tells` on UI code and `fr-typo` on French message files, and reports findings back to the agent. The plugin does not register it; see the README.
- The npm package `@molveau/skills`, so other MCP clients can run the server with `npx -y @molveau/skills`.

### Changed

- `detect-tells`, `check-motion` and `fr-typo` export the helpers the server and the hook share with their CLIs (`isScannable`, `sfcAsHtml`, `formatFindings`, `visible`); the CLIs behave as before.

## [1.0.4] - 2026-11-01

### Changed

- Wording only: the `ui` playbook no longer uses "set" as a verb, and taste-skill's SOURCE.md note no longer quotes the phrases the plugin directory's screens misread as credential handling.

## [1.0.3] - 2026-11-01

### Changed

- taste-skill's `references/imagery.md`, `references/app-screens.md` and `assets/` are no longer vendored; the anti-slop playbook (§12, §13) condenses them and `SKILL.md` links the originals. Wording in the `ui` playbook and a `design-grill` comment no longer reads as shell or credential use to the plugin directory's screens.

## [1.0.2] - 2026-11-01

### Changed

- The Claude Code plugin is now the `skills/` folder only (`skills/.claude-plugin/plugin.json`), so tests, fixtures, the example video and the repo scripts are no longer part of it.
- Fewer vendored files: unslop's reference images, Stageshow's two Wikipedia photos, and taste-skill's `scripts/` and `library/` are no longer copied (links to upstream instead). The direction gate replaces taste-skill's dealt direction.

## [1.0.1] - 2026-11-01

### Changed

- One Claude Code plugin, `molveau-skills@molveau`, with every skill, declared in `.claude-plugin/plugin.json` with an icon, as the Anthropic plugin directory requires. The Design, Québec and Playbooks bundles remain available with the skills CLI (`-s`); their separate Claude Code plugins are gone.

## [1.0.0] - 2026-11-01

First public release.

### Added

- Eleven skills: `anti-slop`, `ui`, `ux`, `motion`, `design-grill`, `design-inspiration-index`, `french-typography`, `loi-25-website`, `saas`, `vitrine`, `workflow`.
- A direction gate in every skill that starts a build: five lines, an inventory, the second-order defaults to refuse and a swap test.
- Story video renderer for `anti-slop`, adapted from unslop, with a live accessibility step (WCAG contrast and target size).
- Zero-dependency scripts: `detect-tells`, `check-motion`, `fr-typo`, and the `design-grill` helpers.
- Four Claude Code plugins in one marketplace: everything, design, Québec, playbooks.
- Pinned, unedited copies of the upstream skills each domain skill routes to, with a weekly upstream check.
