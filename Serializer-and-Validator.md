# Serializer and Validator

## Serializer

`SODFSerializer` is responsible for:

- Building manifest checksums
- Writing required archive structure
- Reading and reconstructing `OpenDOCDocument`

## Validator

`SODFValidator` enforces:

- Required archive entries
- Metadata format and version
- Manifest integrity
- HTML asset references

## Failure Behavior

Validation failures raise `SODFValidationError`.

## Typical Flow

1. Build/update metadata.
2. Build manifest from assets.
3. Validate document.
4. Write archive.
5. Load and validate on read.

## Related Pages

- [SODF Specification](SODF-Specification)
- [Manifest and Assets](Manifest-and-Assets)
- [Home](Home)
