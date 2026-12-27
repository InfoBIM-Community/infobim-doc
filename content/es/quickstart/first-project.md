# Primer proyecto

## 1. Inicie la carpeta de las obras

```bash
mkdir obras
cd obras
infobim init
```

## 2. Cree el proyecto

```bash
infobim project --create "Hospital Norte"
cd hospital-norte
```

La carpeta `hospital-norte` se crea, se registra y recibe un `IfcProject`.

## 3. Agregue los archivos

Copie a la carpeta los modelos IFC, planos, PDFs, fotos y planillas y actualice:

```bash
infobim project --refresh
```

## 4. Verifique

```bash
infobim project --inspect
infobim project --health
```

Para revisar un modelo IFC, siga a la guía [Modelos IFC](../guides/ifc.md).
