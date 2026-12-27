# What InfoBIM is

InfoBIM turns a construction folder into a **project**: it recognises what each file is, keeps everything in one organised view and shows models and drawings together. Files stay where they are, in their original formats.

## Concepts

| Concept | What it is |
| --- | --- |
| Storage root | Folder initialised with `infobim init`; it keeps the index of projects. |
| Project | A registered folder, with InfoBIM data in `.__infobim__/` and an `IfcProject` declaration. |
| Identity | The GlobalId of the `IfcProject` identifies the project. |
| Refresh | `project --refresh` brings the project up to date with the files of the folder. |

## Under the hood

The engine is [OntoBDC](https://docs.ontobdc.org/), which handles containers, datasets and checks. InfoBIM adds the IFC and buildingSMART rules.

Next: [Installation](installation.md).
