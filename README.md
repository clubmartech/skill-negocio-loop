# negocio-loop

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Camada de IA**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Protocolo do loop que aprende sobre o negócio sem virar diário: releia o trabalho (não a conversa), separe em quatro baldes, aplique três testes (durável, não-derivável, acionável), promova fato com data e fonte só na 2ª ocorrência, corrija o que a evidência contradisse e PROPONHA mudança em skill ou regra sem aplicar. Memória do negócio, não do usuário.

**Quando usar.** Use para "roda o loop", "atualiza o contexto do negócio", "o que você aprendeu sobre o negócio", "consolida o que mudou", "revisa as propostas", "isso virou decisão", ou ao fim de sessão relevante.

**Quando não usar.** NÃO use para como o usuário trabalha (memória pessoal) nem para criar skill (`skills-e-agentes`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Rode ao fim de um ciclo de trabalho (semana, campanha, lançamento), com acesso ao que foi produzido.
2. Peça para reler o trabalho, não o diário de conversa, e propor só mudanças com evidência.
3. Revise cada proposta: o loop propõe, quem decide é o responsável pelo negócio.

## Exemplo

**Pedido ao agente:**

> Fechamos a campanha de dia das mães da loja de cosméticos. Rode o loop de negócio e diga o que o contexto deve aprender.

**O que você recebe:**

Relato de 5 linhas (o que rodou, o que mudou, o que falhou, o que aprendeu, o que propõe). Duas propostas de atualização do contexto, cada uma com trecho antigo, trecho novo e a evidência que a sustenta; uma skill em prova sinalizada para firmar ou aposentar, e o que ficou de fora por falta de evidência.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `operacao.registro_negocio` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.sinais` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.propostas` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.validador_skills` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-negocio-loop
cd skill-negocio-loop
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `negocio-loop` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`engenharia-de-loop`](https://github.com/clubmartech/skill-engenharia-de-loop)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`organizacao-do-acervo`](https://github.com/clubmartech/skill-organizacao-do-acervo)
- [`reavaliacao-da-restricao`](https://github.com/clubmartech/skill-reavaliacao-da-restricao)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`skills-e-agentes`](https://github.com/clubmartech/skill-skills-e-agentes)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
