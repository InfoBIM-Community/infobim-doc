# Classification

## Disciplines

Elements are classified into 11 AECO disciplines: Architectural, Facade, Structural, MEP, Mechanical, Electrical, Plumbing, Lighting, Fire and life safety, Masterplan and Civil.

## Kinds

A kind selects IFC elements by a criterion: predefined type, material or property.

```bash
infobim context --kind --inspect
infobim project --kind <identifier> --list
```

A kind with no criterion of its own is not guessed: the command warns how many elements of the class the model has and lists none.
