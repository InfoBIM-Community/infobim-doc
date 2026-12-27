# Qué es InfoBIM

InfoBIM convierte la carpeta de una obra en un **proyecto**: reconoce qué es cada archivo, mantiene todo en una vista organizada y muestra modelos y planos juntos. Los archivos quedan donde están y en su formato original.

## Conceptos

| Concepto | Qué es |
| --- | --- |
| Raíz de almacenamiento | Carpeta iniciada con `infobim init`; guarda el índice de los proyectos. |
| Proyecto | Una carpeta registrada, con los datos de InfoBIM en `.__infobim__/` y una declaración `IfcProject`. |
| Identidad | El GlobalId del `IfcProject` identifica el proyecto. |
| Actualización | `project --refresh` pone el proyecto al día con los archivos de la carpeta. |

## Por dentro

El motor es [OntoBDC](https://docs.ontobdc.org/), que se ocupa de contenedores, datasets y verificaciones. InfoBIM agrega las reglas de IFC y buildingSMART.

Siguiente paso: [Instalación](installation.md).
