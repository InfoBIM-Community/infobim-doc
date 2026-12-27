# Federation

Federating gathers in one index elements that come from several models, or are created in the project.

```bash
infobim project --federate --ifc-model-path estrutura.ifc --guid <GlobalId>
infobim project --federate-new --ifc-class IfcBeam
infobim project --federated
```

## Merge into one IFC

Writes an IFC file with a part of the federation and validates it against the schema. A file that fails is deleted.

```bash
infobim project --merge-federated --guid <GlobalId>
infobim project --merge-federated --direct
infobim project --merge-federated --guid <GlobalId> --ifc-class IfcBeam
```

`--guid` takes everything under a place (site, building, storey or space). `--direct` takes only what is directly in it; without `--guid`, what is in no place.
