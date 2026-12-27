# First project

## 1. Initialise the folder of your works

```bash
mkdir obras
cd obras
infobim init
```

## 2. Create the project

```bash
infobim project --create "Hospital Norte"
cd hospital-norte
```

The folder `hospital-norte` is created, registered and given an `IfcProject`.

## 3. Add the files

Copy IFC models, drawings, PDFs, photos and spreadsheets into the folder, then refresh:

```bash
infobim project --refresh
```

## 4. Check

```bash
infobim project --inspect
infobim project --health
```

To check an IFC model, go to the [IFC models](../guides/ifc.md) guide.
