# Anotaciones y comentarios

## Anotaciones

Las anotaciones siguen el estándar de la W3C y pueden marcarse sobre un plano.

```bash
infobim annotate --list
infobim annotate --list --type <type> --open
infobim annotate --export excel --type <type>
```

## Comentarios

Cualquier entidad del proyecto, incluido un elemento IFC, puede tener una conversación.

```bash
infobim comment --guid <GlobalId> --create "<text>" --author "<name>"
infobim comment --guid <GlobalId> --list
```
