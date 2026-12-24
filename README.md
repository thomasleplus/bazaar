# bazaar

All sorts of Unix utilities.

## [randy](randy)

Generates random strings of desired length using a chosen alphabet.

> [!WARN]
> This script does not use a cryptography-grade pseudo random number
> generator. It is a convenient way to generate random strings for
> example if you need dummy data. But do NOT use it for anything
> that requires good entropy.

For example to generate a 20-character alphanumeric string:

```shell
randy -n 20 -r '[:alnum:]'
```

To generate a 16-character hexadecimal string with
uppercase letters:

```shell
randy -n 16 -r '0-9A-F'
```

To generate a UUID:

```shell
s="$(randy -n 32 -r '0-9a-f')"; printf "%s-%s-%s-%s-%s\n" "${s:0:8}" "${s:8:4}" "${s:12:4}" "${s:16:4}" "${s:20:12}"
```

To generate a fake email address:

```shell
s="$(randy -n 24 -r 'a-z')"; printf "%s.%s@%s.com\n" "${s:0:8}" "${s:8:8}" "${s:16:8}"
```

To generate a fake US phone number:

```shell
s="$(randy -n 10 -r '0-9')"; printf "(%s) %s-%s\n" "${s:0:3}" "${s:3:3}" "${s:6:4}"
```

See `randy -h` for details.

## [derdp](derdp) and [rerdp](rerdp)

Microsoft Remote Desktop Protocol files (`.rdp`) are encoded in
`UTF-16 LE` with a byte order mark (`BOM`). It makes it difficult to
edit these files with many text editors or with the usual command line
utilities. The scripts `derdp` and `rerdp` convert back and forth
between `UTF-16 LE BOM` and the more traditional `UTF-8` encoding to
make things easier. Every character is preserved, and invalid input is
reported as an error (except on Alpine Linux, where musl's `iconv`
silently drops it). Both scripts require `iconv`, which is available
by default on macOS and Linux.

For example if you want to use `sed` to modify the content of a `.rdp`
file, you could do something like:

```shell
cat old.rdp | derdp | sed -e 's/foo/bar/g' | rerdp > new.rdp
```

## [connectivity-check](connectivity-check)

### Overview

This script mimics the internet connectivity checks of various operating systems (iOS, Android, macOS, Windows, Linux...). Just run the script and it will start fetching various test pages.

If your network access is not working (Wi-Fi disconnected, problem with the Ethernet cable or modem router), you will see error messages like `curl: (7) Couldn't connect to server`.

If you have internet access, the HTTP status codes of the responses will be from the 2XX Success class (e.g. 200 OK or 204 No Content).

> Note that if the URLs ending in `generate_204` do not return a 204 HTTP status code, or if you see error messages like `curl: (6) Could not resolve host`, your connection might be blocked by a captive portal using [DNS Redirection](https://en.wikipedia.org/wiki/Captive_portal#Redirect_by_DNS) instead of [HTTP redirection](https://en.wikipedia.org/wiki/Captive_portal#HTTP_redirect).

If you have network connectivity but you do not have internet access because, for example, you have not yet signed into some sort of captive portal, you will probably get some sort of 3XX Redirection HTTP status code (e.g. 307 Temporary Redirect or 302 Found) followed by the URL of the captive portal.

Finally if you get a 4XX or 5XX HTTP error status code, it probably means that the corresponding requested URL is not valid anymore (or maybe the service is having some temporary issues).

### Samples

This is the program's output when internet is accessible:

```shell
$ connectivity-check
GET http://connectivity-check.ubuntu.com
HTTP/1.1 204 No Content

GET http://www.neverssl.com
HTTP/1.1 200 OK

GET http://www.msftconnecttest.com/connecttest.txt
HTTP/1.1 200 OK

GET http://www.msftncsi.com/ncsi.txt
HTTP/1.1 200 OK

GET http://clients3.google.com/generate_204
HTTP/1.1 204 No Content

GET http://connectivitycheck.android.com/generate_204
HTTP/1.1 204 No Content

GET http://connectivitycheck.gstatic.com/generate_204
HTTP/1.1 204 No Content

GET http://captive.apple.com/hotspot-detect.html
HTTP/1.1 200 OK

GET http://www.apple.com/library/test/success.html
HTTP/1.1 200 OK

GET https://www.google.com
HTTP/1.1 200 OK

GET https://www.apple.com
HTTP/1.1 200 OK
```

And this is what the output looks like when the internet access is being blocked by a captive portal doing DNS spoofing:

```shell
$ connectivity-check
GET http://connectivity-check.ubuntu.com
curl: (52) Empty reply from server

GET http://www.neverssl.com
curl: (52) Empty reply from server

GET http://www.msftconnecttest.com/connecttest.txt
curl: (52) Empty reply from server

GET http://www.msftncsi.com/ncsi.txt
curl: (52) Empty reply from server

GET http://clients3.google.com/generate_204
curl: (52) Empty reply from server

GET http://connectivitycheck.android.com/generate_204
curl: (52) Empty reply from server

GET http://connectivitycheck.gstatic.com/generate_204
curl: (52) Empty reply from server

GET http://captive.apple.com/hotspot-detect.html
curl: (52) Empty reply from server

GET http://www.apple.com/library/test/success.html
curl: (52) Empty reply from server

GET https://www.google.com
curl: (51) SSL: no alternative certificate subject name matches target host name 'www.google.com'

GET https://www.apple.com
curl: (51) SSL: no alternative certificate subject name matches target host name 'www.apple.com'
```

## [open-clipboard](open-clipboard)

Reads a file path or URL from the clipboard and opens it in the corresponding system default application. I have this command associated to a custom keyboard shortcut (Ctrl+B). This is particularly useful and easy to remember when you want to open a non-clickable URL: just select the URL text and do Ctrl+C then Ctrl+B to open in default browser.

## [pip-audit](pip-audit)

Lists all pip-installed packages along with their versions, last access times, and installation paths. This is useful for identifying unused Python packages that can be safely removed.

```shell
pip-audit
```

You can specify which Python interpreter to use:

```shell
PYTHON=python3.12 pip-audit
```

> [!NOTE]
> Access times may be inaccurate if your filesystem uses the `noatime` mount option.

## [pip-tree](pip-tree)

Displays the full dependency tree for the packages listed in a `requirements.txt` file. It creates a temporary virtual environment, installs the dependencies, runs [`pipdeptree`](https://github.com/tox-dev/pipdeptree), then tears down the environment — leaving nothing behind.

Run from the directory that contains your `requirements.txt`:

```shell
pip-tree
```

## [replace-literal](replace-literal)

Replaces literal string occurrences in files or stdin. Unlike `sed`, it treats the search string as plain text rather than a regular expression, so characters like `.`, `*`, `/`, and `[` need no escaping.

Replace a string in one or more files in-place:

```shell
replace-literal -f 'http://example.com' -t 'https://example.com' file.txt
replace-literal -f 'old_function_name' -t 'new_function_name' src/*.py
```

Or pipe from stdin:

```shell
cat file.txt | replace-literal -f 'foo' -t 'bar'
```

## [git-repeat-last-commit](git-repeat-last-commit)

Commits the staged changes with the exact details of the last commit on the current branch: the message is reused verbatim (subject, body and trailers), together with the original author and author date. Only the committer and the commit date are new, as they are for a cherry-pick or a rebase.
This is handy when the same change has to land a second time: a fix replayed by hand on another branch, a dependency bump repeated across sibling repositories, or a sweeping edit split into several commits that should all read the same.

```shell
git add -p
git-repeat-last-commit
```

Extra arguments go straight to `git commit`, so `--reset-author` (take over authorship and date), `--no-verify` or `-S` work as usual:

```shell
git-repeat-last-commit --reset-author
```

Nothing is ever staged for you: with an empty index the script stops instead of recording an empty twin of the last commit.

## [git-squash-unpushed-commits-with-oldest-message](git-squash-unpushed-commits-with-oldest-message)

Squashes all unpushed commits on the current branch into a single commit, keeping the message from the oldest commit. This is useful for cleaning up a feature branch before merging.

```shell
git-squash-unpushed-commits-with-oldest-message
```

The script automatically detects the upstream branch and only squashes commits that haven't been pushed yet.

## [git-squash-unpushed-commits-with-same-message](git-squash-unpushed-commits-with-same-message)

Squashes consecutive unpushed commits that have identical commit messages. This is useful when you've made multiple commits with the same message and want to combine them.

```shell
git-squash-unpushed-commits-with-same-message
```

## [github-create-labels](github-create-labels)

Creates a standardized set of Conventional Commits labels in GitHub repositories. This adds labels for `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `style`, `test`, and `no-release-notes`.

```shell
github-create-labels owner/repo1 owner/repo2
```

Pass `-h` or `--help` to print the full usage.

Requires the GitHub CLI (`gh`) to be installed and authenticated.

## [github-list-failing-workflows](github-list-failing-workflows)

Lists the currently failing workflows for each repository read from standard input. Repositories may be given as `owner/repo` or as clone URLs, so the output of `github-list-repos` pipes straight in.
For each active workflow, the most recent completed run (optionally restricted with `--branch`) is reported when it concluded in `failure`, `timed_out`, or `startup_failure`.
Cancelled and skipped runs are passed over, since they say nothing about whether the workflow works, and so are runs of pull requests from forks whose head branch merely shares the name.
Archived and disabled repositories are skipped. Output is one tab-separated line per failing workflow: `owner/repo`, branch, workflow name, conclusion, and run URL.

```shell
github-list-repos thomasleplus garcialeplus wotlocom | github-list-failing-workflows --branch main
```

A line may also be a branch URL such as `https://github.com/leplusorg/docker-latex/tree/alpine`, which restricts that repository to that branch (overriding `--branch`), so the output of `github-list-protected-branches` pipes straight in to check every protected branch:

```shell
github-list-repos thomasleplus garcialeplus wotlocom | github-list-protected-branches | github-list-failing-workflows
```

Use `--workflow` to report only selected workflows, matched by name, filename, or numeric ID; repeat the option to select more than one:

```shell
github-list-repos thomasleplus | github-list-failing-workflows --branch main --workflow "Lint Code Base" --workflow codeql-analysis.yml
```

Pass `-h` or `--help` to print the full usage.

Requires the GitHub CLI (`gh`) to be installed and authenticated.

## [github-list-protected-branches](github-list-protected-branches)

Lists the protected branches, whether protected by branch protection rules or by rulesets, of each repository read from standard input. Repositories may be given as `owner/repo` or as clone URLs, so the output of `github-list-repos` pipes straight in.

```shell
github-list-repos thomasleplus | github-list-protected-branches
```

Output is one branch URL per line, such as `https://github.com/leplusorg/docker-latex/tree/alpine`, with each `/`-separated segment of the branch name percent-encoded, ready to be piped into `github-list-failing-workflows`.

Pass `-h` or `--help` to print the full usage.

Requires the GitHub CLI (`gh`) to be installed and authenticated.

## [github-list-prs](github-list-prs)

Lists the URLs of the open pull requests authored by the given users, across every repository read from standard input. Repositories may be given as `owner/repo` or as clone URLs, so the output of `github-list-repos` pipes straight in. Authors are matched against the login GitHub recorded as opening the pull request, with bots written in their `name[bot]` form.

```shell
github-list-repos thomasleplus | github-list-prs thomasleplus 'dependabot[bot]'
```

Output is one URL per line, ready to be piped into `github-merge-prs`.

Pass `-h` or `--help` to print the full usage.

Requires the GitHub CLI (`gh`) to be installed and authenticated.

## [github-list-repos](github-list-repos)

Lists all Git clone URLs for repositories belonging to specified GitHub users. This includes both personal repositories and organization repositories the user belongs to.

```shell
github-list-repos username1 username2
```

Output can be piped to other commands for bulk operations:

```shell
github-list-repos myusername | xargs -n1 git clone
```

URLs are SSH clone URLs by default; use `--protocol https` to list HTTPS clone URLs instead:

```shell
github-list-repos --protocol https username1 username2
```

Pass `-h` or `--help` to print the full usage.

Requires the GitHub CLI (`gh`) to be installed and authenticated.

## [github-merge-prs](github-merge-prs)

Merges the pull requests read from standard input. Pull requests may be given as URLs or as `owner/repo#number`, so the output of `github-list-prs` pipes straight in.

```shell
github-list-repos thomasleplus | github-list-prs 'dependabot[bot]' | github-merge-prs
```

The aim is to get each pull request merged while forcing as little as possible, so every one is taken through the cheapest steps first and stops as soon as GitHub is willing to merge on its own:

1. Pull requests that are already merged or closed, have merge conflicts, or are drafts are reported and skipped, since none of these gets better by merging harder. A pull request that is already mergeable is merged straight away.
2. Auto-merge is enabled, so that whichever later step finally satisfies branch protection lets GitHub merge the pull request unattended.
3. The head branch is updated when it is behind the base, before the approval steps below, since the push supersedes in-flight check runs and may discard approvals if stale reviews are dismissed. Dependabot pull requests get an `@dependabot rebase` comment instead, so Dependabot keeps maintaining them, falling back to a direct update if Dependabot has not rebased within the idle timeout.
4. Actions runs held for manual approval are approved.
5. An approving review is added when one is required and missing.
6. The run waits for the checks to settle, bounded both by an overall budget and by a no-progress timeout, so workflows that were never triggered cannot stall the batch.
7. Only with `--force`, and only if all of the above fell short, the pull request is merged with administrator privileges.

Step 7 is off by default. Pass `--force` to allow it or `--no-force` to rule it out; whichever comes last wins, so `--no-force` can override a `--force` set in an alias. `--admin` is shorthand for `--force --no-wait`, forcing without waiting for the workflows to finish.

Waiting only helps when there is something left to escalate to, so step 6 is skipped unless `--force` is passed. Use `--wait` to wait anyway, or `--no-wait` never to; combined with `--force`, `--no-wait` skips straight from step 5 to step 7 without waiting for the workflows to finish. `--timeout=SECONDS` sets the overall budget per pull request (default 600), and `--idle-timeout=SECONDS` gives up once no check has changed state for that long and none is still running (default 120).

Any other option starting with `-` is forwarded to `gh pr merge`, so options such as `--delete-branch` work as usual. Pull requests are squashed by default, since that is the only merge method our repositories allow; pass `--merge` or `--rebase` to override it for a repository that allows them. Options that take a value must be written as `--flag=value`.

However the run ends, including a `Ctrl-C` part way through a long batch, it closes with a summary grouping every pull request by outcome: merged, forced, armed (left for auto-merge to finish), blocked, skipped, and failed.

> [!WARNING]
> `--force` bypasses branch protection and merges pull requests whose required checks have not passed. It is a last resort, reached only after every cheaper step has failed to unblock the pull request.

Approvals for protected deployment environments are deliberately left alone: approving a production deployment on your behalf is a bigger step than any merge, so those pull requests are reported as blocked instead.

Pass `-h` or `--help` to print the full usage.

Requires the GitHub CLI (`gh`) to be installed and authenticated.

## [hdd-smart-info](hdd-smart-info)

Securely wipes hard drives and runs comprehensive SMART diagnostics. This script performs a two-pass random data wipe, executes a long SMART self-test, and generates a detailed report file named after the drive's serial number.

> [!WARNING]
> This script will PERMANENTLY DESTROY ALL DATA on the specified drives. Use with extreme caution.

```shell
sudo hdd-smart-info /dev/sda /dev/sdb
```

The script generates a report file `<serial-number>.txt` containing the SMART test results and drive information.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
