---
name: indexar
description: Indexa arquivos novos ou alterados da pasta material/ na base de conhecimento (base/). Use quando a aluna adicionar material ou quando o índice estiver desatualizado.
---

# Indexar

1. `ls material/`. Se estiver vazia, explique onde colocar os arquivos (pasta `material/` do projeto) e pare.
2. Dispare o agente `bibliotecario` pedindo para indexar o que é novo ou mudou.
3. Ao receber o retorno, conte para a aluna em poucas linhas e **em linguagem simples** (sem "hash", "textutil" ou "ficha"): o que foi lido, o que ficou de fora e por quê, e se apareceu informação sobre o formato da prova. Para cada arquivo que não deu para ler (Word que é só imagem, PDF grande sem leitor), diga qual é e o que fazer: reenviar como PDF ou foto, ou, para PDF grande, instalar o poppler (`brew install poppler`; veja o README). Se a ementa citar links ou vídeos, diga que foram só listados, e que ela pode colar a transcrição num arquivo em `material/`.
4. Se apareceu `base/prova.md` novo ou alterado e já existe `progresso/perfil.md`, mostre a diferença e pergunte se ajusta o plano.
