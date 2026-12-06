# Tutor de inglês

Um tutor com IA (Claude) que estuda com você usando **o seu próprio material**: explica gramática, treina vocabulário com revisão espaçada, monta simulados no formato da prova e lembra dos seus erros de uma sessão para outra.

## Do que você precisa

- Uma conta Claude com plano pago (Pro já basta) — https://claude.ai
- O **Claude Code** instalado no Mac. Duas opções:
  - **App Claude para desktop** (mais simples): baixe em https://claude.ai/download, entre na conta e use a aba **Code**, escolhendo esta pasta.
  - **Terminal:** `curl -fsSL https://claude.ai/install.sh | bash` e depois, dentro desta pasta, `claude`.
  - Guia oficial: https://docs.claude.com/en/docs/claude-code/setup

## Instalar (uma vez)

O tutor **não é um plugin**: ele funciona quando você abre o Claude Code **dentro da pasta do projeto**, porque é a pasta que traz as regras do tutor (`CLAUDE.md`), os comandos (`/gramatica`, `/vocab`...) e os ajudantes. Por isso, o jeito certo é baixar a pasta inteira:

1. No Terminal: `git clone https://github.com/isaacgomes98-2/tutor-ingles.git` (o GitHub pede o seu login; o repositório é privado e o convite chega por e-mail).
2. Entre na pasta: `cd tutor-ingles`.
3. Abra o Claude Code nela: `claude` (ou, no app Claude, escolha esta pasta na aba **Code**).
4. Para atualizar o tutor depois: `git pull` dentro da pasta. **Seus materiais e seu progresso não são apagados**: `material/`, `base/` e `progresso/` ficam só no seu computador e nunca vão para o GitHub.

## Primeira vez: só três coisas, o resto o tutor faz

1. **Coloque os seus arquivos de estudo** na pasta **`material/`**: PDFs, Word, prints, edital ou ementa, provas antigas. Pode ser tudo de uma vez, com subpastas, sem renomear.
2. **Se alguém te mandou um arquivo de progresso** (`progresso-AAAA-MM-DD.zip`), coloque-o **na pasta do projeto** (ao lado do `README.md`). Não precisa abrir.
3. Abra o Claude Code nessa pasta e escreva **"oi"**.

O tutor confere o que falta e faz sozinho: recupera o seu progresso do zip, lê o material novo (**na primeira vez leva alguns minutos, e mais se houver muitos arquivos**), e te diz quantos dias faltam para a prova e o que estudar primeiro. Se você ainda não tem perfil, ele começa pelo `/comecar`, com perguntas sobre a prova e um diagnóstico rápido.

Se ele pedir permissão para alguma ação, pode aceitar as que envolvem ler arquivos, descompactar o progresso e salvar nas pastas `base/` e `progresso/`. Conte para quem te passou o tutor **o que foi pedido**, para ajustarmos.

**Com pressa?** Diga "estou com pressa, minha prova é amanhã" e o tutor encurta a conversa e vai direto ao que cai.

## Se algo não for lido

- **PDF grande (mais de 20 páginas):** se o tutor avisar que não conseguiu ler por páginas, instale o leitor de PDF uma vez: `brew install poppler` (precisa do Homebrew: https://brew.sh) e rode `/indexar` de novo.
- **Arquivo Word que é só imagem:** o tutor avisa que não leu. Reenvie como PDF ou foto.
- **Links e vídeos** (da ementa, por exemplo): o tutor não assiste a vídeos. Se o vídeo tiver transcrição, ele lê; se não, cole a transcrição num arquivo Word dentro de `material/` e rode `/indexar`. Para abrir um link, ele mostra o que vai abrir e pede a sua permissão.
- **Seus arquivos nunca são alterados nem apagados pelo tutor.**

## No dia a dia

Abra o Claude Code na pasta e diga oi — o tutor lembra de onde parou e sugere o que estudar. Ou use um comando:

| Digite | Para |
|---|---|
| `/gramatica` | aula curta + exercícios (ex.: `/gramatica present perfect`) |
| `/vocab` | revisar as palavras do dia (`/vocab novas` para aprender novas) |
| `/simulado` | questões no formato da prova, com nota (`/simulado mini` para 10 questões) |
| `/revisao` | treinar os erros que mais se repetem |
| `/indexar` | depois de colocar arquivo novo em `material/` |

Você também pode só conversar: "corrige esse parágrafo", "não entendi a página 12 da apostila", "me explica a diferença entre since e for", "fala comigo em inglês agora".

## Onde fica cada coisa

| Pasta | O que tem |
|---|---|
| `material/` | seus arquivos originais (o tutor só lê, nunca altera) |
| `base/` | o índice que o tutor monta do seu material |
| `progresso/` | seu perfil, vocabulário, erros, histórico e simulados — abra quando quiser |

Tudo fica só no seu computador.

## Se algo parecer estranho

Esta é uma versão nova, e algumas coisas mudaram em relação ao que você pode ter visto:

- **O simulado agora grava o gabarito em um arquivo separado** (`progresso/simulados/AAAA-MM-DD-gabarito.md`), para você não ver as respostas sem querer. Não abra esse arquivo antes de responder o simulado.
- O tutor fala sem termos técnicos, e propõe um **modo rápido** se você disser que está com pressa.
- Se alguma resposta ou comando parecer estranho, ou se o tutor falhar em ler um arquivo, **me avise** com uma frase sobre o que você pediu e o que apareceu. Isso ajuda a corrigir.

## Dicas

- Sessões curtas e frequentes rendem mais: 20–30 min por dia, começando pelo `/vocab` quando houver revisão.
- Para economizar o limite do plano, use o modelo **Sonnet** no dia a dia (`/model sonnet`, no começo da conversa). A leitura do material e os simulados já usam Sonnet automaticamente. Use o **Opus** só se quiser uma explicação mais detalhada de um texto seu.
- **Faça uma cópia do seu progresso** de vez em quando (a pasta `progresso/`), porque ela fica só no seu computador.
- Quando terminar, diga "vou parar por hoje" — o tutor registra o que foi feito e o que fazer na próxima.
