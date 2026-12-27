# O que é o InfoBIM

O InfoBIM transforma a pasta de uma obra num **projeto**: ele reconhece o que cada arquivo é, mantém tudo numa visão organizada e mostra modelos e desenhos juntos. Os arquivos continuam onde estão e no formato original.

## Conceitos

| Conceito | O que é |
| --- | --- |
| Raiz de armazenamento | Pasta iniciada com `infobim init`; guarda o índice dos projetos. |
| Projeto | Uma pasta registrada, com os dados do InfoBIM em `.__infobim__/` e uma declaração `IfcProject`. |
| Identidade | O GlobalId do `IfcProject` identifica o projeto. |
| Atualização | `project --refresh` põe o projeto em dia com os arquivos da pasta. |

## Por baixo

O motor é o [OntoBDC](https://docs.ontobdc.org/), que cuida de contêineres, datasets e verificações. O InfoBIM acrescenta as regras de IFC e da buildingSMART.

Próximo passo: [Instalação](installation.md).
