# Tutor de inglês

Um tutor com IA (Claude) que estuda com você usando **o seu próprio material**: explica gramática, treina vocabulário com revisão espaçada, monta simulados no formato da prova e lembra dos seus erros de uma sessão para outra.

## Do que você precisa

- Uma conta Claude com plano pago (Pro já basta) — https://claude.ai
- O **Claude Code** instalado no Mac. Duas opções:
  - **App Claude para desktop** (mais simples): baixe em https://claude.ai/download, entre na conta e use a aba **Code**, escolhendo esta pasta.
  - **Terminal:** `curl -fsSL https://claude.ai/install.sh | bash` e depois, dentro desta pasta, `claude`.
  - Guia oficial: https://docs.claude.com/en/docs/claude-code/setup

## Primeira vez (10 minutos)

1. Coloque esta pasta onde quiser (ex.: `Documentos/tutor-ingles`).
2. Copie todos os seus arquivos de estudo para a pasta **`material/`** (PDF, Word, prints — pode usar subpastas). Se tiver o **edital/programa da prova** ou **provas antigas**, coloque também.
3. Abra o Claude Code nesta pasta.
4. Digite **`/comecar`**. O tutor vai ler o material (leva alguns minutos na primeira vez), fazer umas perguntas sobre a prova e um diagnóstico rápido, e propor um plano até a data da prova.

Se ele pedir permissão para alguma ação, pode aceitar as que envolvem ler arquivos e salvar nas pastas `base/` e `progresso/`.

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

## Dicas

- Sessões curtas e frequentes rendem mais: 20–30 min por dia, começando pelo `/vocab` quando houver revisão.
- Para economizar o limite do plano, use o modelo **Sonnet** no dia a dia (`/model sonnet`) e deixe o **Opus** para corrigir textos longos e simulados.
- Quando terminar, diga "vou parar por hoje" — o tutor registra o que foi feito e o que fazer na próxima.
