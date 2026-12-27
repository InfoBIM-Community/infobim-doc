# Clasificación

## Disciplinas

Los elementos se clasifican en 11 disciplinas AECO: Arquitectura, Fachada, Estructura, Instalaciones (MEP), Mecánica, Eléctrica, Sanitaria, Iluminación, Seguridad contra incendios, Plan maestro y Civil.

## Tipos

Un tipo (*kind*) selecciona elementos IFC por un criterio: tipo predefinido, material o propiedad.

```bash
infobim context --kind --inspect
infobim project --kind <identifier> --list
```

Un tipo sin criterio propio no se adivina: el comando avisa cuántos elementos de la clase tiene el modelo y no lista ninguno.
