# Interpreter API

## Class

- `OpenDOCInterpreter`

## Main Methods

1. `new_document(...) -> OpenDOCDocument`
2. `add_asset(document, source_path, bucket="images", target_name=None) -> str`
3. `save(path, document) -> str`
4. `load(path) -> OpenDOCDocument`
5. `render_html(document, embed_assets=False) -> str`
6. `snapshot(document) -> dict`

## Integration Pattern

Create document -> add assets -> save `.sodf` -> reload -> render/export.

## Minimal Example

```python
from interpreter import OpenDOCInterpreter

api = OpenDOCInterpreter()
doc = api.new_document(title="Hello", html="<h1>Hello OpenDOC</h1>")
api.save("hello.sodf", doc)
loaded = api.load("hello.sodf")
print(api.snapshot(loaded))
```

## Related Pages

- [Examples](Examples)
- [CLI Guide](CLI-Guide)
- [Home](Home)
