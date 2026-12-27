# Instalación

Se necesita **Python 3.11 o superior**.

```bash
pip install infobim
```

```bash
infobim --version
```

## Visores opcionales

`infobim[2d]` trae el visor de DXF, `infobim[3d]` el de IFC, y `infobim[all]` ambos.

```bash
pip install 'infobim[2d]'
pip install 'infobim[3d]'
pip install 'infobim[all]'
```

## DWG

Para leer DWG se necesitan Node.js y npm. `infobim init` instala los paquetes que convierten DWG en DXF.

Siguiente paso: [Primer proyecto](first-project.md).
