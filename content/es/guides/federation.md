# Federación

Federar es reunir en un índice elementos que vienen de varios modelos, o que se crean en el proyecto.

```bash
infobim project --federate --ifc-model-path estrutura.ifc --guid <GlobalId>
infobim project --federate-new --ifc-class IfcBeam
infobim project --federated
```

## Unir en un solo IFC

Genera un archivo IFC con una parte de la federación y lo valida contra el schema. Un archivo que no pasa se borra.

```bash
infobim project --merge-federated --guid <GlobalId>
infobim project --merge-federated --direct
infobim project --merge-federated --guid <GlobalId> --ifc-class IfcBeam
```

`--guid` toma todo lo que está bajo un lugar (terreno, edificio, nivel o espacio). `--direct` toma solo lo que está directamente en él; sin `--guid`, lo que no está en ningún lugar.
