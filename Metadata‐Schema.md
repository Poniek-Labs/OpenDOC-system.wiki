# Metadata Schema

## Required Fields

```json
{
  "format": "sodf",
  "version": 1,
  "app": "OpenDOC",
  "title": "",
  "created": "",
  "modified": ""
}
```

## Extended Fields

- `author` (string)
- `description` (string)
- `tags` (array of strings)

## Notes

- `created` and `modified` should be ISO 8601 timestamps in UTC
- `format` must be exactly `sodf`

## Example

```json
{
  "format": "sodf",
  "version": 1,
  "app": "OpenDOC",
  "title": "Design Notes",
  "created": "2026-01-01T12:00:00+00:00",
  "modified": "2026-01-01T12:05:00+00:00",
  "author": "Poniek Labs",
  "description": "Planning draft",
  "tags": ["planning", "v1"]
}
```

## Related Pages

- [SODF Specification](SODF-Specification)
- [Manifest and Assets](Manifest-and-Assets)
- [Home](Home)
