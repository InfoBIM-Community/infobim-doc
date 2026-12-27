# Primeiro projeto

## 1. Inicie a pasta das obras

```bash
mkdir obras
cd obras
infobim init
```

## 2. Crie o projeto

```bash
infobim project --create "Hospital Norte"
cd hospital-norte
```

A pasta `hospital-norte` é criada, registrada e já recebe um `IfcProject`.

## 3. Ponha os arquivos

Copie para a pasta os modelos IFC, desenhos, PDFs, fotos e planilhas e atualize:

```bash
infobim project --refresh
```

## 4. Confira

```bash
infobim project --inspect
infobim project --health
```

Para checar um modelo IFC, siga para o guia [Modelos IFC](../guides/ifc.md).
