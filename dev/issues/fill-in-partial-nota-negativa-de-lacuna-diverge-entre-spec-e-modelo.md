---
type: issue
status: backlog
tags: [spec, fill-in, mdq-py]
kind: defect
created: 2026-12-07
creator: claude
---

# fill-in partial: nota negativa de lacuna diverge entre spec e modelo

`docs/question-types/fill-in.md` (Grading, **partial**): a média das notas das lacunas, com cada nota negativa tomada como 0. O modelo (`mdq-py/mdq/models/_fill_in.py`, `case "partial"`) faz `max(0.0, mean)`: zera só a média.

Exemplo: lacuna `a` certa (1) e lacuna de escolha `b` marcada numa alternativa com nota -0.5. Modelo: 0.25. Spec: 0.5.

Achado na exportação QTI (`2c6f67b`), que segue o modelo. Decidir qual lado está errado (comitê de spec), corrigir o outro, a mdq-js e o QTI juntos, e acrescentar um exemplo em `examples/grading/`.
