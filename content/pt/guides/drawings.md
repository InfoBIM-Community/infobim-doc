# Desenhos

O InfoBIM lê desenhos DXF e DWG e reconhece as vistas de uma prancha.

## Descobrir as vistas

```bash
infobim drawing --view planta.dxf
infobim drawing --view planta.dwg
```

## Levar uma vista para um pavimento

Coloca um layout do desenho, com o que ele enquadra do modelo, num pavimento. Cada vista é classificada como planta, corte, elevação ou detalhe; a que não for reconhecida fica sem classificação.

```bash
infobim drawing --view planta.dxf --federate-view "<title>" --storey <GlobalId> --layout Model --regions '[{"minX":0,"minY":0,"maxX":100,"maxY":100}]'
```
