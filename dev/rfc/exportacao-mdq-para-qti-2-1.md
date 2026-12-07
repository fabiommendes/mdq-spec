---
type: rfc
status: accepted
tags: [convert, qti, mdq-py]
created: 2026-12-07
decided: 2026-12-07
creator: claude
---

# Exportação MDQ para QTI 2.1

## Problema

Plataformas de avaliação que não são o Moodle (TAO, Inspera, Onyx, Canvas New
Quizzes, entre outras) importam questões em QTI. Hoje a mdq-py exporta só para
Aiken, GIFT e Moodle XML. Quem escreve em MDQ e usa uma dessas plataformas
precisa redigitar as questões.

## Escopo

- Exportação MDQ → QTI 2.1, só na mdq-py. Sem importação.
- Fase 1: questões avulsas e conjuntos de questões, num pacote IMS Content
  Package (zip), e o XML de um item solto.
- Fase 2 (outro RFC ou issue): prova (`exam.md`) para `assessmentTest`, com
  seções, pesos, embaralhamento e sorteio de questões de banco.
- Fora de escopo: QTI 1.2 e 3.0, port para a mdq-js, extensões de fornecedor
  (namespaces proprietários do Canvas, Inspera etc.).

A importação de QTI é possível para itens simples, mas não é o objetivo
agora. A arquitetura não deve impedi-la.

## Arquitetura

- `convert._base.ConversionBase` passa a declarar as capacidades:
  `imports: ClassVar[bool]` e `exports: ClassVar[bool]`. `parse` e `to_mdq`
  deixam de ser abstratos e levantam `NotImplementedError` por padrão.
- `FORMATS` se divide em `IMPORT_FORMATS` e `EXPORT_FORMATS`. `FORMATS` fica
  como a união, para não quebrar quem já o usa. A CLI (`mdq import`,
  `mdq export`) usa a lista certa em cada comando e na mensagem de ajuda.
- Novo módulo `mdq-py/mdq/convert/_qti.py`, com o formato `qti-2.1`. O nome
  tem a versão porque outras versões podem vir depois. `qti` é alias de
  `qti-2.1` enquanto só houver uma versão.
- `export_question(q, format="qti-2.1")` devolve o XML de um
  `assessmentItem` (str), como os outros formatos.
- Nova função pública `export_package(questions, format="qti-2.1") -> bytes`
  (e a variante `dump_package`, que devolve `Converted[bytes]`): o zip com
  `imsmanifest.xml`, um arquivo por item e os recursos (imagens locais,
  anexos). Só formatos com pacote a aceitam; os outros levantam
  `ValueError`.
- CLI: `mdq export q1.mdq.md q2.mdq.md -o banco.zip --format qti-2.1`.
  Com `-o *.zip`, o formato é inferido enquanto `qti-2.1` for o único formato
  com pacote. Sem `-o`, uma questão gera o XML do item em stdout; várias
  questões sem `-o` são erro (um zip não vai para o terminal).

## Texto: Markdown → XHTML

O `itemBody` do QTI aceita um subconjunto do XHTML, em XML bem formado. O
Moodle XML aceita Markdown direto; o QTI não.

- O Markdown é renderizado com o markdown-it (já é dependência) e o HTML
  resultante é reescrito como XML no namespace do QTI 2.1 por um conversor
  baseado em `html.parser` da stdlib. Nenhuma dependência nova em tempo de
  execução.
- Um elemento ou atributo fora do modelo de conteúdo do QTI 2.1 (ex.
  `<details>`, `<iframe>`, `style`) é removido, mantendo o texto, com o
  warning `html-dropped`.
- Blocos de código viram `<pre><code>` sem destaque de sintaxe. A linguagem
  vai em `class="language-xxx"`.
- O MDQ não tem sintaxe de matemática; `$...$` segue como texto.
- Imagem com caminho local entra no pacote e o `src` é reescrito. Imagem com
  URL fica como está. Imagem local em `export_question` (sem pacote) gera
  o warning `resource-not-packaged`.
- Anexos (`attachments`) entram no pacote e viram links (`<a href>`) numa
  lista no fim do `itemBody`.

## Correção (`responseProcessing`)

- Item sem feedback cuja correção é um template padrão (`match_correct`,
  `map_response`): usa `template="..."`. Plataformas que só leem templates
  entendem esses itens.
- Nos outros casos: `responseProcessing` explícito, com as expressões
  padrão do QTI 2.1 (`mapResponse`, `match`, `stringMatch`, `equal`,
  `patternMatch`, `sum`, `responseCondition`). É assim que o feedback por
  alternativa e as estratégias `partial`, `symmetric` e `no-mistakes` ficam
  exatos.
- `SCORE` vai de `0` (ou negativo em `symmetric`) a `MAXSCORE`.
  `MAXSCORE` é o `weight` da questão.
- `grading: inherit` é resolvido como `symmetric`, o padrão fora de prova
  (ver `types.GradedQuestionType`). `shuffle: inherit` vira
  `shuffle="false"`.

## Mapeamento por tipo

| MDQ                  | QTI 2.1                                                      | Exato?  | O que se perde                                          |
| -------------------- | ------------------------------------------------------------ | ------- | ------------------------------------------------------- |
| `multiple-choice`    | `choiceInteraction` `maxChoices=1`, `mapping`                | sim     | nada                                                    |
| `multiple-selection` | `choiceInteraction` `maxChoices=0`                           | sim     | nada (rp explícito para `partial` e `symmetric`)        |
| `true-false`         | `matchInteraction`, afirmações × {V, F}                      | sim     | apresentação em grade, não em lista                     |
| `numeric`            | `textEntryInteraction` `float` ou `integer`                  | quase   | `unit` (vira texto ao lado da caixa), `decimal_places`  |
| `short-answer`       | `textEntryInteraction` `string`                              | não     | `diacritics: fold`, regex não traduzível, normalizações |
| `fill-in`            | `textEntryInteraction` e `inlineChoiceInteraction` no texto  | por tipo | o mesmo dos tipos acima, por lacuna                    |
| `ordering`           | `orderInteraction`                                           | parcial | indentação (Parsons), `reject`                          |
| `essay`              | `extendedTextInteraction`, correção manual                   | sim     | `highlight`                                             |
| `upload`             | `uploadInteraction`                                          | parcial | `max_files > 1`, `max_size`                             |
| `code`               | `extendedTextInteraction` `format="preformatted"`            | não     | testes automáticos; `template` vira `placeholderText`   |

Detalhes:

- `multiple-selection` e `true-false`: o número de acertos de
  `partial` e `symmetric` é linear nas marcações, então cabe em
  `sum(mapResponse, baseValue)`. `no-mistakes` usa uma condição a mais.
- `numeric`: a tolerância usa `<equal toleranceMode="absolute|relative">`.
  `domain: integer` declara `baseType="integer"`. O QTI aceita só ponto como
  separador decimal; resposta com vírgula é errada lá (warning
  `decimal-separator`). `unit` aparece como texto depois da caixa
  (`unit-not-graded`).
- `short-answer`: literal exato vira `stringMatch`; `case: insensitive` usa
  `caseSensitive="false"`. Regex vira `patternMatch` quando a tradução para a
  sintaxe do XML Schema é segura; senão `regex-dropped`. `diacritics: fold`
  não tem equivalente (`diacritics-not-folded`, como no Moodle). Sem nenhum
  `accept` traduzível: erro `no-accept`.
- `ordering`: `extra` usa `minChoices`/`maxChoices` do `orderInteraction`.
  Várias ordens em `accept` viram uma condição por ordem no rp. Indentação
  diferente de `fixed` gera `indentation-lost`.
- `essay`, `code`, `upload`: `answer_key` e a rubrica vão num `rubricBlock
  view="scorer"`. Os testes de `code` geram `automation-dropped`.
- Feedback: o feedback por alternativa e `incorrect_feedback` viram
  `modalFeedback` ligados ao outcome `FEEDBACK`. `comment` (nota do autor) é
  descartado com info `metadata-dropped`.
- `id` vira o `identifier` do item. Um id que não é NCName (ex. começa com
  dígito) ganha o prefixo `q-`. `title` vira o atributo `title`; sem
  título, usa o `id`.
- `locale` vira `xml:lang`. `tags` e `author` vão para os metadados LOM do
  manifesto quando há pacote; senão `metadata-dropped`.

## Testes

- Corpus: cada exemplo válido de `examples/` exporta sem erro, ou com o
  erro esperado (ex. `no-accept`).
- Validação contra os XSDs oficiais do QTI 2.1 e do IMS CP 1.1, com `lxml`
  só como dependência de teste. Os XSDs ficam em `mdq-py/tests/`, se a
  licença da 1EdTech permitir redistribuir; senão o teste baixa e guarda em
  cache.
- Snapshots dos itens gerados, como em `test_convert_snapshots.py`.
- Correção: para cada exemplo de `examples/grading/`, um avaliador mínimo de
  `responseProcessing` (só as expressões que o exportador emite) compara o
  `SCORE` com o da mdq-py. É o que garante que a coluna "Exato?" é verdade.
- Teste manual de importação no TAO (tem imagem Docker) antes de fechar a
  fase 1.

## Questões abertas

- Canvas New Quizzes: confirmar quais partes do rp ele lê. Se só ler
  `correctResponse`, `partial` e `symmetric` viram tudo-ou-nada lá. Não
  muda o design, só a documentação.

---
by: claude

Desvios da implementação (fase 1, `210b669`..`bb2a735`):

- Tolerância numérica: intervalo exato com `gte`/`lte` em vez de `<equal toleranceMode>`. O `equal` subtrai floats e erra casos do corpus (3.14 vs 3.24 com tolerância 0.1).
- Sem `decimal-separator`: a spec de numeric já rejeita vírgula.
- Literais de short-answer saem como `patternMatch`, nunca `stringMatch`: o MDQ sempre apara as pontas, então `stringMatch` nunca é exato.
- `[^id]` dentro de `<a>`, `<code>`, `<pre>` etc.: erro `blank-marker-mismatch`.
- Pacote: erro em uma questão falha o pacote inteiro. Arquivo fora de `base_dir` não entra (`resource-missing`).
- Código dividido em `_qti.py`, `_qti_xhtml.py`, `_qti_parts.py`, `_qti_answers.py`, `_qti_literal.py`, `_qti_regex.py`, `_qti_fill_in.py`, `_qti_ordering.py`, `_qti_manual.py`, `_qti_package.py`.
- Divergência spec x modelo em fill-in `partial` registrada na issue própria; o QTI segue o modelo.
