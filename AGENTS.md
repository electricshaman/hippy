# Hippy Repository Guide

Hippy is an IPP (Internet Printing Protocol) client library in Elixir for printing and managing print jobs over HTTP. It is a fork of `electricshaman/hippy`, maintained at `jackpocket/hippy`, and published to the private `draftkings` Hex organization. Its consumer is jackpocket-printserver (`packages/ex_printserver/apps/cups_state_manager`), which uses it to talk to CUPS. All testing so far has been against CUPS.

**Stack:** Elixir 1.17.3 / OTP 25.2.2 (pinned in `.tool-versions`) / Finch for HTTP
**App:** `:hippy` (OTP application, starts a Finch pool) | **Modules:** `Hippy.*`
**Default branch:** `master`

## Project Layout

```
lib/hippy.ex                 Public API: Hippy.send_operation/1,2 (delegates to Hippy.Server)
lib/server.ex                URI validation, ipp -> http rewrite, Finch POST
lib/hippy/application.ex     Starts the Hippy.Finch pool
lib/operation.ex             Hippy.Operation protocol (build_request/1)
lib/operation/               One struct + protocol impl per IPP operation
lib/request.ex, response.ex  Request and response structs
lib/encoder.ex, decoder.ex   Binary IPP wire format encode/decode
lib/attribute_transform.ex   Post-decode value conversion
lib/attribute_group.ex       to_map helpers for attribute groups
lib/protocol/                IPP enums (operations, status codes, job/printer state, tags)
test/                        ExUnit tests
test/captures/               Recorded IPP request/response binaries
.github/workflows/release.yml  Tag-triggered test + Hex publish + GitHub release
```

## Setup, Build, Test, Lint

Hippy's own dependencies (`finch`, `ex_doc`) are public, so `mix deps.get` does not need `draftkings` Hex org access. Publishing does.

```bash
mix deps.get
mix test                                  # full suite
mix test test/hippy_server_test.exs       # single file
mix test test/hippy_server_test.exs:6     # single test by line
mix format                                # formatter config in .formatter.exs
```

- There is no Credo, Dialyzer, or coverage tooling, and no CI on pull requests. CI runs only when a release tag is pushed.
- `mix format --check-formatted` currently fails on `master` because `test/attribute_group_test.exs` uses `'...'` charlists, which the current formatter rewrites to `~c"..."`. Running `mix format` fixes it. Keep that change in its own PR, separate from unrelated work.
- `.iex.exs` sets `inspect: [limit: :infinity]` so full responses print in `iex -S mix`.

## Releasing and Bumping in PrintServer

Releases are tag-driven through `.github/workflows/release.yml`.

1. Bump `version` in `mix.exs` (semver; currently `0.4.1`) and merge to `master`.
2. Tag the merged commit to match the version and push the tag:
   ```bash
   VERSION="$(mix run --no-compile -e 'IO.puts(Application.spec(:hippy, :vsn))' | tail -n 1)"
   git tag -a "v${VERSION}" -m "Release v${VERSION}"
   git push origin "v${VERSION}"
   ```
3. The workflow runs `mix deps.get --check-locked` and `mix test`, fails if the tag does not match the app version, publishes with `mix hex.publish --organization draftkings` (using the `HEX_API_KEY` org secret), and creates a GitHub release with generated notes.
4. In jackpocket-printserver, from `packages/ex_printserver`, run `mix deps.update hippy` (requires `mix hex.organization auth draftkings`) and commit the updated `mix.lock`. The requirement in `apps/cups_state_manager/mix.exs` is `~> 0.4.0-dev`, which accepts any `0.4.x`. A `0.5.0` or later release also needs that requirement changed.

Published versions cannot be overwritten. A bad release needs a new patch version.

## Architecture

Request path: `Hippy.send_operation/1` -> `Hippy.Server` -> `Hippy.Operation.build_request/1` -> `Hippy.Encoder.encode/1` -> Finch POST -> `Hippy.Decoder.decode/1` -> `{:ok, %Hippy.Response{}}`.

- **Operations:** each file in `lib/operation/` defines a struct with `@enforce_keys`, a `new/2` constructor taking an opts keyword list (defaults in module attributes), and a `defimpl Hippy.Operation` in the same file. `build_request/1` returns a `%Hippy.Request{}` whose attribute lists hold `{value_tag, name, value}` tuples. Multi-valued attributes use `{{:set1, tag}, name, list}`. Operations rewrite `http(s)` to `ipp` in the `printer-uri` attribute, and `request_id` comes from `System.unique_integer([:positive, :monotonic])`. To add an operation, add the struct and impl, and use or add the opcode in `Hippy.Protocol.Operation`.
- **Server:** accepts `ipp`, `http`, and `https` URIs, rewrites `ipp://` to `http://` for the HTTP request, and POSTs `application/ipp` through `Hippy.Finch` with a 30s receive timeout. `send_operation/2` takes an explicit endpoint that differs from the printer URI.
- **Encoder:** writes the header, then operation, subscription, job, and printer attribute groups (each delimiter only when the group is non-empty), then the end tag and `data` (the document bytes).
- **Decoder:** walks delimiter tags (0x01 operation, 0x02 job, 0x03 end, 0x04 printer, 0x05 unsupported, 0x06 subscription). Job attributes come back as a list of lists, one per job. Printer attributes come back as a list of groups. An attribute with an empty name (an additional value in a set) takes the name of the previous named attribute.
- **AttributeTransform:** converts decoded values: enums to atoms, booleans, datetimes, resolutions to `Hippy.PrintResolution`, ranges to `Range`, URIs to `%URI{}`, and known `time-*` / `*-up-time` integers to `DateTime`.
- **Protocol enums:** `use Hippy.Protocol.Enum, %{atom => integer}` generates `encode/1`, `decode/1`, bang variants, `map/0`, and one zero-arity function per key.
- **AttributeGroup:** `to_map/1` flattens the head group to a map. For multi-job responses use `to_map(group, index)`.

### Gotchas

- An `:enum` attribute is decoded only if its name is registered in `get_enum_module/1` in `lib/protocol/enum.ex`. An unregistered enum attribute raises `Hippy.EnumError` and the whole response fails to decode. When a printer or CUPS version returns a new enum attribute, register it there.
- A non-200 HTTP response is not turned into an error. `Server.send_request/2` falls through its `with` and returns `{:ok, %{body: ..., status_code: ...}}`, not `{:error, _}`. A TODO notes that error handling is broken. Transport failures return `{:error, %Hippy.Error{reason: reason}}`. Changing either shape changes behavior for printserver.
- `collapse_sets/2` for `:printer_attributes` in the decoder is unreachable because `:printer_attributes` is commented out of the `finish_groups` list. Printer attribute sets are not collapsed into value lists.
- The Finch pool uses `verify: :verify_none`, so TLS certificates are not verified.
- Many modules still contain `TODO` comments from upstream. They are known gaps, not new work.

## Feature Flags

Hippy has no feature flag system. Adoption of a behavior change is controlled by the version printserver pins, and any runtime gating belongs in printserver's `FeatureFlags` app (flags named `lotc-1234-description`, registered in its `launch_darkly_local_config.json`). Changes that alter behavior visible to the consumer (response shape, error tuples, defaults in `new/2`) need a version bump that matches the impact: patch for fixes, minor for additions or behavior changes while on `0.x`.

When printserver gates a hippy change, the flagged code there follows the usual rules: dispatch to `_old`/`_new` functions, keep `_old` verbatim, no shared mutation outside the flag check, and test both states with `test_with_flag`.

## Testing

- Tests use plain `use ExUnit.Case`. There is no `test/support/`, no mocking library, and no flag test helpers.
- `test/attribute_group_test.exs` builds `%Hippy.Response{}` structs inline and checks `AttributeGroup.to_map`. `test/hippy_server_test.exs` covers URI validation errors. Neither makes network calls.
- `test/captures/*.bin` contain recorded Get-Jobs and Get-Printer-Attributes requests and responses. No test uses them yet. Use them as fixtures for encoder/decoder tests (`File.read!/1` then `Hippy.Decoder.decode/1`) instead of hitting a live CUPS server.
- Tests that need a real IPP server should not run in the default suite. Use a tag and exclude it in `test/test_helper.exs`.

## Code Conventions

- One operation per file under `lib/operation/`, with struct and protocol impl together.
- Implementation comments explaining "why" go inside the function body, not above it. `@doc` and `@moduledoc` stay in standard placement above the function or module.
- Attribute tuples use the value tag atoms that `Hippy.Encoder` and `Hippy.Protocol.ValueTag` understand. Check the encoder clauses before introducing a new tag.
- Keep the public API in `Hippy` and the operation structs stable. printserver calls `Hippy.send_operation/1` and pattern matches on `%Hippy.Response{}` fields.

## Code Review

Only raise comments in these categories:

- **Functionality:** wrong IPP encoding/decoding, wrong tags or opcodes, missing edge cases, broken response shape
- **Compatibility:** changes to public structs, return tuples, or defaults that break printserver without a matching version bump
- **Test coverage:** new operations, enum registrations, or decoder changes without tests (capture fixtures are preferred)
- **Design:** logic in the wrong layer (operation structs vs encoder vs server)
- **Naming:** misleading or inconsistent identifiers
- **Security:** data exposure or unsafe input handling

Do not raise comments outside these categories.

### Style Rules (Do Not Flag)

- Formatting is whatever `mix format` produces.
- Existing upstream `TODO` comments.

### Intentional Patterns (Do Not Suggest Changes)

- Each operation duplicates the charset/language/printer-uri boilerplate. This keeps each operation self-contained.
- `Hippy.Server.send_request/2` error handling is a known gap. Fix it only in a dedicated, versioned change, not alongside unrelated work.
