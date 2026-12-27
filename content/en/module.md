# Module reference

Browse the `infobim` package layout by component. Each component lists the plugin surfaces it declares and how many commands it registers.

<div class="module-reference-index" markdown="1">

| Module | Description | Plugin surfaces | Commands |
| --- | --- | --- | ---: |
| [`2d`](cli.md#component-2d) | Launch the optional PySide6 2D viewer to open DXF/DWG drawings and pick points for annotations and IFC elements. | `capability`, `command` | 2 |
| [`annotate`](cli.md#component-annotate) | Create, update, list, export and delete W3C-style annotations on an InfoBIM project, including picking points on a DXF drawing. | `command` | 13 |
| [`cli`](cli.md#component-cli) | Core entry points of the InfoBIM executable: initialize a workspace, run the local server and report the installed version. | `capability`, `check`, `command`, `machine` | 4 |
| [`comment`](cli.md#component-comment) | Create, list, change and delete the comments of a thread of an entity of an InfoBIM project, whether a dataset keeps the entity or an IFC model does. | `command` | 4 |
| [`context`](cli.md#component-context) | Inspect values held in the execution context dictionary. | `capability`, `command`, `machine` | 3 |
| [`dev`](cli.md#component-dev) | Delegate development commands, such as documentation generation, to the separate ontobdc-dev workspace CLI. | `command` | 1 |
| [`drawing`](cli.md#component-drawing) | Classify and extract semantic views from CAD drawings - viewports, titles, clusters, references and relationships - including DWG to DXF conversion. | `capability`, `check`, `command`, `machine` | 6 |
| [`ifc`](cli.md#component-ifc) | Report the health of a project's IFC models and create IFC elements at points picked on a DXF or DWG drawing. | `capability`, `check`, `command`, `machine`, `resolver` | 9 |
| [`project`](cli.md#component-project) | Create, attach, update, inspect and maintain InfoBIM projects and their entities. | `capability`, `check`, `command`, `machine`, `parameter` | 44 |
| [`run`](cli.md#component-run) | Run a finite-state machine on an InfoBIM project, from the YAML of its statechart. | `command` | 1 |

</div>
