# How the command tree works

`infobim`, `infobim annotate` and `infobim project --help` show different slices of the same tree. It is not written by hand and there is no central file of commands: it is built on every run, reading the `METADATA` of the commands found in the installed package.

The machinery (discovery, routing and drawing) belongs to the `ontobdc` package. InfoBIM ships its commands and tells the machinery to search the `infobim` package.

## The plugin convention

Each component (`cli`, `project`, `annotate`, `comment`, `ifc`, `drawing`, `context`, `run`...) keeps its commands in:

```text
src/infobim/<component>/plugin/command/*.py
```

A command is a class that implements `CliCommandPort` and declares `METADATA`. There is nowhere else to register it.

Several commands are OntoBDC's own, re-exported. Annotation creation adds the project selector (`--global-id` or the current folder) and CSV storage:

```python
class InfoBimAnnotationCreateCommand(ContainerCommandProxy):
    METADATA: CliCommandMetadata = CliCommandMetadata(
        id="annotate_create",
        logical_component="annotate",
        description="Create an annotation of a given type in an InfoBIM project.",
        arguments=[
            {
                "accepts": ["--global-id"],
                "valued": True,
                "parameter": "global_id",
                "description": "Select the project by the GlobalId carried by its IfcProject.",
                "type": "str",
            },
            # ...
        ],
    )

    @staticmethod
    def accepts(args: List[str]) -> bool: ...
    def run(self) -> CommandResponse: ...
```

| Field | Used for |
| --- | --- |
| `id` | Unique key of the command. |
| `logical_component` | Component the command belongs to. |
| `description` | Text shown under the command in the tree. |
| `arguments` | Flags (`accepts`, `valued`, `optional`, `description`, `parameter`, `type`), used to read parameters and to build the usage line. |
| `depends_on` | Checks the command depends on; by default, an initialised storage root. |
| `interactive` | The command owns the terminal (TUI); it takes neither `--json` nor `--html`. |

## Discovery

`CommandLoader` looks into `infobim/<component>/plugin/command/`, imports the modules and keeps the `CliCommandPort` classes whose `METADATA.logical_component` is the requested component. What the class declares counts, not the folder. A module that fails to import raises a warning and is left out.

`2d` and `dev` are special: the public command is a `proxy.py` that forwards to the real commands, kept elsewhere.

## Dispatch

1. The `cli` commands are the initial candidates.
2. If the first argument does not start with `-` and has commands (`annotate`, `project`), they become the candidates.
3. Each candidate answers `accepts(args)`.
4. Exactly one wins. None, or more than one, is an error (`CliCommandArgumentException`): ambiguity is never silently resolved.

Then the parameters are validated and the command runs. An error becomes a response with the commands closest to what was typed.

## Drawing

`CommandTreeAdapter` discovers the commands and turns each `METADATA` into a catalog; `TerminalTreeAdapter` draws the tree (component, usage line and description). In the usage line a flag gets `<value>` when it takes a value, `{a|b}` when it has more than one spelling and `[...]` when it is optional.

| Typed command | What the tree shows |
| --- | --- |
| `infobim`, `infobim --help` or `-h` | Every component. |
| `infobim cli` | Only the `cli` component. |
| `infobim annotate` | Only the `annotate` component. |

Each component follows the same pattern, with a base command that loads the component's commands and hands them to the drawing. The welcome command leaves itself out of the tree it prints.

## The consequence

A new command needs no change to a router, a registry or a help file: the class in the `plugin/command/` folder is enough. Since routing and help read the same `METADATA`, the arguments shown are the ones the command declares.
