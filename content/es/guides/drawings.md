# Planos

InfoBIM lee planos DXF y DWG y reconoce las vistas de una lámina.

## Descubrir las vistas

```bash
infobim drawing --view planta.dxf
infobim drawing --view planta.dwg
```

## Llevar una vista a un nivel

Coloca un layout del plano, con lo que encuadra del modelo, en un nivel. Cada vista se clasifica como planta, corte, elevación o detalle; la que no se reconoce queda sin clasificar.

```bash
infobim drawing --view planta.dxf --federate-view "<title>" --storey <GlobalId> --layout Model --regions '[{"minX":0,"minY":0,"maxX":100,"maxY":100}]'
```
