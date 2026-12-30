# @momentic/wizard

![](https://img.shields.io/badge/Node.js-20%2B-brightgreen?style=flat-square)
[![npm]](https://www.npmjs.com/package/@momentic/wizard)

[npm]: https://img.shields.io/npm/v/@momentic/wizard.svg?style=flat-square

Use the [Momentic](https://momentic.ai) wizard to set up web, iOS, or Android
tests in your project.

**Learn more in the [official documentation](https://momentic.ai/docs)**.

## Get started

Run the wizard inside your project directory:

```bash
npx @momentic/wizard@latest
```

If the directory already has a Momentic config, the wizard checks your browser
installation and offers to configure your coding agent. It skips the sample
test.

For a new project:

1. Choose **Web**, **iOS**, or **Android**. Pass `--platform` to skip this
   prompt.
2. Sign in with your Momentic account in the browser. The wizard skips sign-in
   if it has a valid saved login or API key.
3. The wizard uses your project's package manager to install
   [`momentic`](https://www.npmjs.com/package/momentic) for web or
   [`momentic-mobile`](https://www.npmjs.com/package/momentic-mobile) for iOS
   and Android. Confirm the local project name for `momentic.config.yaml`. The
   wizard writes the config and a sample test. If the prerequisites are met, it
   runs the sample.
4. The wizard opens the sample in the local run viewer while it uploads the
   result to Momentic. Press `Ctrl+C` to stop the viewer. To reopen the same
   run, use the `results view` command the wizard prints.
5. The wizard prints commands to rerun the sample and set up your coding agent,
   plus a
   [GitHub Actions guide](https://momentic.ai/docs/running-tests/ci/github-actions)
   for running tests in CI. Run the setup command in the same project directory
   to choose your agent without running the sample again.

You can inspect the local result without completing web onboarding. When you
visit the dashboard, finish any remaining setup to see your uploaded runs.

## Subcommands

- `momentic-wizard login`: sign in via your browser and save an API key to
  `~/.momentic/auth.json`.
- `momentic-wizard logout`: remove the saved credentials.

## Options

Flags are documented by the CLI itself (defaults, env vars, and choices
included), so run:

```bash
npx @momentic/wizard@latest --help
```

The flags that matter most for CI and coding agents — `-y` / `--yes`,
`--api-key`, `--platform`, and `--editor-tools` — are covered in
[Non-interactive mode](#non-interactive-mode-ci--coding-agents) below.

## Non-interactive mode (CI & coding agents)

The wizard skips terminal prompts when it runs without a TTY, in CI, or with
`-y` / `--yes`.

Non-interactive runs use the dashboard link instead of starting a local viewer.

- **Auth** comes from `--api-key` / `MOMENTIC_API_KEY` (validated against the
  server), falling back to `~/.momentic/auth.json`. In CI or with `--yes`, the
  wizard requires one of these credentials. Without a TTY, the wizard can also
  print a sign-in URL and code for you to use in your browser.
- **Platform** uses `--platform` (defaults to `web`).
- **Project name** uses the directory / `package.json` name.
- **Coding agents** default to the ones detected in your environment plus
  Momentic skills; override with `--editor-tools` (`all`, `none`, or a list such
  as `claude-code,cursor,skills`).

```bash
MOMENTIC_API_KEY=mk_... npx @momentic/wizard@latest --yes
```
