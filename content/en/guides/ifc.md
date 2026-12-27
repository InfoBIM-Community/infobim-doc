# IFC models

Copy the model into the project folder and run `infobim project --refresh`.

## Check a model

```bash
infobim ifc --health
infobim ifc --health --ifc-model-path estrutura.ifc
```

The check covers the project, units, geometric context, spatial structure, placements and schema rules. It does not repair the model: it writes a report in `.__report__/payload/document/`.

## Read and edit elements

| Command | What it does |
| --- | --- |
| `infobim ifc --guid <GlobalId> --inspect` | Class, attributes and fields of the element |
| `infobim ifc --guid <GlobalId> --update name=…` | Changes name, description or tag |
| `infobim ifc --guid <GlobalId> --pset` | Lists property sets and quantity sets |
| `infobim ifc --guid <GlobalId> --pset <set> --update <json>` | Changes one property set |
| `infobim ifc --ifc-class <class> --describe` | Attributes and sets of an IFC class, with no project needed |
