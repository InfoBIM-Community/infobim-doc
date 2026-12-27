# Drawings

InfoBIM reads DXF and DWG drawings and recognises the views of a sheet.

## Discover the views

```bash
infobim drawing --view planta.dxf
infobim drawing --view planta.dwg
```

## Place a view in a storey

Places one layout of the drawing, with what it frames of the model, in a storey. Each view is classified as plan, section, elevation or detail; one that is not recognised stays unclassified.

```bash
infobim drawing --view planta.dxf --federate-view "<title>" --storey <GlobalId> --layout Model --regions '[{"minX":0,"minY":0,"maxX":100,"maxY":100}]'
```
