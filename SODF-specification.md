# SODF Specification

## Container

`.sodf` is a ZIP archive.

## Required Entries

- `content/document.html`
- `meta/metadata.json`
- `meta/styles.json`
- `meta/manifest.json`

## Versioning

- `metadata.version` is protocol version
- Current reference implementation supports version `1`
- Loader must reject unknown higher versions unless explicitly supported

## Encoding

- JSON files: UTF-8
- HTML: UTF-8
- Asset paths: forward-slash normalized

## Conformance (Minimum)

A valid SODF file must:

1. Be a readable ZIP archive.
2. Include all required entries.
3. Contain `metadata.format = "sodf"`.
4. Use a supported `metadata.version`.

## Related Pages

- [Archive Layout](Archive-Layout)
- [Metadata Schema](Metadata-Schema)
- [Manifest and Assets](Manifest-and-Assets)
- [Home](Home)
