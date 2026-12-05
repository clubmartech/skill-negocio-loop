# Contexto do projeto — o registro do negócio e o loop

A `SKILL.md` traz o método (cinco passos, quatro baldes, três testes). Aqui ficam os campos de contexto e o
**mínimo** para o loop funcionar em qualquer projeto. Os nomes de arquivo são sugestões; registre os seus nos
campos. O objetivo é uma memória de negócio **pequena, verdadeira e crescente em qualidade**, não um diário.
O modo de falha a evitar é único: **inventar aprendizado para justificar a rodada.** Rodada que não achou nada é
resultado válido e o mais comum. Se o projeto tem uma regra própria sobre o loop (`operacao.regras_do_projeto`), ela vence esta skill.

## Campos do contexto

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `operacao.registro_negocio` | onde moram os fatos do negócio (o loop escreve aqui) | o próprio `CONTEXTO-DO-PROJETO.md` (projeto pequeno) ou a pasta `contexto/` | sim |
| `operacao.sinais` | arquivo de candidatos aguardando 2ª ocorrência | `negocio/_sinais.jsonl` | sim |
| `operacao.propostas` | pasta de propostas (e de patches) aguardando o usuário | `negocio/_propostas/` | sim |
| `operacao.validador_skills` | comando que valida caminhos citados, estado das skills e revisões vencidas | `python3 scripts/catalogo.py --validar` | não |
| `operacao.aprovacao` | quem decide o que é proposto | responsável de operações | sim |
| `operacao.regras_do_projeto` | regra do projeto sobre o loop | `docs/loop-de-aprendizado.md` | recomendado |

## Estrutura mínima do registro do negócio

```
<registro-do-negocio>/            ← o loop ESCREVE aqui (fatos, com data e fonte)
├── organizacao.md · estado-atual.md · metas-e-metricas.md
├── produtos/<slug>.md · publicos/<slug>.md · integracoes/<slug>.md
├── decisoes.md                   ← o loop NÃO escreve: só propõe a entrada
└── marca/ · vozes/               ← o loop NÃO escreve: identidade é decisão de marca
<negocio>/                        ← sinais e propostas
├── _sinais.jsonl                 ← candidatos aguardando 2ª ocorrência
└── _propostas/                   ← mudanças sugeridas, aguardando o usuário
NUNCA escreve: regras · skills · agentes · identidade visual · configuração do sistema de documentação
              · estado das skills (firmar ou aposentar skill é decisão do usuário)
Memória pessoal do usuário (escopo do usuário no assistente)   ← NUNCA toca
```

Um projeto pequeno pode começar só com o `CONTEXTO-DO-PROJETO.md` como registro (campos `marca.*`, `oferta.*`,
`publico.*`, `dados.*`) e criar a pasta quando passar de uma página.

### Regra de escrita nos fatos (se o registro tem frontmatter e histórico)

1. Edite o corpo (fato com data e fonte).
2. Atualize `validado_em:` para a data de hoje (AAAA-MM-DD).
3. Acrescente **no topo** da tabela `## Histórico` a linha `| AAAA-MM-DD | <o que mudou, em uma frase> | <papel> |` — a primeira data da tabela tem de bater com `validado_em`.
4. Rode o validador do registro (se houver) e corrija até zerar erro.
5. `[PENDENTE: …]` é lacuna igual a `[a confirmar]`: preenche só com fonte.

## Passo 1 — o que varrer

```bash
<operacao.validador_skills>                                  # SEMPRE, se existir
tail -5 <operacao.sinais> 2>/dev/null                        # o que já é candidato
ls -t <operacao.propostas> 2>/dev/null | head -5             # propostas pendentes
git -C . log --oneline -15 2>/dev/null                       # se houver git no escopo
```

O validador roda **em toda rodada**, não quando você desconfia: é a única parte do loop que não depende de
lembrar. Ele acusa caminho citado que não existe, skill sem estado declarado e **revisão de skill em prova
vencida** — esta última vira proposta no passo 5.

## Passo 2 — os quatro baldes, com exemplos neutros

| Balde | Exemplo |
| --- | --- |
| **Fato de negócio** | "o preço do plano básico é X", "o canal Y foi desativado", "o registro DMARC do domínio estava duplicado" |
| **Decisão** | "decidimos não implantar CRM este trimestre" → proposta para `decisoes.md` |
| **Contradição** | o acervo ou a medição derrubou algo que está escrito no registro |
| **É do usuário, não do negócio** | "prefiro ver amostra antes do lote" → diga que é memória pessoal e **não registre aqui** |

## Passo 3 — os três testes

**Durável** (vale no mês que vem?) · **Não-derivável** (não está no escopo do produto, no índice do acervo, no site,
no relatório de busca?) · **Acionável** (muda o que uma skill faria, ou uma decisão?). O teste 2 elimina a maioria:
quando o fato **existe** no acervo, o que entra no registro é o **ponteiro e a leitura**, nunca a cópia.

## Passo 4 — candidato (formato)

```bash
printf '%s\n' "$(python3 - <<'PY'
import json, datetime
print(json.dumps({
  "data": datetime.date.today().isoformat(),
  "fato": "<a afirmação, em uma frase>",
  "arquivo_alvo": "<registro-do-negocio>/estado-atual.md",
  "evidencia": "<onde vi, com caminho ou número>",
  "ocorrencias": 1
}, ensure_ascii=False))
PY
)" >> "<operacao.sinais>"
```

Limites por rodada: **no máximo 5 fatos** promovidos e **3 propostas**.

## Passo 5 — a proposta

Arquivo em `<operacao.propostas>` com os quatro campos obrigatórios: **o quê · onde · por que agora · o que muda se
não fizer**. Sem os quatro, é opinião, não proposta. Para correção de trecho conhecido, acrescente `antigo` (trecho
exato) e `novo` (trecho novo) e trate como patch: nunca aplicado pelo loop.

## Skill em prova — a revisão que vence

Skills marcadas `prova` no estado das skills nasceram por cobertura de tema, sem operação que as exija. O loop **não
firma nem aposenta** — traz o que só ele tem: se o trabalho desta rodada usou alguma delas. Usou → sinal (é a
evidência que firma). Venceu a data → proposta com as duas saídas nomeadas (firmar ou aposentar).

## Cadência

| Uso | Como |
| --- | --- |
| Fim de uma sessão de trabalho real | comando do projeto que roda o loop (ex.: `/rodar-negocio-loop`) |
| Recorrente enquanto trabalha | `/loop 4h` + o comando — roda na máquina; desligou, parou |
| Semanal sem máquina ligada | agendador em nuvem do seu assistente, com o mesmo comando (lembre: não enxerga arquivos locais) |

Intervalo de **horas, não de minutos**. Aprendizado de negócio não acontece em 5 minutos, e loop frequente sobre
nada treina a ignorar o resultado.

## Comportamento sem os campos

- **Sem registro do negócio:** não grave fato nenhum; proponha criar o registro mínimo (o `CONTEXTO-DO-PROJETO.md`) e peça aprovação.
- **Sem sinais/propostas:** crie-os só com aprovação; até lá, entregue o relato de 5 linhas e a lista de propostas na conversa.
- **Sem validador de skills:** pule o passo de validação e diga que ele não rodou.
