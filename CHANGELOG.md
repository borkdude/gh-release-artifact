# Changelog

[gh-release-artifact](https://github.com/borkdude/gh-release-artifact): Upload artifacts to Github releases idempotently

## Unreleased

- Use the release another process created when Github answers `already_exists`
  to creating it, instead of failing. Parallel jobs that upload to the same
  tag raced on this.
- Throw when Github does not accept an upload, instead of printing the status
  and returning. A failed upload no longer leaves a green build.
- Upload the new bytes before touching the existing asset when replacing one,
  and put the existing asset back when a later step fails. A failed upload
  used to leave the release without the asset, because the old one was
  deleted first.
- Retry a server error and a rate limit, three attempts by default, honouring
  `Retry-After` up to a minute. `:retries` and `:retry-pause-ms` set this. An
  attempt that Github answered with an error can still have created the
  asset, so the next attempt clears it first, and so does giving up.
- Keep the asset of a concurrent writer that takes the name during a
  replacement, instead of failing.
- Write the `.sha256` file from the checksum Github computed for the asset on
  the release, and write it again until the two match.

## v0.2.1

- Fix binary file uploads by upgrading http-client

## v0.2.0

- Replace `babashka.curl` with `babashka.http-client`
- Bump `babashka.fs`

## v0.1.0

Initial release
