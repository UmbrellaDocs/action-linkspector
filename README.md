[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-action%20linkspector-brightgreen?style=for-the-badge)](https://github.com/marketplace/actions/run-linkspector-with-reviewdog)
![GitHub Release](https://img.shields.io/github/v/release/UmbrellaDocs/action-linkspector?style=for-the-badge)
[![NPM](https://img.shields.io/npm/v/@umbrelladocs/linkspector?style=for-the-badge)](https://www.npmjs.com/package/@umbrelladocs/linkspector)
[![MCP](https://img.shields.io/badge/MCP%20Server-Linkspector_MCP-brightgreen?logo=modelcontextprotocol&style=for-the-badge)](https://github.com/UmbrellaDocs/linkspector-mcp)
<a href="https://liberapay.com/gaurav-nelson/donate"><img alt="Donate using Liberapay" src="https://liberapay.com/assets/widgets/donate.svg"></a>

# GitHub action: Run 💀Linkspector with 🐶Reviewdog

This action runs [Linkspector](https://github.com/UmbrellaDocs/linkspector) with [Reviewdog](https://github.com/reviewdog/reviewdog) on pull requests to improve the quality of your content.

## Trusted by

<table>
<tr>
<td align="center" width="120">
<a href="https://github.com/OAI/OpenAPI-Specification/blob/main/.github/workflows/validate-markdown.yaml">
<img src="https://github.com/OAI.png" width="50" height="50" alt="OAI" /><br />
<b>OAI</b><br />
<sub>OpenAPI-Specification ⭐ 31K</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/deviantony/docker-elk/blob/main/.github/workflows/docs.yml">
<img src="https://github.com/deviantony.png" width="50" height="50" alt="deviantony" /><br />
<b>deviantony</b><br />
<sub>docker-elk ⭐ 18K</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/coder/coder/blob/main/.github/workflows/weekly-docs.yaml">
<img src="https://github.com/coder.png" width="50" height="50" alt="Coder" /><br />
<b>Coder</b><br />
<sub>coder ⭐ 13K</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/microsoft/winget-pkgs">
<img src="https://github.com/microsoft.png" width="50" height="50" alt="Microsoft" /><br />
<b>Microsoft</b><br />
<sub>winget-pkgs ⭐ 10K</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/fmhy/edit">
<img src="https://github.com/fmhy.png" width="50" height="50" alt="FMHY" /><br />
<b>FMHY</b><br />
<sub>edit ⭐ 10K</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/dotnet/dotnet-docker/blob/main/.github/workflows/check-markdown-links.yml">
<img src="https://github.com/dotnet.png" width="50" height="50" alt="dotnet" /><br />
<b>.NET</b><br />
<sub>dotnet-docker</sub>
</a>
</td>
</tr>
<tr>
<td align="center" width="120">
<a href="https://github.com/sayanarijit/xplr/blob/main/.github/workflows/ci.yml">
<img src="https://github.com/sayanarijit.png" width="50" height="50" alt="sayanarijit" /><br />
<b>sayanarijit</b><br />
<sub>xplr</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/JabRef/jabref/blob/main/.github/workflows/check-links.yml">
<img src="https://github.com/JabRef.png" width="50" height="50" alt="JabRef" /><br />
<b>JabRef</b><br />
<sub>jabref</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/morrownr/USB-WiFi/blob/main/.github/workflows/markdown-ci.yml">
<img src="https://github.com/morrownr.png" width="50" height="50" alt="morrownr" /><br />
<b>morrownr</b><br />
<sub>USB-WiFi</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/GradleUp/shadow/blob/main/.github/workflows/links.yml">
<img src="https://github.com/GradleUp.png" width="50" height="50" alt="GradleUp" /><br />
<b>GradleUp</b><br />
<sub>shadow</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/openthread/openthread">
<img src="https://github.com/openthread.png" width="50" height="50" alt="OpenThread" /><br />
<b>OpenThread</b><br />
<sub>openthread</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/wild-linker/wild">
<img src="https://github.com/wild-linker.png" width="50" height="50" alt="wild-linker" /><br />
<b>wild-linker</b><br />
<sub>wild</sub>
</a>
</td>
</tr>
<tr>
<td align="center" width="120">
<a href="https://github.com/ddev/ddev/blob/main/.github/workflows/docs-check.yml">
<img src="https://github.com/ddev.png" width="50" height="50" alt="DDEV" /><br />
<b>DDEV</b><br />
<sub>ddev</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/vllm-project/llm-compressor/blob/main/.github/workflows/linkcheck.yml">
<img src="https://github.com/vllm-project.png" width="50" height="50" alt="vLLM" /><br />
<b>vLLM</b><br />
<sub>llm-compressor</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/ava-labs/avalanchego">
<img src="https://github.com/ava-labs.png" width="50" height="50" alt="Ava Labs" /><br />
<b>Ava Labs</b><br />
<sub>avalanchego</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/dotnet/source-build/blob/main/.github/workflows/check-markdown-links.yml">
<img src="https://github.com/dotnet.png" width="50" height="50" alt="dotnet" /><br />
<b>.NET</b><br />
<sub>source-build</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/SAP/abap-file-formats/blob/main/.github/workflows/markdown-link-check.yml">
<img src="https://github.com/SAP.png" width="50" height="50" alt="SAP" /><br />
<b>SAP</b><br />
<sub>abap-file-formats</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/open-telemetry/opentelemetry-ruby/blob/main/.github/workflows/ci-markdown-link.yml">
<img src="https://github.com/open-telemetry.png" width="50" height="50" alt="OpenTelemetry" /><br />
<b>OpenTelemetry</b><br />
<sub>opentelemetry-ruby</sub>
</a>
</td>
</tr>
<tr>
<td align="center" width="120">
<a href="https://github.com/finos/spring-bot/blob/spring-bot-master/.github/workflows/checklinks.yml">
<img src="https://github.com/finos.png" width="50" height="50" alt="FINOS" /><br />
<b>FINOS</b><br />
<sub>spring-bot</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/Azure-Samples/azure-spring-boot-samples/blob/main/.github/workflows/markdown-link-check.yml">
<img src="https://github.com/Azure-Samples.png" width="50" height="50" alt="Azure" /><br />
<b>Azure</b><br />
<sub>spring-boot-samples</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/solarwinds/apm-ruby/blob/main/.github/workflows/ci-markdown-link.yml">
<img src="https://github.com/solarwinds.png" width="50" height="50" alt="SolarWinds" /><br />
<b>SolarWinds</b><br />
<sub>apm-ruby</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/jenkinsci/autograding-plugin/blob/main/.github/workflows/check-md-links.yml">
<img src="https://github.com/jenkinsci.png" width="50" height="50" alt="Jenkins" /><br />
<b>Jenkins</b><br />
<sub>autograding-plugin</sub>
</a>
</td>
<td align="center" width="120">
<a href="https://github.com/riscv/learn/blob/main/.github/workflows/linkcheck.yml">
<img src="https://github.com/riscv.png" width="50" height="50" alt="RISC-V" /><br />
<b>RISC-V</b><br />
<sub>learn</sub>
</a>
</td>
</tr>
<tr>
<td align="center" colspan="6">
<a href="https://github.com/search?q=uses%3A+umbrelladocs%2Faction-linkspector%40v1&type=code">
<b>and many more...</b>
</a>
</td>
</tr>
</table>

Linkspector is free and actively maintained. If it saves you time, or catches that one broken link before your users do, please consider sponsoring. Your support keeps the project alive, funds new features, and helps me dedicate more time to it.

[**Sponsor on GitHub**](https://github.com/sponsors/UmbrellaDocs) · [Donate via Liberapay](https://liberapay.com/gaurav-nelson/)

---

## How to use

1. Create a new file in your repository `.github/workflows/action.yml`.
1. Copy-paste the following workflow in your `action.yml` file:

   ```yaml
   name: Linkspector
   on: [pull_request]
   jobs:
     check-links:
       name: runner / linkspector
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v5
         - name: Run linkspector
           uses: umbrelladocs/action-linkspector@v1
           with:
             github_token: ${{ secrets.github_token }}
             reporter: github-pr-review
             fail_level: any
   ```

## Action inputs

### `github_token`

(Optional) `${{ github.token }}` is used by default.

On github.com, the action also passes this token to Linkspector as `GITHUB_TOKEN`. Linkspector uses it for requests to `github.com` and the GitHub API, which helps avoid HTTP 429 (Too Many Requests) errors. To use a different token for link checking, set the `GITHUB_TOKEN` environment variable on the step.

### `level`

(Optional) Report level for reviewdog [info,warning,error].
It's same as `-level` flag of reviewdog. With the `github-check` and `github-pr-check` reporters, it sets the outcome of the check when there are results to report: `error` fails the check, and `info` or `warning` makes it neutral. It doesn't change the severity of the results.

### `reporter`

Reporter of reviewdog command [github-pr-check,github-pr-review,github-check].
Default is `github-check`.
`github-pr-review` can use Markdown and add a link to rule page in reviewdog reports.

For more details, see [Reporters](https://github.com/reviewdog/reviewdog?tab=readme-ov-file#reporters).

### `filter_mode`

(Optional) Filtering mode for the reviewdog command [added,diff_context,file,nofilter], the default value is `added`.
- `added`: Show errors only in the added lines (with the `+` prefix).
- `diff_context`: Show errors in the diff context, that is changed lines +-N lines (N=3 for example).
- `file`: Show errors for added and modified files even if the results are not in actual diff.
- `nofilter`: Show all errors across all files.

For more details, please see [Filter mode support table](https://github.com/reviewdog/reviewdog?tab=readme-ov-file#filter-mode-support-table).

### `fail_level`

(Optional)  Exit code for reviewdog when errors are found with severity greater than or equal to the given level [none,any,info,warning,error].
Default is `none`.

### `fail_on_error`

(Optional, deprecated) Exit code for reviewdog when errors are found [true,false]. This option is ignored if `fail_level` is used.
Default is `false`.

### `reviewdog_flags`

(Optional) Additional reviewdog flags.

### `config_file`

(Optional) Path to your linkspector configuration file `.linkspector.yml`.
For the available options, see [Linkspector configuration](#linkspector-configuration).

### `check_archived`

(Optional) Report links to archived GitHub repositories as warnings [true,false].
Default is `false`.

To fail only on broken links and not on these warnings, set `reporter` to `github-pr-review` and `fail_level` to `error`. With the `github-check` and `github-pr-check` reporters, the default `level` of `error` fails the check for warnings too.

### `show_stats`

(Optional) Show statistics about the checked links [true,false].
Default is `false`.

**Note:** Enabling the `show_stats` option causes Linkspector to run twice: once for reporting and again to collect statistics. Using this will increase the total run time of the action.

## Linkspector configuration

Add a `.linkspector.yml` file to your repository to choose what Linkspector checks. For example:

```yaml
dirs:
  - .
excludedDirs:
  - ./node_modules
ignorePatterns:
  - pattern: '^https://example\.com/skip/.*$'
confirmNotFoundInBrowser: false
```

You can set these options:

| Option | Description |
| --- | --- |
| [`files`](https://github.com/UmbrellaDocs/linkspector#files-to-check) | Files to check. Required if `dirs` is not set. |
| [`dirs`](https://github.com/UmbrellaDocs/linkspector#directories-to-search) | Directories to search for files. Required if `files` is not set. |
| [`excludedFiles`](https://github.com/UmbrellaDocs/linkspector#excluded-files) | Files to skip. |
| [`excludedDirs`](https://github.com/UmbrellaDocs/linkspector#excluded-directories) | Directories to skip. |
| [`fileExtensions`](https://github.com/UmbrellaDocs/linkspector#file-extensions) | File extensions to check. Default is `md`. |
| [`baseUrl`](https://github.com/UmbrellaDocs/linkspector#base-url) | Base URL for relative links. |
| [`ignorePatterns`](https://github.com/UmbrellaDocs/linkspector#ignore-patterns) | Regular expressions for URLs to skip. |
| [`replacementPatterns`](https://github.com/UmbrellaDocs/linkspector#replacement-patterns) | Regular expressions to find and replace in URLs before checking them. |
| [`aliveStatusCodes`](https://github.com/UmbrellaDocs/linkspector#alive-status-codes) | More HTTP status codes to accept as working. |
| [`useGitIgnore`](https://github.com/UmbrellaDocs/linkspector#use-gitignore) | Follow `.gitignore` rules. Default is `true`. |
| [`modifiedFilesOnly`](https://github.com/UmbrellaDocs/linkspector#check-modified-files-only) | Check only the files changed in the last commit. |
| [`httpHeaders`](https://github.com/UmbrellaDocs/linkspector#http-headers) | HTTP headers to send to specific URLs. |
| [`followRedirects`](https://github.com/UmbrellaDocs/linkspector#follow-redirects) | Follow redirects. If `false`, redirects are reported as errors. Default is `true`. |
| [`timeout`](https://github.com/UmbrellaDocs/linkspector#timeout) | Request timeout in milliseconds. Default is `30000`. |
| [`retryCount`](https://github.com/UmbrellaDocs/linkspector#retry-count) | Number of times to retry a request. Default is `3`. |
| [`userAgent`](https://github.com/UmbrellaDocs/linkspector#user-agent) | Custom `User-Agent` string. |
| [`ignoreSslErrors`](https://github.com/UmbrellaDocs/linkspector#ignore-ssl-errors) | Skip SSL certificate validation. |
| [`checkGithubArchived`](https://github.com/UmbrellaDocs/linkspector#check-github-archived) | Report links to archived GitHub repositories as warnings. Same as the `check_archived` input. |
| [`confirmNotFoundInBrowser`](https://github.com/UmbrellaDocs/linkspector#confirm-not-found-in-browser) | Open links that return 404 or 410 in Chrome before reporting them. Default is `true`. Set it to `false` for faster checks when you have many broken links. |

To use a secret in `httpHeaders`, write it as `${AUTH_TOKEN}` in the configuration file and set the `AUTH_TOKEN` environment variable on the step:

```yaml
- name: Run linkspector
  uses: umbrelladocs/action-linkspector@v1
  env:
    AUTH_TOKEN: ${{ secrets.AUTH_TOKEN }}
```

To skip individual links, use [ignore comments](https://github.com/UmbrellaDocs/linkspector#inline-ignore-comments) such as `<!-- linkspector-disable-next-line -->` in your Markdown files.

## Self-hosted and `arm64` runners

This action automatically detects `arm64` runners and self-hosted runners where Puppeteer's bundled Chromium may not work. In these cases, it installs system Chromium using the appropriate package manager (`apt`, `dnf`, `yum`, `apk`, `zypper`, or `pacman`).

If your runner already has Chrome or Chromium installed, the action detects it and skips installation.

If you need to point to a specific Chromium/Chrome binary, set the `PUPPETEER_EXECUTABLE_PATH` environment variable in your workflow to skip all automatic Chromium setup:

```yaml
- name: Run linkspector
  uses: umbrelladocs/action-linkspector@v1
  env:
    PUPPETEER_EXECUTABLE_PATH: /usr/bin/chromium
  with:
    github_token: ${{ secrets.github_token }}
    reporter: github-pr-review
```
