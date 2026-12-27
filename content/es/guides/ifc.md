# Modelos IFC

Copie el modelo a la carpeta del proyecto y ejecute `infobim project --refresh`.

## Verificar un modelo

```bash
infobim ifc --health
infobim ifc --health --ifc-model-path estrutura.ifc
```

La verificación revisa el proyecto, las unidades, el contexto geométrico, la estructura espacial, los posicionamientos y las reglas del schema. No corrige el modelo: escribe un informe en `.__report__/payload/document/`.

## Leer y editar elementos

| Comando | Qué hace |
| --- | --- |
| `infobim ifc --guid <GlobalId> --inspect` | Clase, atributos y campos del elemento |
| `infobim ifc --guid <GlobalId> --update name=…` | Cambia nombre, descripción o tag |
| `infobim ifc --guid <GlobalId> --pset` | Lista los conjuntos de propiedades y cantidades |
| `infobim ifc --guid <GlobalId> --pset <set> --update <json>` | Cambia un conjunto de propiedades |
| `infobim ifc --ifc-class <class> --describe` | Atributos y conjuntos de una clase IFC, sin necesidad de proyecto |
