# Run a scripted industrial lab

## Query a scripted metric

Run the [scripted industrial example](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/examples/industrial_scripted.rs) to query one metric. The Open Platform Communications Unified Architecture (OPC UA) endpoint on the binding is catalog data. Samples come from `ScriptedLive`.

`IndustrialLabBuilder` pairs `MemoryCatalog` with `ScriptedLive`. The query reads metric `temperature`.

1. Run the example:

```bash
mise exec -- cargo run --example industrial_scripted
```

The example stdout is:

```text
scripted temperature sample 21.5
```

## Related

- [A2A-LAB devkit overview](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Home)
- [Asset Administration Shell](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/AAS)
- [OPC UA](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/OPC-UA)
