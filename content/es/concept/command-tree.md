# Cómo funciona el árbol de comandos

`infobim`, `infobim annotate` e `infobim project --help` muestran partes distintas del mismo árbol. No se escribe a mano y no existe un archivo central de comandos: se construye en cada ejecución, leyendo el `METADATA` de los comandos que hay en el paquete instalado.

El mecanismo (descubrimiento, enrutamiento y dibujo) es del paquete `ontobdc`. InfoBIM aporta sus comandos y le indica que busque en el paquete `infobim`.

## La convención de plugins

Cada componente (`cli`, `project`, `annotate`, `comment`, `ifc`, `drawing`, `context`, `run`...) guarda sus comandos en:

```text
src/infobim/<component>/plugin/command/*.py
```

Un comando es una clase que implementa `CliCommandPort` y declara `METADATA`. No hay otro lugar donde registrarlo.

Varios comandos son del propio OntoBDC, reexportados. La creación de anotaciones agrega la selección del proyecto (`--global-id` o la carpeta actual) y el almacenamiento en CSV:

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

| Campo | Para qué sirve |
| --- | --- |
| `id` | Clave única del comando. |
| `logical_component` | Componente al que pertenece el comando. |
| `description` | Texto que aparece bajo el comando en el árbol. |
| `arguments` | Flags (`accepts`, `valued`, `optional`, `description`, `parameter`, `type`), usados para leer los parámetros y armar la línea de uso. |
| `depends_on` | Verificaciones de las que depende el comando; por defecto, una raíz de almacenamiento iniciada. |
| `interactive` | El comando controla la terminal (TUI); no admite `--json` ni `--html`. |

## Descubrimiento

`CommandLoader` busca en `infobim/<componente>/plugin/command/`, importa los módulos y conserva las clases `CliCommandPort` cuyo `METADATA.logical_component` es el componente pedido. Cuenta lo que declara la clase, no la carpeta. Un módulo que no se puede importar genera un aviso y queda fuera.

`2d` y `dev` son casos aparte: el comando público es un `proxy.py` que delega en los comandos reales, guardados en otro lugar.

## Despacho

1. Los comandos de `cli` son los candidatos iniciales.
2. Si el primer argumento no empieza con `-` y tiene comandos (`annotate`, `project`), esos pasan a ser los candidatos.
3. Cada candidato responde a `accepts(args)`.
4. Gana exactamente uno. Ninguno, o más de uno, es un error (`CliCommandArgumentException`): la ambigüedad nunca se resuelve en silencio.

Después se validan los parámetros y el comando se ejecuta. Un error se convierte en una respuesta con los comandos más parecidos a lo escrito.

## Dibujo

`CommandTreeAdapter` descubre los comandos y convierte cada `METADATA` en un catálogo; `TerminalTreeAdapter` dibuja el árbol (componente, línea de uso y descripción). En la línea de uso, el flag lleva `<value>` cuando recibe un valor, `{a|b}` cuando tiene más de una grafía y `[...]` cuando es opcional.

| Comando escrito | Qué muestra el árbol |
| --- | --- |
| `infobim`, `infobim --help` o `-h` | Todos los componentes. |
| `infobim cli` | Solo el componente `cli`. |
| `infobim annotate` | Solo el componente `annotate`. |

Cada componente sigue el mismo patrón, con un comando base que carga los comandos del componente y los entrega al dibujo. El comando de bienvenida se excluye del árbol que él mismo imprime.

## La consecuencia

Un comando nuevo no exige cambiar un enrutador, un registro ni un archivo de ayuda: basta la clase en la carpeta `plugin/command/`. Como el enrutamiento y la ayuda leen el mismo `METADATA`, los argumentos mostrados son los que declara el comando.
