---
name: vocab
description: Revisão espaçada de vocabulário (caixas de Leitner) e inclusão de palavras novas do material. Use quando houver revisão vencida ou a pessoa quiser estudar vocabulário. Argumento opcional, "novas" para só aprender palavras novas.
---

# Vocabulário

Argumento: $ARGUMENTS

Arquivo: `progresso/vocabulario.md`. Intervalos por caixa: 1 → 1 dia, 2 → 3 dias, 3 → 7 dias, 4 → 14 dias, 5 → 30 dias.

## Revisão (padrão)

1. `date +%d/%m/%Y`. Selecione as palavras com "Próxima revisão" ≤ hoje (no máximo 20 por sessão; as de caixa mais baixa primeiro).
2. Uma por vez, alternando o tipo de pergunta:
   - EN → PT (o que significa?), PT → EN, completar uma frase (de preferência a frase do material), usar numa frase própria.
3. Acertou → sobe uma caixa (máx. 5). Errou → volta para a caixa 1. Atualize "Próxima revisão" com a data calculada com `date -v+Nd +%d/%m/%Y` (N = 1, 3, 7, 14 ou 30), não de cabeça.
   - **Resposta quase certa:** sinônimo válido ou singular/plural aceitável = acerto, com aviso. Palavra diferente ou forma errada da palavra do cartão (ex.: "package" por "packaging") = erro, explicando a diferença. Grafia errada de termo certo = erro leve: não sobe a caixa, mas explique que o sentido estava certo.
4. Fim: placar e quantas palavras vencem amanhã, **contadas lendo o arquivo** agora.

## Palavras novas ("novas", ou sem revisão vencida)

1. Pegue até 10 palavras das fichas em `base/` (seção Vocabulário-chave) que ainda não estão no arquivo, **priorizando o que cai na prova** (veja "O que cai" em `progresso/perfil.md`). Rotule cada palavra com a unidade e com "cai na prova de DD/MM" ou "só na prova de DD/MM"; se for de unidade que não cai na prova mais próxima, diga isso antes da escolha.
2. Para cada uma: sentido no contexto do material (com a frase original e a página; se a frase for sua, diga "frase minha"), pronúncia aproximada se for difícil, um falso cognato ou confusão comum se existir.
3. A pessoa escolhe quais guardar. **Se a escolha vier ambígua (ex.: "57"), confirme a lista antes de gravar.** Guardadas entram na caixa 1, revisão amanhã. Para não juntar tudo num dia só, se já houver mais de 15 palavras vencendo no mesmo dia, espalhe as novas pelos dias seguintes.
   - Colunas do arquivo: se a tabela tiver "Unidade" e "Obs.", preencha; senão, escreva a unidade e a observação (ex.: "errou no simulado") no fim da coluna "Fonte", e deixe a coluna "Palavra/expressão" só com a palavra.
4. Registre a sessão em `progresso/sessoes.md`.
