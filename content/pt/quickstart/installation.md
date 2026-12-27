# Instalação

É preciso **Python 3.11 ou superior**.

```bash
pip install infobim
```

```bash
infobim --version
```

## Visualizadores opcionais

`infobim[2d]` traz o visualizador de DXF, `infobim[3d]` o de IFC, e `infobim[all]` os dois.

```bash
pip install 'infobim[2d]'
pip install 'infobim[3d]'
pip install 'infobim[all]'
```

## DWG

Para ler DWG são necessários o Node.js e o npm. O `infobim init` instala os pacotes que convertem DWG em DXF.

Próximo passo: [Primeiro projeto](first-project.md).
