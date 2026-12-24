# Contributing

## Rules

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.**
- **Keep your pull request small and about one subject.** That makes it easier to review.
- **The title of the pull request is a [conventional commit]**, such as
  `fix: read the value of a linked input field`. We squash a pull request into one commit.
  The release tooling reads the title to make the release and the changelog.
- **Report a security vulnerability in private.** Send an email to security@myparcel.nl, and do
  not open a public issue.
- **Please write in English**, so that everyone can understand it. An issue in Dutch is fine
  too.

## Set up the project

You need:

- Node.js 24, version 24.21 or later
- pnpm 12, version 12.11 or later
- `git`, and a clone that has the tags. The build and `pnpm serve` read the latest tag.

Do not use Volta. Its `yarn` does not go through corepack, so the `packageManager` field
in `package.json` does not stop it.

```shell
pnpm install
```

## Build the extension

Start a development build that reloads when you change a file:

```shell
pnpm serve
```

`pnpm serve` builds the MyParcel extension. Set the environment variable `PLATFORM` to
`sendmyparcel` for the other one.

Build the extensions for production, or for production and testing:

```shell
pnpm build
pnpm build:all
```

Build for one environment, or one platform and one environment:

```shell
pnpm build --environment testing
pnpm build myparcel --environment testing
```

A production build is in `dist/<platform>`. Another build is in
`dist/<platform>-<environment>`.

### Load the extension

In your Chromium browser, go to `chrome://extensions` and turn on developer mode. Press
"Load unpacked" and select the folder of the extension that you want from `dist`. For
`pnpm serve`, select the `dist` folder itself. Then press the button of the extension in
your toolbar.

The popup of the extension is the MyParcel backoffice, which is not in this repository. The
backoffice connects to an extension by its ID: `browserExtensionId` in the config of the
backoffice. A build that you load yourself has another ID, which `chrome://extensions` shows.
Without a backoffice that has this ID, you cannot test the messages between the popup and
the extension.

## Run the tests

This repository has no automated test that runs: the test in `test/` is skipped. The pull
request workflow builds the extensions and makes the zip files. Do the same:

```shell
pnpm build:zip
```

Then test your change by hand in Chrome. Load a testing build, and reload a web page. The
console of that page shows `Tab ID:` when the content script and the background script are
connected. A production build does not log this.

## Using Claude

`.claude/settings.json` turns on the Claude Code plugin `external-integrations-basekit` for
MyParcel developers. Only they can read the repository that holds it. For everyone else,
Claude Code cannot load the plugin and works without it.

## More documentation

- [`docs/how-it-works.md`](docs/how-it-works.md): read it before you change how the scripts
  exchange messages, or when you debug the extension.

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary
