---
id: infer-openapi
title: Open API
---

```base
concerto infer --namespace com.example@1.0.0 --input test.json --format openapi
```

## Options

- `--namespace` (required): the namespace for the output model. Include a version, such as `com.example@1.0.0`, because Concerto rejects models without one.
- `--output`: the path to the output file. Without it, the model is written to the console.

## Limitations

None.