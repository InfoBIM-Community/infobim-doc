# Referencia CLI

Consulte la línea de comandos de `infobim` por componente. Cada comando presenta su sintaxis y los argumentos aceptados.

<div class="cli-reference-summary" markdown="1">

**87 comandos** · **10 componentes**

```text
infobim <command> [flags/parameters]
```

</div>

## Índice de comandos

<div class="cli-reference-index" markdown="1">

| Componente | Descripción | Comandos |
| --- | --- | ---: |
| [`2d`](#component-2d) | Abre el visor 2D opcional (PySide6) para dibujos DXF/DWG y permite seleccionar puntos para anotaciones y elementos IFC. | 2 |
| [`annotate`](#component-annotate) | Crea, actualiza, lista, exporta y elimina anotaciones de estilo W3C de un proyecto InfoBIM, incluso a partir de puntos seleccionados en un dibujo DXF. | 13 |
| [`cli`](#component-cli) | Puntos de entrada principales del ejecutable InfoBIM: inicializa un workspace, ejecuta el servidor local e informa la versión instalada. | 4 |
| [`comment`](#component-comment) | Crea, lista, cambia y elimina los comentarios de un hilo de una entidad de un proyecto InfoBIM, ya la guarde un dataset o un modelo IFC. | 4 |
| [`context`](#component-context) | Inspecciona valores almacenados en el diccionario de contexto de ejecución. | 3 |
| [`dev`](#component-dev) | Delega comandos de desarrollo, como la generación de documentación, a la CLI independiente del workspace ontobdc-dev. | 1 |
| [`drawing`](#component-drawing) | Clasifica y extrae vistas semánticas de dibujos CAD - viewports, títulos, clústeres, referencias y relaciones - incluyendo la conversión de DWG a DXF. | 6 |
| [`ifc`](#component-ifc) | Reporta la salud de los modelos IFC de un proyecto y crea elementos IFC en puntos seleccionados en un dibujo DXF o DWG. | 9 |
| [`project`](#component-project) | Crea, adjunta, actualiza, inspecciona y mantiene proyectos InfoBIM y sus entidades. | 44 |
| [`run`](#component-run) | Ejecuta una máquina de estados finitos en un proyecto InfoBIM, a partir del YAML de su statechart. | 1 |

</div>


## 2d { #component-2d }


<div class="cli-reference-command" markdown="1">

### Base 2D command handler. { #component-2d-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim 2d --help
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--help` | Print the status of the optional 2D stack and the tree of every 2D command registered in the active executable. | `-h` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Install the optional 2D viewer extra (PySide6 / Qt DXF viewer). { #component-2d-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim 2d --enable
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--enable` | Install the optional InfoBIM 2D extra, which brings PySide6 and the Qt-backed interactive DXF viewer. Equivalent to manually running 'python -m pip install --upgrade 'infobim\[2d\]''. | - | Sin valor |


</div>



## annotate { #component-annotate }


<div class="cli-reference-command" markdown="1">

### Base annotation component command handler. { #component-annotate-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --help
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--help` | Print the tree of commands registered under the \`annotation\` logical component of InfoBIM. | `-h` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Empty optional fields of an annotation of an InfoBIM project. { #component-annotate-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --clear <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation to change. | - | `str` |
| `--clear` | Field to empty: text, author, related, completed\_at or geometry. Repeat it for each field. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Create an annotation of a given type in an InfoBIM project. { #component-annotate-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --type <value> --title <value> --related <value> --text <value> --author <value> --completed-at <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--type` | Type of the annotation, by its IRI or by a label or identifier in any language, such as note, issue or question. Optional: a note when omitted. | - | `str` |
| `--title` | Title of the annotation. | - | `str` |
| `--related` | File of the container the annotation refers to, other than the one it was made on. Optional; repeat it for each file. | - | `Path` |
| `--text` | Text of the annotation. Optional. | - | `str` |
| `--author` | Author of the annotation. Optional. | - | `str` |
| `--completed-at` | Completion date and time in ISO 8601 format. Optional. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Take a geometry off an annotation of an InfoBIM project. { #component-annotate-command-4 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --delete-geometry <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation whose geometry is taken off. | - | `str` |
| `--delete-geometry` | Identifier of the geometry to take off. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Export the annotations of one type of an InfoBIM project, as an Excel workbook. { #component-annotate-command-5 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --export <value> --type <value> --only <value> --output <value> --language <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--export` | Format of the export. The only one is: excel. | - | `str` |
| `--type` | Annotation type whose annotations are exported: its IRI, or a label or identifier in any language. | - | `str` |
| `--only` | Global ids, separated by a vertical bar, of the only annotations to export, which are written in that order. When omitted, every annotation of the type is exported, oldest first. | - | `str` |
| `--output` | Where to write the file. When omitted it is left with the ETL files. | - | `Path` |
| `--language` | Language of the words in the file (en, pt-br, es-es). Default: en. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### List the annotations of an InfoBIM project, grouped by the annotation types the ontology declares. { #component-annotate-command-6 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --type <value> --open --list
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--type` | List only the annotations of this annotation type: its IRI, or a label or identifier in any language. | - | `str` |
| `--open` | List only the annotations that are not completed. | - | Sin valor |
| `--list` | List the annotations of the project, grouped by type. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Move a geometry of an annotation of an InfoBIM project. { #component-annotate-command-7 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --move-geometry <value> --by <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation whose geometry is moved. | - | `str` |
| `--move-geometry` | Identifier of the geometry to move. | - | `str` |
| `--by` | How far to move it: one number for each coordinate, separated by commas. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Create an annotation of a given type at points picked on a DXF drawing of an InfoBIM project. { #component-annotate-command-8 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --type <value> --point <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--type` | Type of the annotation, by its IRI or by a label or identifier in any language, such as note, issue or question. | - | `str` |
| `--point` | Drawing on which the annotation points are picked. | - | `Path` |


</div>


<div class="cli-reference-command" markdown="1">

### Put back a geometry of an annotation of an InfoBIM project. { #component-annotate-command-9 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --restore-geometry <value> --wkt <value> --position <value> --shape <value> --stroke <value> --stroke-width <value> --fill <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation the geometry is put back on. | - | `str` |
| `--restore-geometry` | Identifier the geometry had. | - | `str` |
| `--wkt` | Well-known text of the geometry. | - | `str` |
| `--position` | Where it was among the geometries of the annotation, from zero. | - | `str` |
| `--shape` | The shape it was made as, when it was made as one. | - | `str` |
| `--stroke` | Colour of the border, as \#rrggbb. | - | `str` |
| `--stroke-width` | Width of the border, a number above zero. | - | `str` |
| `--fill` | Colour of the fill, as \#rrggbb, or none for no fill. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Put a shape on an annotation of an InfoBIM project. { #component-annotate-command-10 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --shape <value> --param <value> --stroke <value> --stroke-width <value> --fill <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation to put the shape on. | - | `str` |
| `--shape` | Shape to put: rectangle, circle, amoeba, cross, box, cylinder, sphere or lollipop. | - | `str` |
| `--param` | A number of the shape as name=value, such as radius=2. Repeat it for each. | - | `str` |
| `--stroke` | Colour of the border, as \#rrggbb. | - | `str` |
| `--stroke-width` | Width of the border, a number above zero. | - | `str` |
| `--fill` | Colour of the fill, as \#rrggbb. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Change how a geometry of an annotation of an InfoBIM project is drawn. { #component-annotate-command-11 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --style-geometry <value> --stroke <value> --stroke-width <value> --fill <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation whose geometry is restyled. | - | `str` |
| `--style-geometry` | Identifier of the geometry to restyle. | - | `str` |
| `--stroke` | Colour of the border, as \#rrggbb. | - | `str` |
| `--stroke-width` | Width of the border, a number above zero. | - | `str` |
| `--fill` | Colour of the fill, as \#rrggbb, or none for no fill. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Change the data of an annotation of an InfoBIM project, by its global id. { #component-annotate-command-12 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --type <value> --title <value> --text <value> --author <value> --related <value> --completed-at <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation to change. | - | `str` |
| `--type` | New type of the annotation. | - | `str` |
| `--title` | New title of the annotation. | - | `str` |
| `--text` | New text of the annotation. | - | `str` |
| `--author` | New author of the annotation. | - | `str` |
| `--related` | File of the container the annotation refers to; repeat it for each file. They replace the related documents. | - | `Path` |
| `--completed-at` | Completion date and time in ISO 8601 format. Optional. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Keep the view of an annotation of an InfoBIM project. { #component-annotate-command-13 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim annotate --global-id <value> --guid <value> --view <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the annotation whose view is kept. | - | `str` |
| `--view` | The picture, a PNG, as base64 text. | - | `str` |


</div>



## cli { #component-cli }


<div class="cli-reference-command" markdown="1">

### Base CLI component command handler. { #component-cli-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim --help
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--help` | Print the tree of commands registered under the \`cli\` logical component of InfoBIM. | `-h` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Initialize OntoBDC and InfoBIM in the current directory. { #component-cli-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim init
```


</div>


<div class="cli-reference-command" markdown="1">

### Run the local InfoBIM server. { #component-cli-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim serve
```


</div>


<div class="cli-reference-command" markdown="1">

### Display the version of InfoBIM. { #component-cli-command-4 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim --version
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--version` | Print the version string reported by the active InfoBIM Python distribution installed in the current environment. | `-v` | Sin valor |


</div>



## comment { #component-comment }


<div class="cli-reference-command" markdown="1">

### Comment on an entity of an InfoBIM project. { #component-comment-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim comment --global-id <value> --guid <value> --create <value> --author <value> --reply-to <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the entity to comment on. | - | `str` |
| `--create` | The text of the comment. | - | `str` |
| `--author` | Who says it. When omitted, the comment has no author. | - | `str` |
| `--reply-to` | Global id of the comment of the thread this one answers. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Delete a comment of an InfoBIM project. { #component-comment-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim comment --global-id <value> --delete <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--delete` | Global id of the comment to remove. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### List the comments on an entity of an InfoBIM project. { #component-comment-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim comment --global-id <value> --guid <value> --list
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | Global id of the entity whose comments are listed. | - | `str` |
| `--list` | List the comments of the entity. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Change the text or the author of a comment of an InfoBIM project. { #component-comment-command-4 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim comment --global-id <value> --update <value> --text <value> --author <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--update` | Global id of the comment to change. | - | `str` |
| `--text` | What the comment says from now on. | - | `str` |
| `--author` | Who says it from now on. | - | `str` |


</div>



## context { #component-context }


<div class="cli-reference-command" markdown="1">

### Describe a modelling term: the facade published for it, or else the definition of its IFC class. { #component-context-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim context --entity <value> --describe
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--entity` | Name or IRI of the entity to describe. | - | `str` |
| `--describe` | Describe the entity by its facade, or else by the definition of its IFC class. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Inspect the facade published for an entity, or list every entity. { #component-context-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim context [--entity <value>] --inspect
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--entity` | IRI of the entity to inspect. When omitted, list every entity brasidatacenter publishes. | - | `str` |
| `--inspect` | Request the entity's facade (or the list of entities) from brasidatacenter. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the kinds of the taxonomy whose IFC elements can be listed, with the names they are asked for. { #component-context-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim context --kind --inspect
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--kind` | Select the kinds of the taxonomy. | - | Sin valor |
| `--inspect` | List the kinds with their names by language. | - | Sin valor |


</div>



## dev { #component-dev }


<div class="cli-reference-command" markdown="1">

### Delegate dev commands to the ontobdc-dev workspace CLI. { #component-dev-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim dev
```


</div>



## drawing { #component-drawing }


<div class="cli-reference-command" markdown="1">

### Base drawing component command handler. { #component-drawing-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim drawing --help
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--help` | Print the tree of commands registered under the \`drawing\` logical component of InfoBIM. | `-h` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Discover the Drawing Views of a DXF or DWG sheet and model them in the project, each one as the region of the sheet it frames. { #component-drawing-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim drawing --global-id <value> --view <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--view` | DXF or DWG sheet whose Drawing Views are discovered. | - | `Path` |


</div>


<div class="cli-reference-command" markdown="1">

### Discover the Drawing Views of a DWG sheet from the DXF it was already converted into, and model them in the project. { #component-drawing-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim drawing --global-id <value> --view <value> --dxf <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--view` | DWG sheet whose Drawing Views are discovered. | - | `Path` |
| `--dxf` | The DXF the DWG sheet was already converted into. | - | `Path` |


</div>


<div class="cli-reference-command" markdown="1">

### Place one layout of a drawing, with what it frames of the model, in a storey of the federation of the project. { #component-drawing-command-4 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim drawing --global-id <value> --view <value> --storey <value> --federate-view <value> --layout <value> --regions <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--view` | DXF or DWG sheet whose Drawing Views are discovered. | - | `Path` |
| `--storey` | The GlobalId of the storey of the federation the layout belongs to. | - | `str` |
| `--federate-view` | The title the federated layout takes. | - | `str` |
| `--layout` | The layout of the drawing to federate: Model, or the name of a sheet. | - | `str` |
| `--regions` | What the layout frames of the model, in the units of the drawing: a JSON array of objects with minX, minY, maxX and maxY, one for each region, and for each viewport of a sheet its paperPerModel too: the units of paper one unit of the drawing takes in it. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Place one layout of a DWG drawing, with what it frames of the model, in a storey of the federation of the project, from the DXF it was already converted into. { #component-drawing-command-5 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim drawing --global-id <value> --view <value> --storey <value> --federate-view <value> --layout <value> --regions <value> --dxf <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--view` | DXF or DWG sheet whose Drawing Views are discovered. | - | `Path` |
| `--storey` | The GlobalId of the storey of the federation the layout belongs to. | - | `str` |
| `--federate-view` | The title the federated layout takes. | - | `str` |
| `--layout` | The layout of the drawing to federate: Model, or the name of a sheet. | - | `str` |
| `--regions` | What the layout frames of the model, in the units of the drawing: a JSON array of objects with minX, minY, maxX and maxY, one for each region, and for each viewport of a sheet its paperPerModel too: the units of paper one unit of the drawing takes in it. | - | `str` |
| `--dxf` | The DXF the DWG drawing was already converted into. | - | `Path` |


</div>


<div class="cli-reference-command" markdown="1">

### Place a page of a PDF, or an image, as a drawing in a storey of the federation of the project. { #component-drawing-command-6 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim drawing --global-id <value> --view <value> --federate-paper <value> --storey <value> --page <value> --scale <value> --paper-width <value> --paper-height <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--view` | DXF or DWG sheet whose Drawing Views are discovered. | - | `Path` |
| `--federate-paper` | The title the federated drawing takes. | - | `str` |
| `--storey` | The GlobalId of the storey of the federation the drawing belongs to. | - | `str` |
| `--page` | The page of the PDF that is the drawing, from 1; 1 for an image. | - | `str` |
| `--scale` | The scale the page was drawn at, 1:&lt;number&gt;, as 1:100. | - | `str` |
| `--paper-width` | The width of the paper, in millimetres. | - | `str` |
| `--paper-height` | The height of the paper, in millimetres. | - | `str` |


</div>



## ifc { #component-ifc }


<div class="cli-reference-command" markdown="1">

### Base IFC component command handler. { #component-ifc-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --help
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--help` | Print the tree of commands registered under the \`ifc\` logical component of InfoBIM. | `-h` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Describe an IFC class: its attributes and the property sets that apply to it. { #component-ifc-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --ifc-class <value> --schema <value> --describe
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--ifc-class` | The name of the IFC class to describe, such as IfcWall. | - | `str` |
| `--schema` | The IFC schema the class is read in: IFC2X3, IFC4 or IFC4X3. When omitted, IFC4, the one the ontologies of InfoBIM describe. | - | `str` |
| `--describe` | List the attributes of the class and the property sets and quantity sets that apply to it. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Report the health of the IFC models of an InfoBIM project. { #component-ifc-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --health --ifc-model-path <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--health` | Report, model by model, which verifications of the geometric health of an IFC model hold and why the others do not. | - | Sin valor |
| `--ifc-model-path` | The one IFC model to report on. When omitted, every IFC model the project declares. | - | `Path` |


</div>


<div class="cli-reference-command" markdown="1">

### Inspect an IFC element of an InfoBIM project by its GlobalId. { #component-ifc-command-4 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --guid <value> --ifc-model-path <value> --inspect
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the IFC element to inspect. | - | `str` |
| `--ifc-model-path` | The IFC model that holds the element, by its path or relative to the project. When omitted, every IFC model the project declares is searched, and then the file of the federation that holds the element. | - | `Path` |
| `--inspect` | Read the element: its class, its attributes and the model that holds it. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Create IFC elements of the kind a term names at points picked on a DXF or DWG drawing. { #component-ifc-command-5 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --term <value> --point <value> --ifc-model-path <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--term` | Name of the element kind, in natural language. | - | `str` |
| `--point` | DXF or DWG drawing on which the element points are picked. | - | `Path` |
| `--ifc-model-path` | IFC model of the project to create the elements in. When omitted, the project's own model, named after its IfcProject GlobalId, created if it does not exist yet. | - | `Path` |


</div>


<div class="cli-reference-command" markdown="1">

### List the property sets of an IFC element of an InfoBIM project by its GlobalId. { #component-ifc-command-6 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --guid <value> --ifc-model-path <value> --pset
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the IFC element whose property sets are listed. | - | `str` |
| `--ifc-model-path` | The IFC model that holds the element, by its path or relative to the project. When omitted, every IFC model the project declares is searched, and then the file of the federation that holds the element. | - | `Path` |
| `--pset` | List the property sets and quantity sets of the element, with their properties. With the name of a set, list only that set. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Change the properties of one property set or quantity set of an IFC element of an InfoBIM project. { #component-ifc-command-7 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --guid <value> --ifc-model-path <value> --pset <value> --update <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the IFC element whose property set is changed. | - | `str` |
| `--ifc-model-path` | The IFC model that holds the element, by its path or relative to the project. When omitted, every IFC model the project declares is searched, and then the file of the federation that holds the element. | - | `Path` |
| `--pset` | The name of the property set or quantity set to change, such as Pset\_WallCommon. | - | `str` |
| `--update` | The properties to change: a JSON object, or name=value pairs, of the property and its new text. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### List, or change, the units of the IfcProject of an InfoBIM project by its GlobalId. { #component-ifc-command-8 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --guid <value> --ifc-model-path <value> --units --update <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the IfcProject whose units are listed or changed. | - | `str` |
| `--ifc-model-path` | The dataset of the IfcProject of the project, \`.\_\_infobim\_\_\`: the units are the ones of the descriptor of the project. | - | `Path` |
| `--units` | List the units of the IfcProject: a field for each type of unit of IFC, with the unit the project has of it, no value when it has none, and the units it can be given. | - | Sin valor |
| `--update` | With --units, the units to change: a JSON object, or name=value pairs, of the type of unit and the symbol of its unit. An empty text leaves the project with no unit of the type. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Change the fields of an IFC element of an InfoBIM project by its GlobalId. { #component-ifc-command-9 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim ifc --global-id <value> --guid <value> --ifc-model-path <value> --update <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the IFC element to change. | - | `str` |
| `--ifc-model-path` | The IFC model that holds the element, by its path or relative to the project. When omitted, every IFC model the project declares is searched, and then the file of the federation that holds the element. | - | `Path` |
| `--update` | The values to write: a path to a .json or .csv file, a JSON object, or key=value assignments separated by commas. | - | `str` |


</div>



## project { #component-project }


<div class="cli-reference-command" markdown="1">

### Attach an imported InfoBIM project onto the current storage root. { #component-project-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --project-path <value> --config <value> --attach
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--project-path` | Resolve an InfoBIM project path from \`--project-path\`, \`--project\`, or the current working directory to the project container underneath it. | `--project` | `Path` |
| `--config` | The config of the application, as text (YAML or JSON), whose constraints the refresh run by the attach replicates into the config of the project. When omitted, the config of the project is left as it is. | - | `str` |
| `--attach` | Validate the project container's metadata, register it in the root storage index and then run the project refresh pipeline so datasets, manifests and RO-Crate agree with what the container actually holds. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Base project component command handler. { #component-project-command-2 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --help
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--help` | Print the tree of commands registered under the \`project\` logical component of InfoBIM. | `-h` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Create a new InfoBIM Project with the given name. { #component-project-command-3 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --create <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--create` | Title of the new InfoBIM project to create. A filesystem slug is derived from this title and used as the container folder name; the pipeline then writes the container metadata, initializes the reserved InfoBIM dataset and registers the project in the storage index. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Refresh an existing InfoBIM Project container. { #component-project-command-4 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --config <value> --refresh
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--config` | The config of the application, as text (YAML or JSON), whose constraints the refresh replicates into the config of the project, replacing what it held. When omitted, the config of the project is left as it is. | - | `str` |
| `--refresh` | Run the project refresh pipeline on the selected InfoBIM project. Refreshing rebuilds datasets, datapackage and RO-Crate from the files the project container actually holds; it never writes values into metadata fields (use \`project --update &lt;source&gt;\` instead). | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Create a new dataset inside a selected InfoBIM Project. { #component-project-command-5 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --create-dataset <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--create-dataset` | Title of the new dataset to create inside the selected project. When --global-id is omitted the project is resolved from the current working directory. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Attach a dataset an InfoBIM Project holds and does not register. { #component-project-command-6 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --attach-dataset <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--attach-dataset` | The folder of the project that carries the metadata of the dataset to register. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Delete an InfoBIM Project from the index. { #component-project-command-7 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --delete <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--delete` | Storage identifier of the project to unregister. The project is first checked against the InfoBIM contract so a plain container cannot be removed through this command. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### List the entities of an InfoBIM Project. { #component-project-command-8 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | List every entity the project holds, grouped by the dataset of the container that keeps it. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Create an instance of an entity in an InfoBIM Project. { #component-project-command-9 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --create <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | The entity to create an instance of: its IRI, or a name OntoBDC knows. | - | `str` |
| `--create` | The values of the new instance: a path to a .json or .csv file, a JSON object, or key=value assignments separated by commas. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Make sure an InfoBIM Project has a dataset for an entity type. { #component-project-command-10 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --dataset
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | The entity the dataset must hold: its IRI, or a name OntoBDC knows. | - | `str` |
| `--dataset` | Create the dataset of the entity when the container has none. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Remove an entity of an InfoBIM Project. { #component-project-command-11 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --delete
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | Global id of the entity to remove. | - | `str` |
| `--delete` | Remove the entity. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Inspect one entity of an InfoBIM Project by its global id. { #component-project-command-12 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --inspect
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | Global id of the entity to inspect. | - | `str` |
| `--inspect` | Inspect the entity. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the instances of an entity type in an InfoBIM Project. { #component-project-command-13 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --list
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | The entity type whose instances are listed: its IRI, or a name OntoBDC knows. | - | `str` |
| `--list` | List the instances of the entity type, grouped by the dataset that keeps them. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Show the instances of an entity type of an InfoBIM Project as a tree. { #component-project-command-14 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --tree
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | The entity type whose instances are the roots of the tree: its IRI, or a name OntoBDC knows. | - | `str` |
| `--tree` | List the instances of the entity type, each with the entities below it that the facade of its type declares (facade:hasTreeViewChild), found in what the datasets say. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Change the fields of an entity of an InfoBIM Project. { #component-project-command-15 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --entity <value> --update <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--entity` | Global id of the entity to change. | - | `str` |
| `--update` | The values to write: a path to a .json or .csv file, a JSON object, or key=value assignments separated by commas. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Federate an IFC element of an InfoBIM Project. { #component-project-command-16 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --ifc-model-path <value> --guid <value> --federate
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--ifc-model-path` | The IFC model that holds the element to federate, by its path or relative to the project. | - | `Path` |
| `--guid` | The GlobalId of the IFC element to federate. | - | `str` |
| `--federate` | Federate the IFC element of the project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Create a new element of an IFC class in the federation of an InfoBIM Project. { #component-project-command-17 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --ifc-class <value> --federate-new
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--ifc-class` | The IFC class of the new element, such as IfcWall. | - | `str` |
| `--federate-new` | Create a new element of an IFC class in the federation of the project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the IFC classes a new element of the federation of an InfoBIM Project can be made of. { #component-project-command-18 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --federate-new --list
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--federate-new` | Select the new elements of the federation of the project. | - | Sin valor |
| `--list` | List the IFC classes a new element of the federation can be made of. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Create a site, a building or a storey in the federation of an InfoBIM Project. { #component-project-command-19 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --ifc-class <value> --name <value> --elevation <value> --parent <value> --federate-new-place
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--ifc-class` | IfcSite, IfcBuilding or IfcBuildingStorey. | - | `str` |
| `--name` | The name of the place. | - | `str` |
| `--elevation` | The height of a new IfcBuildingStorey, in metres. | - | `str` |
| `--parent` | The GlobalId of the IfcSite a new building is in, or of the IfcBuilding a new storey is in. | - | `str` |
| `--federate-new-place` | Create a site, a building or a storey in the federation of the project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Federate an Excel workbook of an InfoBIM Project. { #component-project-command-20 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --federate-spreadsheet
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The Excel workbook (.xlsx) of the project, by its path or relative to the project. | - | `str` |
| `--federate-spreadsheet` | Federate an Excel workbook of an InfoBIM Project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the federated elements of an InfoBIM Project. { #component-project-command-21 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --federated
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--federated` | List the federated elements of the project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the property sets and properties a table of an IFC class can add as columns. { #component-project-command-22 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --ifc-class <value> --federated-columns
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--ifc-class` | The IFC class of the elements, such as IfcWall. | - | `str` |
| `--federated-columns` | List the property sets and properties a table of an IFC class can add as columns. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Delete an element from the federation of an InfoBIM Project. { #component-project-command-23 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --guid <value> --delete-federated
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the federated element, or of the annotation of the federated layout, to delete; several, separated by commas, are deleted together. | - | `str` |
| `--delete-federated` | Delete an element from the federation of the project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the federated elements of an IFC class as a group of entities. { #component-project-command-24 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --ifc-class <value> --federated-entities
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--ifc-class` | The IFC class of the elements, such as IfcWall. | - | `str` |
| `--federated-entities` | List the federated elements of an IFC class as a group of entities. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Export the federated elements of an IFC class as an Excel workbook. { #component-project-command-25 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --ifc-class <value> --language <value> --federated-export
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--ifc-class` | The IFC class of the elements, such as IfcWall. | - | `str` |
| `--language` | Language of the headings of the workbook (en, pt-br, es-es). | - | `str` |
| `--federated-export` | Export the federated elements of an IFC class as an Excel workbook. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the federated Excel workbooks of an InfoBIM Project. { #component-project-command-26 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --federated-spreadsheets
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--federated-spreadsheets` | List the federated Excel workbooks of an InfoBIM Project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Report the health of a registered InfoBIM Project. { #component-project-command-27 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --config <value> --health
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--config` | The config of the application, as text (YAML or JSON). When given, health says as a warning, not as an error, whether the project holds the constraints it declares. When omitted, there is nothing to compare. | - | `str` |
| `--health` | Run the InfoBIM Project health check capability on the selected project. Health compares what the project declares in metadata, index, manifests and its IfcProject against the files it actually holds and reports every verification that fails. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Inspect a registered InfoBIM Project. { #component-project-command-28 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --inspect
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--inspect` | Print the project's registered metadata along with a static tree summarizing its reserved InfoBIM dataset, linkset and any additional datasets. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Inspect a registered InfoBIM Project in the interactive Textual tree viewer. { #component-project-command-29 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --inspect --interactive
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--inspect` | Open the project's registered metadata along with a tree summarizing its reserved InfoBIM dataset, linkset and any additional datasets inside the interactive Textual viewer. | - | Sin valor |
| `--interactive` | Open the project tree in the interactive Textual viewer with keyboard/mouse collapse and expand, native search, keyboard navigation (e=expand all, c=collapse all, q=quit, ↑/↓=navigate, Enter/Space=toggle a node). | `-i` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List the IFC elements of an InfoBIM project that are of a kind of the AECO taxonomy. { #component-project-command-30 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --kind <value> --list
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--kind` | The identifier of the kind in the AECO taxonomy, such as Porta. | - | `str` |
| `--list` | List the elements of the project that are of the kind. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### List every storage container registered as an InfoBIM Project. { #component-project-command-31 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --list
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--list` | Print the list of every storage container currently registered as an InfoBIM Project. Containers that do not match the Project contract are excluded from the result instead of being reported as errors. | `-l` | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Join the federated elements under a node of the spatial hierarchy of an InfoBIM Project, or those of it in one IFC class, in one IFC file. { #component-project-command-32 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --guid <value> --ifc-class <value> --direct --phase <value> --no-phase --elements <value> --merge-federated
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the site, building, storey or space whose federated elements are joined. | - | `str` |
| `--ifc-class` | Join only the federated elements of this IFC class, such as IfcBeam. | - | `str` |
| `--direct` | Join only the elements that the node is the last place of, and not those of the places under it; with no --guid, the elements that are in no place at all. | - | Sin valor |
| `--phase` | Join only the federated elements of this phase (the Status of their common property set), such as NEW; with no --guid and no --direct, every element of the phase. | - | `str` |
| `--no-phase` | Join only the federated elements that have no phase; with no --guid and no --direct, every one of them. | - | Sin valor |
| `--elements` | Join the federated elements with these GlobalIds, separated by a vertical bar, and only them; it takes no --guid, --ifc-class or --direct. | - | `str` |
| `--merge-federated` | Join the federated elements under the node, or those of it in one class, in one IFC file. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Move an element of a federated IFC file. { #component-project-command-33 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --guid <value> --by <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the element or drawing view to move. | - | `str` |
| `--by` | How far to move it, in metres, as a JSON list of three numbers: x, y and z of the world. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Move a file or folder of an InfoBIM Project into another folder of it. { #component-project-command-34 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --move <value> --to <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--move` | Path, relative to the project, of the file or folder to move. | - | `str` |
| `--to` | Path, relative to the project, of the folder it is moved into; \`.\` is the project itself. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Write the sheet of a federated Excel workbook again, from the dictionary and the federation. { #component-project-command-35 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --refresh-spreadsheet
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The Excel workbook (.xlsx) of the project, by its path or relative to the project. | - | `str` |
| `--refresh-spreadsheet` | Write the sheet of a federated Excel workbook again, from the dictionary and the federation. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Connect to a remote InfoBIM Project by the URL of its file. { #component-project-command-36 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --remote <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--remote` | http or https URL of the remote InfoBIM project file (.obdc). The file is downloaded into the current directory; an existing file of the same name is not overwritten. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Turn an element of a federated IFC file about its own origin. { #component-project-command-37 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --guid <value> --rotation <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--guid` | The GlobalId of the element or drawing view to turn. | - | `str` |
| `--rotation` | The rotation, a 3x3 matrix in row-major order as a JSON list of nine numbers. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### Scan a tree of folders for InfoBIM projects and answer their name, description and relative path. { #component-project-command-38 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --scan --root <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--scan` | Scan the tree of folders for InfoBIM projects. | - | Sin valor |
| `--root` | The folder the scan starts from. When omitted, the current working directory. | - | `str` |


</div>


<div class="cli-reference-command" markdown="1">

### List the dictionary of a federated Excel workbook. { #component-project-command-39 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --spreadsheet-dictionary
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The Excel workbook (.xlsx) of the project, by its path or relative to the project. | - | `str` |
| `--spreadsheet-dictionary` | List the dictionary of a federated Excel workbook. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Add a value of the federation to the dictionary of a federated Excel workbook. { #component-project-command-40 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --guid <value> --property <value> --property-set <value> --unit <value> --spreadsheet-entry
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The Excel workbook (.xlsx) of the project, by its path or relative to the project. | - | `str` |
| `--guid` | The GlobalId of the federated element the value is of. | - | `str` |
| `--property` | The property the value is of: an attribute of the element (GlobalId, Name or Tag), or a property of one of its property sets. | - | `str` |
| `--property-set` | The property set of the property. Not given, the property is an attribute of the element. | - | `str` |
| `--unit` | The unit the value is in (such as m³), for a value whose model gives it none. A model that has the unit keeps it, and the unit is not given. | - | `str` |
| `--spreadsheet-entry` | Add a value of the federation to the dictionary of a federated Excel workbook. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Remove an entry from the dictionary of a federated Excel workbook. { #component-project-command-41 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --row <value> --spreadsheet-remove
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The Excel workbook (.xlsx) of the project, by its path or relative to the project. | - | `str` |
| `--row` | The row of the entry in the sheet InfoBIM, as the dictionary lists it. | - | `str` |
| `--spreadsheet-remove` | Remove an entry from the dictionary of a federated Excel workbook. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Add the sum of a quantity of the federation to the dictionary of a federated Excel workbook. { #component-project-command-42 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --ifc-class <value> --name-pattern <value> --property <value> --property-set <value> --unit <value> --spreadsheet-sum
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The Excel workbook (.xlsx) of the project, by its path or relative to the project. | - | `str` |
| `--ifc-class` | The IFC class of the elements that are added up, such as IfcWall. | - | `str` |
| `--name-pattern` | The name filter: the whole name has to match it, whatever the case, with \`\*\` for any text and \`?\` for one character (\`encam\*\` starts with encam, \`\*13\` ends with 13, \`\*window\*\` has window in it): only the elements whose name matches are added up. \`\*\` alone is every element of the class. | - | `str` |
| `--property` | The quantity that is added up, by its name in the set. | - | `str` |
| `--property-set` | The property set or quantity set of the quantity. | - | `str` |
| `--unit` | The unit the value is in (such as m³), for a value whose model gives it none. A model that has the unit keeps it, and the unit is not given. | - | `str` |
| `--spreadsheet-sum` | Add the sum of a quantity of the federation to the dictionary of a federated Excel workbook. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Take an Excel workbook out of the federation of an InfoBIM Project. { #component-project-command-43 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --spreadsheet-path <value> --unfederate-spreadsheet
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--spreadsheet-path` | The federated Excel workbook, by its path from the root of the project, as the federated workbooks list it. | - | `str` |
| `--unfederate-spreadsheet` | Take an Excel workbook out of the federation of an InfoBIM Project. | - | Sin valor |


</div>


<div class="cli-reference-command" markdown="1">

### Update a registered InfoBIM Project from a declared source. { #component-project-command-44 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim project --global-id <value> --update <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--update` | Source of values to write into the project's metadata and dataset fields. Accepts a path to a .csv file, a path to a .json file, or inline key=value assignments separated by commas. | - | `str` |


</div>



## run { #component-run }


<div class="cli-reference-command" markdown="1">

### Run a finite state machine on an InfoBIM project, from the YAML of its statechart. { #component-run-command-1 }

<div class="cli-reference-label">Sintaxis</div>

```bash
infobim run --global-id <value> --fsm <value>
```


| Argumento | Descripción | Alias | Valor |
| --- | --- | --- | --- |
| `--global-id` | Resolve the GlobalId of an IfcProject to the InfoBIM project that carries it, and to the container underneath it. | - | `str` |
| `--fsm` | Path of the statechart YAML of the machine to run, or its path inside an installed package. | - | `Path` |


</div>
