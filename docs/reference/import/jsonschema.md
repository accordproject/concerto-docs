---
id: infer-jsonschema
title: JSON Schema
---

```base
concerto infer --namespace com.example@1.0.0 --input test.json --format jsonSchema
```

## Options

- `--namespace` (required): the namespace for the output model. Include a version, such as `com.example@1.0.0`, because Concerto rejects models without one.
- `--typeName`: the name of the root type. The default is `Root`.
- `--output`: the path to the output file. Without it, the model is written to the console.

## Limitations

None.