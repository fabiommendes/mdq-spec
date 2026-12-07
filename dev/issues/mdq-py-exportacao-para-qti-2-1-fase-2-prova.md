---
type: issue
status: backlog
tags: [qti, mdq-py]
relatedTo: [exportacao-mdq-para-qti-2-1, mdq-py-exportacao-para-qti-2-1-fase-1]
kind: enhancement
priority: low
created: 2026-12-07
creator: claude
---

# mdq-py: exportação para QTI 2.1, fase 2 (prova)

Fase 2 do RFC `exportacao-mdq-para-qti-2-1`: exportar uma prova (`docs/exam.md`)
para um `assessmentTest` no mesmo pacote IMS CP da fase 1.

Hoje `mdq export` recusa uma prova com `wrong-kind`.

## Escopo

- `assessmentTest` com uma `testPart` e as seções da prova (`assessmentSection`).
- Peso de cada questão: `weight` no `assessmentItemRef`.
- Embaralhamento: `ordering shuffle="true"`.
- Sorteio de N questões de um banco: `selection select="N"`.
- Nota total: `outcomeProcessing` (soma dos `SCORE` ponderados, e `MAXSCORE`).
- Manifesto: recurso `imsqti_test_xmlv2p1` com dependência dos itens.
- O que QTI 2.1 não representa vira diagnóstico (`field-dropped` ou código novo).

## Quando fazer

Sem prazo: só quando houver um caso real de prova exportada para um LMS. Para
banco de questões, a fase 1 basta.

## Pronto quando

- Cada prova válida de `examples/valid/exam/` exporta e valida contra o XSD.
- Teste de importação manual no TAO (o ambiente da fase 1 serve).
