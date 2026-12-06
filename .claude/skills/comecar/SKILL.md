---
name: comecar
description: Primeira sessão do tutor de inglês. Monta o perfil da aluna (prova, data, nível, pontos fracos), cria os arquivos de progresso e propõe um plano até a prova. Use quando progresso/perfil.md não existe ou quando ela pedir para recomeçar o plano.
---

# Começar

1. Se `progresso/perfil.md` já existe, mostre o resumo e pergunte se ela quer refazer. Não sobrescreva sem ok.
2. Copie os modelos: `modelos/perfil.md`, `modelos/vocabulario.md`, `modelos/erros.md`, `modelos/sessoes.md` → `progresso/` (só os que não existem). Crie `progresso/simulados/`.
3. Se `material/` tem arquivos e `base/indice.md` não existe, rode o agente `bibliotecario` antes de seguir (avise que pode levar alguns minutos).
4. Entrevista curta — **uma pergunta por vez**, em português:
   - Que prova é? (instituição, curso, objetivo — ex.: proficiência para mestrado, prova da disciplina)
   - Quando é? (data; se houver outra prova ou data final, anote também em "Outras datas")
   - **O que cai na prova?** (quais unidades, temas ou capítulos). Se `base/prova.md` ou a ementa em `base/` listar, mostre e peça para confirmar. **Pergunte isto antes do diagnóstico**, para o diagnóstico usar o que cai.
   - Como é a prova, se ela souber? (leitura/interpretação, gramática, tradução, escrita, oral; pode dicionário?) Se `base/prova.md` existir, mostre o que o material diz e peça só para confirmar. Rotule a fonte: "da prova" (prova antiga ou edital), "dito pela aluna" ou "suposição".
   - Quanto tempo por dia/semana ela consegue estudar?
   - Como ela se sente no inglês: o que é fácil, o que trava?
   - **Modo pressa:** se a prova é amanhã ou em poucos dias, ou ela disse que está com pressa, faça só as perguntas essenciais (prova, data, o que cai, tempo) e deixe "como se sente" para depois.
5. Diagnóstico rápido: 8 a 10 questões curtas (4 a 5 no modo pressa) misturando os temas que caem na prova (use o material quando houver). Corrija na hora, uma por vez. Registre os erros em `progresso/erros.md` conforme as regras do CLAUDE.md, **inclusive padrões de formato de resposta** (ex.: true/false sem corrigir a frase falsa).
6. Preencha `progresso/perfil.md` com as respostas e o diagnóstico (nível estimado + 3 pontos fracos, cada um com a evidência). **Já grave uma entrada provisória em `progresso/sessoes.md`** (data, o que fez, placar), para a sessão não se perder se ela sair antes do plano.
7. Proponha um plano **em blocos que caibam no prazo**: por semana se faltam semanas, por dia se faltam poucos dias, por bloco de horas se a prova é amanhã. Priorize: (a) o que cai na prova, (b) os pontos fracos, (c) revisão espaçada de vocabulário. Grave no perfil **só depois de ela concordar**; se ela não concordou, marque como "proposto".
8. Complete a entrada da sessão em `progresso/sessoes.md` (o que foi acordado e o próximo passo).
