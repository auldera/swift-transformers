# Export and run Mistral 7B Instruct v0.3

From this directory, run the [exporter](export.py) in a Python environment
with [the example dependencies](requirements.txt) installed. Export loads the
model weights and writes a Core ML package to the current directory.

```sh
python export.py
swift run --package-path ../transformers-cli transformers-cli \
  "Name one landmark in Paris." StatefulMistral7BInstructInt4.mlpackage --max-length 128
```

See [offline tokenizers](../../README.md#offline-coreml-tokenizers) to run
generation with local tokenizer files.
