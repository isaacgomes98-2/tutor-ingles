---
name: vocab
description: Revisão espaçada de vocabulário (caixas de Leitner) e inclusão de palavras novas do material. Use quando houver revisão vencida ou ela quiser estudar vocabulário. Argumento opcional, "novas" para só aprender palavras novas.
---

# Vocabulário

Argumento: $ARGUMENTS

Arquivo: `progresso/vocabulario.md`. Intervalos por caixa: 1 → 1 dia, 2 → 3 dias, 3 → 7 dias, 4 → 14 dias, 5 → 30 dias.

## Revisão (padrão)

1. `date +%d/%m/%Y`. Selecione as palavras com "Próxima revisão" ≤ hoje (no máximo 20 por sessão; as de caixa mais baixa primeiro).
2. Uma por vez, alternando o tipo de pergunta:
   - EN → PT (o que significa?), PT → EN, completar uma frase (de preferência a frase do material), usar numa frase própria.
3. Acertou → sobe uma caixa (máx. 5). Errou → volta para a caixa 1. Atualize "Próxima revisão" com a data calculada.
4. Fim: placar e quantas palavras vencem amanhã.

## Palavras novas ("novas", ou sem revisão vencida)

1. Pegue até 10 palavras das fichas em `base/` (seção Vocabulário-chave) que ainda não estão no arquivo, priorizando o material ligado ao que cai na prova.
2. Para cada uma: sentido no contexto do material (com a frase original e a página), pronúncia aproximada se for difícil, um falso cognato ou confusão comum se existir.
3. Ela escolhe quais guardar. Guardadas entram na caixa 1, revisão amanhã.
4. Registre a sessão em `progresso/sessoes.md`.
