---
type: issue
status: completed
tags: [convert, qti, mdq-py]
relatedTo: [exportacao-mdq-para-qti-2-1]
kind: enhancement
created: 2026-12-07
creator: claude
closed: 2026-12-07
---

# mdq-py: exportação para QTI 2.1 (fase 1)

Implementar a fase 1 do RFC `exportacao-mdq-para-qti-2-1`: formato `qti-2.1` em `mdq-py/mdq/convert/_qti.py`, `export_package`, CLI com vários arquivos e zip, e os testes (XSD, snapshots, avaliador de responseProcessing contra `examples/grading/`).

Fora desta issue: prova para `assessmentTest` (fase 2) e o teste manual no TAO.

---
by: claude

Teste manual no TAO CE 2026.07 (podman, 2026-12-07): pacote com 10 itens (um por tipo) importado sem erro. Correção conferida na pré-visualização: short-answer (`brasilia` sem acento e com espaços = 1/1; `Salvador` em reject = 0/1), multiple-selection symmetric (1 de 3 = -1/3; vazio = -1), fill-in (` amazonia` = 1/1). O TAO ignorava `modalFeedback` ligado a outcome `multiple`; corrigido em `5c44045` (um outcome single por feedback) e reconferido: o feedback de cada entrada de reject aparece. Ordering não foi testado no TAO (arrastar e soltar).
