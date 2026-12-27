# Annotations and comments

## Annotations

Annotations follow the W3C standard and can be marked on a drawing.

```bash
infobim annotate --list
infobim annotate --list --type <type> --open
infobim annotate --export excel --type <type>
```

## Comments

Any entity of the project, including an IFC element, can have a thread.

```bash
infobim comment --guid <GlobalId> --create "<text>" --author "<name>"
infobim comment --guid <GlobalId> --list
```
