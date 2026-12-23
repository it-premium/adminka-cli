# Adminka CLI

Command-line client for IT-Premium service management. This public repository contains the CLI and packaging tools; the Rails application is maintained separately.

## Agent availability

Run `adminka agents` to see queue eligibility, activity, current availability and expected return time. The table preserves the server's language and timestamp offset. A dash means a value is missing or hidden. Bots and customers see dashes for both new columns. Use `adminka agents --json` for the original API response.

## macOS pilot

[Download the macOS prerelease](https://github.com/it-premium/adminka-cli/releases/tag/macos-pilot-2026.10.28.1). This small script package uses `/usr/bin/ruby` supplied by macOS; it does not bundle a runtime. Keep the extracted folder intact and run `./adminka --help` from it. No Python, Rails checkout, gems or administrator installation is needed to run it on the tested Mac.

Run the loopback-only test first:

```sh
/usr/bin/ruby --disable-gems -EUTF-8:UTF-8 ./smoke.rb
```

Then log in with `./adminka login --url https://app.it-premium.com.ua` and try `./adminka tickets --my`. See the release notes for the exact tested platform and limitations. This is an unsigned script archive, not a signed/notarized app. Claude/Gemini integration and real browser authorization remain unverified.

Build from a committed checkout with `python3 packaging/macos/build.py /absolute/output/directory`. The builder requires Python 3; users of the package do not.

## Experimental Windows x64 pilot

**Windows execution has not yet been verified.** This is a portable packaging experiment, not a production-ready Windows release.

Download the ZIP and checksum from [the experimental release](https://github.com/it-premium/adminka-cli/releases/tag/windows-pilot-2026.10.28.1). Extract the ZIP into your own user folder. Ruby is included; no Rails checkout or separate Ruby installation is intended.

Open PowerShell in the extracted folder containing `adminka.cmd` and run the offline test first:

```powershell
.\runtime\bin\ruby.exe -EUTF-8:UTF-8 .\smoke.rb
```

The test uses fake credentials in an isolated temporary directory, makes no API calls, and checks help, config persistence and relocation into a Unicode path containing spaces. Send the result and Windows version to your pilot coordinator. No successful Windows test is claimed yet.

After that passes, coordinate live login and read-only testing:

```powershell
.\adminka.cmd login --url https://app.it-premium.com.ua
.\adminka.cmd tickets --my
```

Open the URL printed during login and approve the matching code using your own account. Do not share tokens or configuration files. The pilot does not include ticket mutations. API permissions remain those of the authenticated account.

[Ukrainian pilot instructions in IT-Premium Writebook](https://writebook.it-expert.com.ua/4/adminka/94/adminka-cli-windows) (organizational access may be required).

## What is verified

The initial ZIP was built on macOS. Runtime archive SHA-256, ZIP CRC integrity, bundled CLI digest and smoke-test syntax passed. Native Windows execution, live HTTPS/browser login/API access, Windows credential-file ACLs, upgrade/rollback and Claude/Gemini integration remain unverified.

Deleting the extracted folder does not delete credentials stored separately under `~/.config/adminka` (or `XDG_CONFIG_HOME`) or revoke the token.

## Provenance

The current CLI is an exact copy from application revision `ffd7ab3a4232851f3ab29d76f831f7dfef21a534`. `manifest.json` records the CLI digest and RubyInstaller archive provenance. This repository has its own Git history; no Rails repository history is included.

Packaging code is in `packaging/windows/`. Build from a clean committed checkout with Python 3 and `bsdtar`:

```sh
python3 packaging/windows/build.py /absolute/output/directory
```

New builds record this distribution repository’s current commit as `source_revision`; the initial artifact records the application revision above. ZIP byte-for-byte reproducibility is not claimed.

## Licensing

See [NOTICES.md](NOTICES.md). Public availability is not an additional open-source license grant for the Adminka code.

## Next release: comment deletion

`adminka delete-comment ACTIVITY_ID [--json]` removes a non-automated comment
for authorized power-role users. Obtain its ID with `adminka ticket TICKET_ID --json`.
This requires the API from adminka-core PR #750 to be deployed on the target server.
The existing October download links above do not include this command.
Keep the next packages experimental; Windows execution remains unverified.
