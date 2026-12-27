# Como funciona a árvore de comandos

`infobim`, `infobim annotate` e `infobim project --help` mostram pedaços diferentes da mesma árvore. Ela não é escrita à mão e não existe um arquivo central de comandos: é montada a cada execução, lendo o `METADATA` dos comandos encontrados no pacote instalado.

O mecanismo (descoberta, roteamento e desenho) é do pacote `ontobdc`. O InfoBIM traz os seus comandos e diz ao mecanismo para procurar no pacote `infobim`.

## A convenção de plugins

Cada componente (`cli`, `project`, `annotate`, `comment`, `ifc`, `drawing`, `context`, `run`...) guarda os comandos em:

```text
src/infobim/<component>/plugin/command/*.py
```

Um comando é uma classe que implementa `CliCommandPort` e declara `METADATA`. Não há outro lugar para registrá-lo.

Vários comandos são do próprio OntoBDC, reexportados. O de criar anotação acrescenta a seleção do projeto (`--global-id` ou a pasta atual) e o armazenamento em CSV:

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

| Campo | Para que serve |
| --- | --- |
| `id` | Chave única do comando. |
| `logical_component` | Componente a que o comando pertence. |
| `description` | Texto exibido sob o comando na árvore. |
| `arguments` | Flags (`accepts`, `valued`, `optional`, `description`, `parameter`, `type`), usadas para ler os parâmetros e para montar a linha de uso. |
| `depends_on` | Verificações de que o comando depende; por padrão, uma raiz de armazenamento iniciada. |
| `interactive` | O comando controla o terminal (TUI); não aceita `--json` nem `--html`. |

## Descoberta

O `CommandLoader` procura `infobim/<componente>/plugin/command/`, importa os módulos e fica com as classes `CliCommandPort` cujo `METADATA.logical_component` é o componente pedido. Vale o que a classe declara, não a pasta. Um módulo que falha ao importar gera um aviso e fica de fora.

`2d` e `dev` são casos à parte: o comando público é um `proxy.py` que repassa para os comandos reais, guardados em outro lugar.

## Despacho

1. Os comandos de `cli` são os candidatos iniciais.
2. Se o primeiro argumento não começa com `-` e há comandos para ele (`annotate`, `project`), eles passam a ser os candidatos.
3. Cada candidato responde a `accepts(args)`.
4. Exatamente um vence. Nenhum, ou mais de um, é erro (`CliCommandArgumentException`): ambiguidade nunca é resolvida em silêncio.

Depois os parâmetros são validados e o comando roda. Um erro vira uma resposta com os comandos mais parecidos com o que foi digitado.

## Desenho

O `CommandTreeAdapter` descobre os comandos e transforma cada `METADATA` num catálogo; o `TerminalTreeAdapter` desenha a árvore (componente, linha de uso e descrição). Na linha de uso, a flag ganha `<value>` quando recebe valor, `{a|b}` quando tem mais de uma grafia e `[...]` quando é opcional.

| Comando digitado | O que a árvore mostra |
| --- | --- |
| `infobim`, `infobim --help` ou `-h` | Todos os componentes. |
| `infobim cli` | Só o componente `cli`. |
| `infobim annotate` | Só o componente `annotate`. |

Cada componente segue o mesmo padrão, com um comando base que carrega os comandos do componente e os entrega ao desenho. O comando de boas-vindas se exclui da árvore que ele mesmo imprime.

## Consequência

Um comando novo não exige mudar roteador, registro nem arquivo de ajuda: basta a classe na pasta `plugin/command/`. Como o roteamento e a ajuda leem o mesmo `METADATA`, os argumentos mostrados são os declarados pelo comando.
