# @momentic/wizard

## 1.10.4

### Patch Changes

- 1dbd0e2: The wizard skips the organization name and referral questions. In an interactive terminal, it opens the sample locally while uploading the result to Momentic. Instead of asking you to choose a coding agent, it prints an optional setup command at the end.

## 1.10.3

### Patch Changes

- 1768bab: After your web sample passes, the wizard waits up to two seconds for its run group before opening the dashboard.
- 4af47f7: The wizard uses the same environment for browser sign-in, sample uploads and dashboard links when you set `--server` or `MOMENTIC_SERVER`.
- dff297c: security fixes

## 1.10.2

### Patch Changes

- a5b6e3c: Bump bundled js-yaml to 4.3.3 to fix a denial-of-service advisory.

## 1.10.1

### Patch Changes

- ccc6bd3: The wizard creates a package.json when a project has none, exits with an error when the sample test fails, and its MCP sign-in tip uses your project's package manager.

## 1.10.0

### Minor Changes

- 8c6729c: Use local MCP tools for documentation, run history, and quarantines with one CLI sign-in.

## 1.9.10

### Patch Changes

- 76d9a79: The wizard now retries `npm install` with `--legacy-peer-deps` when your project has a peer-dependency conflict, even when npm prints a long dependency tree.
- cc145e8: On Windows, if npm can't finish installing Momentic because a directory isn't empty, the wizard tells you how to recover.
- ec05ac0: When permissions prevent the wizard from creating `package.json`, it tells you to rerun setup in a project folder you can write to.

## 1.9.9

### Patch Changes

- 1e6619d: Choose Product Hunt as a source during setup.

## 1.9.8

### Patch Changes

- 72527da: Use organization instead of workspace in CLI messages and setup copy.

## 1.9.7

### Patch Changes

- b53f041: Security patches.

## 1.9.6

### Patch Changes

- 90ca3b1: Security patches.

## 1.9.5

### Patch Changes

- 4a6a9a1: Security patches.
- d8f9a4b: Launch installer-configured hosted MCP through qa mcp with the shared CLI login. Plugin connections keep OAuth by default and offer the CLI bridge as an opt-in.

## 1.9.4

### Patch Changes

- bce08d4: Ask whether you found Momentic through ChatGPT, Claude, Gemini, Perplexity or a coding agent instead of one AI search option.
- c5e6db2: Clarify editor setup, MCP connections,
  and the next step after installing skills.
- e2d5859: Register the hosted Momentic MCP server alongside the local server during coding-agent setup, or show connector instructions for Claude Desktop. Sign in to the hosted server on first use.

  Reinstalling keeps your existing launcher; passing `--config` rewrites it with the default command and new config path, dropping version pins and custom arguments. Preserve local settings and API keys, and update recognized hosted connections under their existing names.

## 1.9.3

### Patch Changes

- e34629e: Handle viewer port conflicts, missing app downloads and prompt cancellation, recognize argument errors from duplicate CLI parser installations, stop commands after an upgrade, and keep browser-launch failures recoverable.

## 1.9.2

### Patch Changes

- ecc4f0f: The setup wizard now offers a project picker when run from your home directory, uses the project root when run from a subfolder, lets you paste an API key when browser sign-in expires, and explains how to trust your corporate certificate when HTTPS traffic is intercepted.

## 1.9.1

### Patch Changes

- ed95348: Git commands no longer fail with "Use of GIT_ASKPASS is not permitted" when GIT_ASKPASS, SSH_ASKPASS, GIT_PROXY_COMMAND, or GIT_SSH_COMMAND is set to an empty value.

## 1.9.0

### Minor Changes

- 5c530c9: CLI tests with no browser choice now inherit project and selected-environment settings, with Chromium as the fallback. This also applies to existing files that previously used Chromium when the browser field was absent. Set an explicit Chromium choice to keep that behavior. Cloud-stored test defaults do not change.

  Saving test options preserves explicit overrides, including values that match a default, false, zero and supported null or empty values. Selecting Project default removes the browser field. Existing `Org Default` aliases remain intact during unrelated edits, step saves and moves. Metadata-only saves preserve step versions.

  New wizard tests inherit project browser, viewport and retry settings instead of storing default values.

## 1.8.5

### Patch Changes

- 9883b5e: Remove confetti when opening sample test results after setup.

## 1.8.4

### Patch Changes

- c369a6d: The setup wizard suggests a valid project name when the package or folder name has characters such as dots or underscores, and rejects invalid names at the prompt.

## 1.8.3

### Patch Changes

- bd15974: Security fixes.

## 1.8.2

### Patch Changes

- 4f33b3b: `momentic install-browsers` with no browser now tells you which browsers to pass, and the setup wizard's skipped-sample-test hint includes `chromium` so the suggested command works.

## 1.8.1

### Patch Changes

- eda8900: `install-mcp` now auto-detects Devin via its filesystem markers (`~/.config/devin` for Devin CLI/Desktop, `/opt/.devin` and `~/.devin-files` on Devin VMs), writes the documented `.devin/mcp_config.json` project config (plus `~/.config/devin/mcp_config.json` at user scope), and skips detected clients that cannot take the resolved scope instead of aborting the remaining installs.

## 1.8.0

### Minor Changes

- 557b03a: Add the `v5` visual-assertion agent and make it the default for new and upgraded projects. `momentic upgrade` sets `visual-assertion: v5`, replacing any `v4` or older value.

### Patch Changes

- 424847c: Fix setup flow for headless coding agents: `init` exits with an actionable error in non-TTY shells instead of crashing, `init --yes` now installs skills and attempts MCP wiring, `install-mcp` supports a `devin` client writing project `.mcp.json`, the wizard always installs the skills bundle to `.agents/skills/` unless `--editor-tools none`, and scaffolded tests get readable kebab-case ids.

## 1.7.4

### Patch Changes

- f6e56d5: Update npm page copy and package metadata: descriptions, keywords, homepage, bugs, and README headers.

## 1.7.3

### Patch Changes

- 6939b92: Fix setup install failing with EALLOWSCRIPTS when the wizard is launched via npx, explain common install failures with a suggested fix, and emit a machine-readable error line (momentic-wizard-error:) on stderr with a stable error code for every failure

## 1.7.2

### Patch Changes

- 00a4152: The setup wizard now checks for a configured Android SDK in addition to adb before running the sample test.

## 1.7.1

### Patch Changes

- 586a77e: The wizard now installs the CLI with pnpm versions that reject the `--prod` flag, such as pnpm 12. `NODE_ENV=production` still does not skip the dev dependency.
- 470e36b: Ask personal-email signups to name their workspace during onboarding.
- 1c862ae: Add more "How did you hear about us?" options to the setup wizard: teammate or manager, investor or accelerator, agent directory or MCP listing, newsletter, podcast, conference or event, and billboard.
- 470e36b: Prefill the workspace name prompt with the current org name.

## 1.7.0

### Minor Changes

- 2ba4e90: Bundle the Momentic coding agent skills with the CLIs. Install them with momentic skills, momentic-mobile skills, or mo skills. The CLI asks once when an upgrade ships newer skills, and init and the wizard offer skills and MCP setup.

### Patch Changes

- 70f0c8f: The wizard now writes MCP config with the same installer as `momentic install-mcp`: it targets the project config where the agent supports one, registers the mobile server as `momentic-mobile`, and adds Zed and Gemini CLI.

## 1.6.0

### Minor Changes

- b74cc74: Running the wizard from a directory without a package.json (e.g. a monorepo root) now offers to install into a nested project or create a package.json, instead of failing.

### Patch Changes

- b814254: The wizard skips the browser install and shows the install command when the momentic CLI is not installed.

## 1.5.0

### Minor Changes

- 4ed24d3: Default new and upgraded web projects to `v5` locator and assertion agents with automatic effort routing, and mobile projects to `v2` locators.

## 1.4.1

### Patch Changes

- da2bf5c: Add v2 mobile locator configs

## 1.4.0

### Minor Changes

- 046a8f8: New web projects created with `momentic init` or the onboarding wizard get a documented `momentic.config.yaml`: every option has an explanatory comment, useful options such as hosted browsers (`browser.remoteBrowser`) appear as commented-out hints, and `parallel` defaults to `auto`.

## 1.3.2

### Patch Changes

- 4d6f4f2: Fix spurious git errors when the system uses a non-English locale
- 8116d0c: Enable AI action shorthand by default for newly initialized projects, improve its editor validation, and allow any stable kebab-case V2 ID.
- 4d6f4f2: Fix setup failing with "Couldn't find the binary momentic" in Yarn projects

## 1.3.1

### Patch Changes

- 1d42455: Fix iOS and Android runs failing with "The Chromium browser is not installed": mobile tests and onboarding no longer need a local browser install
- 4c7d62d: The setup wizard no longer stops when your package manager reports a non-zero exit after the Momentic CLI is already installed.

## 1.3.0

### Minor Changes

- 605026d: Allow specifying where you heard about Momentic when selecting "Other" during setup

## 1.2.0

### Minor Changes

- a214e18: Wizard sign-in no longer requires a TTY: without a terminal it prints the device code and URL and waits, and only refuses under CI. Coding agents wired through their own CLI (VS Code, Claude Code, Codex) are marked "not installed" and skipped with an actionable hint instead of failing.

### Patch Changes

- a43c3d3: Show an actionable error when sign-in cannot reach Momentic or WorkOS, instead of a bare "fetch failed" or a misleading "invalid API key" message, and tolerate brief network blips while waiting for browser sign-in to complete.
- c76b925: Show a rotating tip when the CLI starts, and call out in the wizard and CLI next steps that naming a skill (e.g. /momentic-test) is what guarantees your coding agent uses it

## 1.1.3

### Patch Changes

- 5cc53dd: Wire Momentic into VS Code, Claude Code, and Codex even when their CLI is not on your PATH, and stop offering editors whose CLI cannot be found.

## 1.1.2

### Patch Changes

- 2fed62b: Sign-in automatically issues a new code if you don't finish signing in before the first one expires

## 1.1.1

### Patch Changes

- 315c5c3: Fix a rare failure that could corrupt run result archives when they grew past the zip size limit

## 1.1.0

### Minor Changes

- d71e2d7: Answer the onboarding questions directly in the wizard so you can skip them in the app.

### Patch Changes

- 70a2476: Reduce delays from git metadata collection and show preparation progress during AI triage and classification.

## 1.0.6

### Patch Changes

- cb741b8: Show a clear error message when TLS certificate validation fails during setup (e.g. corporate proxies)

## 1.0.5

### Patch Changes

- 66fc2e7: Fix MCP server registration failing when re-running the wizard

## 1.0.4

### Patch Changes

- 91a9ddb: Simplified v2 YAML output no longer includes schema version metadata, default viewport (1920x1080), or default browser type (Chromium).

## 1.0.3

### Patch Changes

- 43bc4aa: The momentic, momentic-mobile, and wizard CLIs now require Node.js ^22.12.0 || >=24.0.0 and exit at startup with an actionable message when run on an unsupported version.

## 1.0.2

### Patch Changes

- 4a2e372: Make onboarding more reliable with an automatic browser-install retry and clearer mobile setup guidance.
- e6831ad: Fix onboarding failing to install browsers and run the sample test under some package managers (e.g. Yarn Berry).

## 1.0.1

### Patch Changes

- 693f21d: Resolve security advisories in bundled dependencies.

## 1.0.0

### Major Changes

- 209ade0: Dropped support for Node.js 20, which has reached end of life. The CLIs now
  require Node.js 22 or newer.

### Patch Changes

- 209ade0: New projects now default to the latest version of each AI agent, pinned to an
  exact sub-version. Pinning keeps the default from changing unexpectedly when a
  newer revision of the same agent ships. Existing projects that already set
  `ai.agentConfig` are unaffected.

## 0.6.3

### Patch Changes

- e42960f: Editor validation setup now also configures autocomplete and inline validation for momentic.config.yaml.

## 0.6.2

### Patch Changes

- 338eb6c: Fix `install-browsers` so installed browsers are no longer unexpectedly removed when another Playwright-based tool shares the same browser cache, which previously caused "required browser executables are not installed" errors when running tests.

## 0.6.1

### Patch Changes

- 0d18573: Improve onboarding reliability: the sample test run and coding-agent setup now resolve their commands more robustly across package managers and platforms, and surface clearer, more actionable error messages when a tool is missing or a step fails.

## 0.6.0

### Minor Changes

- 320bda0: The v4 locator, assertion, and visual-assertion agents are now the recommended default. New projects use them automatically, and existing projects that don't pin those agents in `ai.agentConfig` will pick them up as well. v4 is faster and more reliable than v3.

## 0.5.2

### Patch Changes

- 5cd9248: Skip the sample test run during onboarding when the browser isn't installed, and continue setup instead of stopping
- 74aa15c: Show a clear, actionable message instead of an unexpected crash when sign-in credentials can't be saved due to file permissions

## 0.5.1

### Patch Changes

- cc1d1a1: Show clear messages for missing, moved, or conflicting module files instead of unexpected errors.

## 0.5.0

### Minor Changes

- 3e4e0ee: When run in a directory that already has a Momentic project, the wizard no longer scaffolds tests or changes your config. It now offers to install the Momentic skills, MCP server, and browsers, and prompts you to upgrade when your project is on an older format or your installed Momentic version is behind the latest release.

## 0.4.1

### Patch Changes

- f94d62a: Fixed the onboarding wizard defaulting to npm inside pnpm/yarn monorepos. It now detects the project's package manager even when run from a nested package, and retries npm installs with --legacy-peer-deps when a pre-existing peer-dependency conflict would otherwise block installing the CLI.

## 0.4.0

### Minor Changes

- c3b63ac: The setup wizard now configures editor validation for your project: it detects your installed editors and adds Momentic's JSON Schema associations to the matching settings file (.vscode/settings.json for VS Code, Cursor, and Windsurf, or .zed/settings.json for Zed), so test and module YAML files get autocomplete and inline validation as you write.

### Patch Changes

- ab2f970: Use a cleaner npx command when running CLI commands in npm-based projects
- f7bd477: Fix the setup wizard reporting that Momentic skills were installed when they weren't, so the skills are now reliably installed and available to your coding agents right after setup.

## 0.3.0

### Minor Changes

- e21de6f: The wizard now runs non-interactively in CI and from coding agents (Claude Code, Cursor) instead of hanging on prompts. Without a TTY, or with `-y`/`--yes`, it authenticates from `MOMENTIC_API_KEY`/`--api-key` (falling back to saved credentials) rather than opening a browser sign-in, defaults the platform to web (override with `--platform`), names the project after the directory, and wires Momentic into your coding agents (configurable via `--editor-tools all|none|<list>`). With no credentials it exits with a clear, actionable message instead of stalling.

### Patch Changes

- 5e347e7: Show clearer next steps when run in an already-configured project, display the full sample test output, and run the sample web test in headless mode.

## 0.2.2

### Patch Changes

- 8dbce07: Speed up the first run of the sample test scaffolded during onboarding so it reuses cached element targeting instead of resolving every step with AI

## 0.2.1

### Patch Changes

- e6ca1a7: Reframe the wizard's welcome and sign-in copy when no Momentic credentials exist on the machine yet. First-time runners now see "Create your Momentic account (or sign in if you have one)" instead of language that assumes they already have an account.
- 947ec9b: Internal improvements to the wizard startup flow.

## 0.2.0

### Minor Changes

- 9080050: Scaffold new projects in the simplified v2 file format. `momentic init`, `momentic-mobile init`, and `@momentic/wizard` now create configs with `fileFormat: v2` and emit v2 sample tests. When the wizard finds an existing `momentic.config.yaml`, it stops and points you at `momentic upgrade` / `momentic-mobile upgrade` so the existing project can be brought to the latest format on its own.

## 0.1.13

### Patch Changes

- c9d2aea: Fix wizard crash when installing the Momentic CLI on Windows.

## 0.1.12

### Patch Changes

- 1b6ccf9: Identify authenticated CLI users to product analytics for better support and self-serve activation diagnostics.

## 0.1.11

### Patch Changes

- da10cb2: Fix wizard install errors when run via npx with non-npm package managers.
- 4f2eb35: Improve schema validation performance and error messages

## 0.1.10

### Patch Changes

- c1e6c6f: `momentic-mobile run` now prints the list of scheduled tests before the run starts. Wizard falls back to plain-text logging when stdout is not a TTY.
- 9fce4f9: Capture wizard setup failures with Sentry, a persistent log file at `~/.momentic/logs/`, and richer error messages — including a pre-flight check that points you at the right install command when the chosen package manager isn't on PATH.

## 0.1.9

### Patch Changes

- 0e97050: Surface package manager output when installing the Momentic CLI, so install errors (registry, auth, peer-dep, engine, etc.) are visible instead of hidden behind a generic failure message.

## 0.1.8

### Patch Changes

- 11e7140: Fix "(intermediate value).env is not a function" crash on startup that could occur in some package manager layouts.

## 0.1.7

### Patch Changes

- c358018: Improve reliability of usage telemetry.

## 0.1.6

### Patch Changes

- 4cf851c: Reduce CLI bundle size for faster installs.
- c8b83c5: Improve sign-in telemetry.

## 0.1.5

### Patch Changes

- 9f6c060: End-of-wizard "Next steps" now spells out the two ways to build your next test: open the local editor or prompt your AI editor via the Momentic MCP server.
- 4f9519e: The setup wizard now adds the sample environment(s) the scaffolded test depends on, even when a `momentic.config.yaml` already exists, so the very first run no longer fails with a missing-environment error. Mobile projects also get a sample environment so it's clear how to configure variables. Failures during the sample test, the editor-skills install, and the CLI install now show the full underlying output instead of being truncated to the last few lines. CLI command help, log messages, and READMEs now refer to the "Momentic dashboard" instead of "Momentic Cloud".

## 0.1.4

### Patch Changes

- c284376: Align init and upgrade configs with wizard defaults: add useMemory, failure recovery v2.0, and mobile upgrade command

## 0.1.3

### Patch Changes

- 1fb746c: Add telemetry for the wizard setup flow.
- fd1da59: Generated `momentic.config.yaml` files no longer set an unused default failure-recovery agent version.

## 0.1.2

### Patch Changes

- f3e2678: Surface dashboard URL for failed test runs with --upload-results
- 779165e: Append confetti query param when opening run URL after a successful sample test

## 0.1.1

### Patch Changes

- 878630f: Simplified wizard scaffold tests for faster execution

## 0.1.0

### Minor Changes

- 5d5fe4a: Wizard now picks a single platform (web, iOS, or Android) instead of a
  multiselect, opens the dashboard run URL in your browser as soon as the
  sample test passes, and offers to wire Momentic MCP + skills into Cursor
  or Claude Code via opt-in prompts. iOS / Android prerequisite checks now
  show actionable inline install commands with docs links. Existing
  `momentic.config.yaml` and an already-listed `momentic` /
  `momentic-mobile` dependency are detected and left alone instead of
  clobbered. Subprocess output from dependency installs and sample test
  runs no longer flickers the spinner.
