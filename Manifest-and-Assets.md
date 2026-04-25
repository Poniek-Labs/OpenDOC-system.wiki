# Manifest and Assets

## Manifest Purpose

`meta/manifest.json` tracks asset integrity and traceability.

## Entry Structure

```json
{
  "path": "assets/images/photo.png",
  "size": 12345,
  "sha256": "..."
}
```

## Asset Buckets

- `assets/images/`: image resources used in document HTML
- `assets/attachments/`: optional non-rendered attached files

## Validation Contract

- Every manifest entry path must exist in archive
- Every HTML `src="assets/..."` reference must exist in archive

## Recommended Practice

- Keep manifest entries stable and deterministic (sorted by path).
- Use SHA-256 for integrity checks.
- Do not reference external HTTP image URLs in persisted SODF content.

## Related Pages

- [Archive Layout](Archive-Layout)
- [Serializer and Validator](Serializer-and-Validator)
- [Home](Home)
