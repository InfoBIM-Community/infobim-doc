# Modelos IFC

Copie o modelo para a pasta do projeto e rode `infobim project --refresh`.

## Verificar um modelo

```bash
infobim ifc --health
infobim ifc --health --ifc-model-path estrutura.ifc
```

A verificação confere o projeto, as unidades, o contexto geométrico, a estrutura espacial, os posicionamentos e as regras do schema. Ela não corrige o modelo: grava um relatório em `.__report__/payload/document/`.

## Ler e editar elementos

| Comando | O que faz |
| --- | --- |
| `infobim ifc --guid <GlobalId> --inspect` | Classe, atributos e campos do elemento |
| `infobim ifc --guid <GlobalId> --update name=…` | Altera nome, descrição ou tag |
| `infobim ifc --guid <GlobalId> --pset` | Lista os conjuntos de propriedades e quantidades |
| `infobim ifc --guid <GlobalId> --pset <set> --update <json>` | Altera um conjunto de propriedades |
| `infobim ifc --ifc-class <class> --describe` | Atributos e conjuntos de uma classe IFC, sem precisar de projeto |
