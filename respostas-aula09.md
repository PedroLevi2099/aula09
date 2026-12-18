# Respostas — Aula 09

## Observações

- **Passo 1:** com `line-height: 1` as linhas ficaram coladas e com `2` ficaram muito separadas. O `1.6` ficou melhor. Com uma fonte que não existe, o texto usou outra fonte.
- **Passo 2:** a abreviação `font` tirou o negrito e o itálico.
- **Passo 3:** só a primeira linha do resumo ficou com recuo. O `text-align` não muda a posição da caixa.
- **Passo 4:** a identificação ficou em maiúsculas, mas o HTML continua igual. Espaçamento de `.5em` dificultou a leitura.
- **Passo 5:** `pre-wrap` mantém os espaços e as quebras do código.
- **Passo 6:** com `overflow-wrap: anywhere` o código quebrou dentro da caixa.
- **Passo 7:** as três declarações precisam ficar juntas para as reticências aparecerem.
- **Passo 8:** `inline` ignora largura e altura, `block` usa uma linha para cada caixa, `inline-block` respeita as dimensões e deixa as caixas lado a lado.
- **Passo 9:** `display: none` tira a peça B e a C ocupa o lugar. `visibility: hidden` esconde a B, mas o espaço continua.
- **Passos 10 e 11:** as sombras mudam a aparência, mas não mudam o espaço que as caixas ocupam.

## Desafios

1. **Hierarquia:** usei só `font-weight: 700` em `.metadados`. Não precisei reescrever o `font` porque `font-weight` muda só o peso.
2. **Etiqueta:** usei `text-transform: uppercase` e `letter-spacing: .05em` só em `.selo`.
3. **Cartão em destaque:** usei `.atividade:first-of-type` com uma sombra um pouco mais forte, mas discreta.
4. **Decisão:** o título curto usa reticências porque é só uma amostra e o texto completo está no `details`. O código longo usa quebra porque precisa ser lido inteiro.

## Perguntas

**1. O que o `.resumo` herda?**
Herda do `body`: `font-family: Arial, Helvetica, sans-serif`, `font-size: 1rem` e `line-height: 1.6`. Como o `line-height` não tem unidade, cada elemento calcula a altura da linha com o próprio tamanho de fonte. Em `.apresentacao`, que é maior (`1.125rem`), a altura da linha também fica maior.

**2. Por que a abreviação `font` pode remover o itálico?**
Porque ela volta ao valor inicial tudo o que não foi escrito nela. Como não coloquei estilo nem peso, o itálico e o negrito sumiram.

**3. Diferença entre `white-space`, `overflow-wrap` e `text-overflow`:**
- `white-space` controla espaços e quebras de linha. Usei `pre-wrap` em `.mensagem-pre`.
- `overflow-wrap` permite quebrar sequências longas. Usei `anywhere` em `.codigo-longo`.
- `text-overflow` mostra as reticências quando o texto é cortado. Usei `ellipsis` em `.titulo-curto`.

**4. Diferença entre `inline`, `block`, `inline-block` e entre `none` e `hidden`:**
No `inline` a largura e a altura não funcionam. No `block` funcionam e cada amostra fica em uma linha. No `inline-block` funcionam e as caixas podem ficar lado a lado.
Com `display: none` a caixa some e não ocupa espaço. Com `visibility: hidden` ela fica invisível, mas o espaço continua reservado.

**5. Minha sombra de cartão:**
`box-shadow: 0 4px 12px 0 rgb(23 40 59 / 18%)`
- Deslocamento horizontal: 0
- Deslocamento vertical: 4px
- Desfoque: 12px
- Propagação: 0
- Cor: azul escuro com 18% de opacidade

Ela não substitui a margem porque não empurra os outros elementos, e não substitui o foco do teclado porque quem mostra o foco é o `outline`.
