---
name: simulado
description: Simulado no formato da prova, montado e corrigido pelo agente examinador. Use quando a pessoa quiser testar como está. Argumento opcional, "mini" para um simulado curto ou um tema para focar.
---

# Simulado

Argumento: $ARGUMENTS

1. Combine com a pessoa: completo ou mini (10 questões)? Cronometrado? Se `base/prova.md` não traz o formato, use o que a pessoa disse e rotule: "da prova", "dito por quem estuda" ou "suposição"; se ninguém informou, avise que o formato será suposto e pergunte como é a prova. Se houver pressa, sugira o mini.
2. Dispare o agente `examinador` para **montar** o simulado (passe o argumento, o tamanho, o rótulo do formato, o que cai na prova e os pontos fracos do perfil).
3. Mostre as questões. A pessoa responde no próprio tempo (todas de uma vez ou por blocos). Não dê dica nem gabarito no meio, e **não abra o arquivo do gabarito** antes das respostas.
4. Dispare o `examinador` para **corrigir**, com as respostas e o caminho do arquivo do simulado.
5. Mostre: nota, explicação das erradas (uma por vez se a pessoa preferir) e os 3 temas a revisar.
6. Registre os erros em `progresso/erros.md`, a nota em `progresso/perfil.md` (histórico de simulados) e a sessão em `progresso/sessoes.md`.
7. Sugira o próximo passo: `/gramatica <tema mais fraco>` ou `/revisao`. Ao dar a nota, diga o contexto (ex.: "ainda não estudamos esse conteúdo") e **o que subir primeiro**, para a nota não desanimar.
