# Federação

Federar é reunir num índice elementos vindos de vários modelos, ou criados no projeto.

```bash
infobim project --federate --ifc-model-path estrutura.ifc --guid <GlobalId>
infobim project --federate-new --ifc-class IfcBeam
infobim project --federated
```

## Juntar num só IFC

Gera um arquivo IFC com uma parte da federação e o valida contra o schema. Um arquivo que não passa é apagado.

```bash
infobim project --merge-federated --guid <GlobalId>
infobim project --merge-federated --direct
infobim project --merge-federated --guid <GlobalId> --ifc-class IfcBeam
```

`--guid` pega tudo o que está sob um local (terreno, edifício, pavimento ou espaço). `--direct` pega só o que está direto nele; sem `--guid`, o que não está em lugar nenhum.
