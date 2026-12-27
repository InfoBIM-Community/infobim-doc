# Classificação

## Disciplinas

Os elementos são classificados em 11 disciplinas AECO: Arquitetura, Fachada, Estrutura, Instalações (MEP), Mecânica, Elétrica, Hidráulica, Iluminação, Segurança contra incêndio, Plano diretor e Civil.

## Tipos

Um tipo (*kind*) seleciona elementos IFC por um critério: tipo predefinido, material ou propriedade.

```bash
infobim context --kind --inspect
infobim project --kind <identifier> --list
```

Um tipo sem critério próprio não é adivinhado: o comando avisa quantos elementos da classe o modelo tem e não lista nenhum.
