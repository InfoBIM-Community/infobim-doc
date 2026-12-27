# Anotações e comentários

## Anotações

Anotações seguem o padrão da W3C e podem ser marcadas sobre um desenho.

```bash
infobim annotate --list
infobim annotate --list --type <type> --open
infobim annotate --export excel --type <type>
```

## Comentários

Qualquer entidade do projeto, inclusive um elemento IFC, pode ter uma conversa.

```bash
infobim comment --guid <GlobalId> --create "<text>" --author "<name>"
infobim comment --guid <GlobalId> --list
```
