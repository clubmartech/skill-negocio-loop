---
name: negocio-loop
description: >-
  Protocolo do loop que aprende sobre o negócio sem virar diário: releia o trabalho (não a
  conversa), separe em quatro baldes, aplique três testes (durável, não-derivável, acionável),
  promova fato com data e fonte só na 2ª ocorrência, corrija o que a evidência contradisse e
  PROPONHA mudança em skill ou regra sem aplicar. Memória do negócio, não do usuário. Use para
  "roda o loop", "atualiza o contexto do negócio", "o que você aprendeu sobre o negócio",
  "consolida o que mudou", "revisa as propostas", "isso virou decisão", ou ao fim de sessão
  relevante. NÃO use para como o usuário trabalha (memória pessoal) nem para criar skill
  (`skills-e-agentes`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu projeto pelo arquivo de contexto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto,
ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `operacao.registro_negocio`, `operacao.sinais`,
`operacao.propostas`, `operacao.validador_skills`, `operacao.aprovacao`, `operacao.regras_do_projeto`, e todos
os campos de fato do negócio que ela mantém (`marca.*`, `oferta.*`, `publico.*`, `dados.metricas_norte`).
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Loop de negócio — contexto pequeno, verdadeiro e crescente em qualidade

O modo de falha a evitar é um só: **inventar aprendizado para justificar a rodada.** Rodada que não achou nada é resultado válido — e o mais comum.

## Onde escreve, onde não escreve

Escreve nos arquivos de fatos do registro do negócio (`operacao.registro_negocio`; respeite o frontmatter e o histórico que o registro exigir), no arquivo de sinais (candidatos) e em propostas. **Não escreve** no arquivo de decisões (só propõe a entrada), em regras, em skills, em agentes, no registro de identidade visual e de marca, na configuração do sistema de documentação, nem na memória pessoal do usuário. Firmar ou aposentar skill é decisão do usuário.

## Os cinco passos

1. **Releia o trabalho, não a conversa.** Arquivo criado ou alterado, número medido, decisão tomada, erro encontrado, pedido explícito. Rode a validação de caminhos e de estado das skills (`operacao.validador_skills`, se existir) **em toda rodada** — é a parte que não depende de lembrar.
2. **Quatro baldes:** fato de negócio · decisão (→ proposta) · contradição (o acervo derrubou algo escrito) · é do usuário, não do negócio (→ memória pessoal, não registre aqui).
3. **Três testes:** durável (vale no mês que vem?) · não-derivável (não está no escopo, no índice, no site, no relatório?) · acionável (muda o que uma skill faria ou uma decisão?). O segundo elimina a maioria: quando o fato **existe** no acervo, entra o **ponteiro e a leitura**, nunca a cópia.
4. **Promova, corrija ou guarde:** passou nos três e é 2ª ocorrência (ou pedido) → escreve com data e fonte · 1ª ocorrência → uma linha em sinais · contradiz fato existente → corrige e anota a versão antiga · preenche lacuna → só com fonte · fato sem confirmação há 90 dias → marca "a confirmar". Limite por rodada: 5 fatos, 3 propostas.
5. **Proponha o que não pode aplicar.** Skill desatualizada, regra que atrapalha, decisão a registrar — arquivo em propostas com quatro campos: o quê · onde · por que agora · o que muda se não fizer.

## Skill em prova

O loop não firma nem aposenta — traz o que só ele tem: **o trabalho desta rodada usou a skill?** Usou → sinal. Venceu a data de revisão → proposta com as duas saídas nomeadas.

## Quando a skill está errada

Escreva a proposta com arquivo, linha e evidência. **Não corrija a skill** — skill errada é seguida com confiança, por isso a correção passa por gente. Mas avise na mesma rodada.

Quando a correção é um trecho conhecido, proponha como **patch**: um arquivo na fila de propostas com `alvo`, `título`, `por que`, `o que muda`, `se não fizer`, o **trecho antigo exato** e o **trecho novo**. Ele vai para a fila sem tocar o alvo; o usuário vê o diff e aplica ou rejeita. O loop nunca aprova a própria proposta. Se o seu projeto tem um comando para isso (ex.: um script de propostas ou `/revisar-propostas`), use-o; senão, o formato de arquivo basta.

## O relato — 5 linhas

Fatos · Corrigidos · Candidatos · Propostas (títulos) · Descartados (motivo dominante). Nada passou? **"Nada novo consolidado."** E pare.

## Cadência

Fim de sessão real, recorrente em **horas** (não minutos) enquanto trabalha (`/loop 4h`), ou semanal agendado (agendador do seu assistente ou do sistema; lembre que agendamento por máquina para quando ela desliga — ver `engenharia-de-loop`). Loop frequente sobre nada treina a ignorar o resultado.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| como montar o registro do negócio, o formato do candidato e da proposta, os comandos de validação e a regra de escrita | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Aprendizado sobre como o **usuário** trabalha | memória pessoal (protocolo próprio, por máquina) |
| Criar ou corrigir skill de verdade | [`skills-e-agentes`](../skills-e-agentes/SKILL.md) |
| Saber qual skill usar | [`roteador-de-skills`](../roteador-de-skills/SKILL.md) |
| Onde um arquivo novo mora | [`organizacao-do-acervo`](../organizacao-do-acervo/SKILL.md) |
| Ler o número que sustenta o fato | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| Registrar a troca de restrição de um diagnóstico | [`reavaliacao-da-restricao`](../reavaliacao-da-restricao/SKILL.md) |
| Tornar o próprio loop recorrente e verificável | [`engenharia-de-loop`](../engenharia-de-loop/SKILL.md) |

Skill da suíte não instalada? Siga o método desta e avise o usuário de qual apoio ficou de fora.

## Guard-rails

Ler, destilar, escrever no registro do negócio e propor: livre. Não edita skill, agente, regra nem registro visual — propõe. Não toca na memória pessoal do usuário. As regras do projeto (`operacao.regras_do_projeto`) vencem esta skill.
