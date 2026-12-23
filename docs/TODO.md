# ✅ TODOs - `pertry`

## ➕ Additions

- [ ] `sicht serve`: a local web interface over `internal/sicht/core` with a dashboard (counts per facet value and
      stage status, stages run with live progress over SSE), a lazy-loaded gallery filterable by facet, value,
      confidence and source, a keyboard-driven review queue, taxonomy curation that writes `taxonomies` back to
      `sicht.yaml`, batch preview with execute and undo, and the `doctor` checks rendered. Server-rendered with
      templ and htmx 4, assets vendored and embedded, no JavaScript framework. It binds to loopback only (a
      non-loopback address only behind an explicit override, with a warning), accepts only `127.0.0.1:<port>` and
      `localhost:<port>` as `Host`, wraps every state-changing handler in `http.CrossOriginProtection`, sends a
      Content Security Policy allowing only self-hosted scripts and styles, and serves images by hash only. Each of
      those controls is covered by a test. No session token.
- [ ] Thumbnails: 384 px on the long edge, JPEG quality 80, cached by hash under `.sicht/thumbs/`, generated on first
      request or by `scan --thumbs`, with a placeholder for HEIC.
- [ ] `sicht`'s `content` stage, with the `platform` facet passed as context, a `category` taxonomy and an `action`
      decision (`check_out`, `remember`, `discard`).
- [ ] Near-duplicate grouping from the stored perceptual hashes, shown in the gallery.
- [ ] Opt-in hosted inference for `sicht`, for archives that hold nothing confidential: a `model.provider` key
      defaulting to `ollama`; no use of a non-local backend unless named explicitly, and no fallback to one when
      Ollama is unreachable; a startup warning naming what leaves the machine; `doctor` reporting the provider and
      its locality; and an estimate of cost before a run. The backends already exist in `pkg/infer`, and a
      `Decider` would replace logprob-derived confidence for closed facets. Only after the local path has been used
      on a full archive.

## ✏️ Planned Changes

- [ ] Run the `platform` stage open → `taxonomy` → closed on a real screenshot set, with confidence and prompt
      staleness checked end to end. This is the outstanding part of validating the model stages.
- [ ] Re-measure the `kind` stage on a year of the archive its prompt was not tuned on, with fresh blind labels. The
      published 92% is in-sample.
- [ ] Measure screenshot and `scan_document` accuracy; the existing ground truth holds one screenshot and no
      documents.
- [ ] Compare `tall_strategy` `tile` and `scale` against `crop` on an archive that contains scrolling captures.
- [ ] Measure `bookscape`'s model pass against a local non-thinking Ollama model.
- [ ] Verify whether Linkwarden's interface sorts or displays links by `createdAt`, which both importers set to the
      import time, against the target instance.
- [ ] Report Linkwarden's HTML importer upstream: it reads a description from a `<DD>` position no real bookmark
      file uses.
- [ ] Run `sicht` natively on Windows, including `apply` and `undo` across volumes.
- [ ] Performance: scan 10 000 files in well under ten minutes on an RTX 4080 class machine, excluding exiftool's
      first start.
- [ ] Verify the first signed release end to end on GitHub: `@semantic-release/github` attaches the checksum
      bundle, the provenance job's `cosign verify-blob` accepts the release job's identity, and
      `gh attestation verify` finds the tarballs' attestations. None of it can run outside a GitHub Actions job with
      `id-token: write`.
- [ ] Renovate does not yet read the `# renovate:` annotations on `LIBSH_VERSION` and `COSIGN_VERSION` in the
      Release workflow: they need the `customManagers:githubActionsVersions` preset, which `config:recommended`
      does not include.
- [ ] Remove the Release workflow's `bootstrap` input once `v0.1.0` exists, and narrow the Checkov `CKV_GHA_7`
      suppression in `.github/linters/.checkov.yaml` to the remaining `sha` input.

## 💡 Ideas

- [ ] `formr`: a temporary schema-only root for modules whose providers must be passed in through
      `configuration_aliases`, and remote child modules resolved from initialised module metadata. No current module
      needs either.
- [ ] `formr` exception annotations and a stricter policy that requires a mapping or a recorded exception for every
      configurable field, if omissions start needing a machine-checked justification. Drift already fails `check`
      whenever a mapping changes.

- [ ] HEIC preview through an optional external decoder, reported by `doctor` like exiftool, since cgo libheif is
      ruled out.
- [ ] Index video with frame extraction, if a cgo-free decoder becomes available.
- [ ] Detect the operating system and architecture in the README's one-line install instead of naming
      `linux_amd64`.

## 🔗 Links

- [Linkwarden backup importer (v2.16.3)](https://github.com/linkwarden/linkwarden/blob/v2.16.3/apps/web/lib/api/controllers/migration/importFromLinkwarden.ts)
- [Linkwarden HTML importer (v2.16.3)](https://github.com/linkwarden/linkwarden/blob/v2.16.3/apps/web/lib/api/controllers/migration/importFromHTMLFile.ts)
- [Ollama API reference](https://github.com/ollama/ollama/blob/main/docs/api.md)
