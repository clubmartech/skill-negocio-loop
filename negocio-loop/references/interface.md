# Interface — negocio-loop

**Quando entra:** Protocolo do loop que aprende sobre o negócio sem virar diário: releia o trabalho (não a conversa), separe em quatro baldes, aplique três testes (durável, não-derivável, acionável), promova fato com data e fonte só na 2ª ocorrência, corrija o que a evidência contradisse e PROPONHA mudança em skill ou regra sem aplicar. Memória do negócio, não do usuário. Use para "roda o loop", "atualiza o contexto do negócio", "o que você aprendeu sobre o negócio", "consolida o que mudou", "revisa as propostas", "isso virou decisão", ou ao fim de sessão relevante. NÃO use para como o usuário trabalha (memória pessoal) nem para criar skill (`skills-e-agentes`).

**Recebe:** trabalho observado, evidência e estado anterior

**Entrega:** sinais ou fatos do negócio e propostas de melhoria com origem

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Aprendizados e memória** — `../roteador-de-skills/references/interfaces/aprendizado.md`. Quando uma descoberta puder alterar memória, documentação ou skill.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se houver criação ou mudança de habilidade → skills-e-agentes** (`propria:skills-e-agentes`). Entregue: sinais ou fatos do negócio e propostas de melhoria com origem; decisões, fontes, restrições e pendências preservadas. Localização: `../skills-e-agentes/SKILL.md`.
- **Se for preciso transformar a decisão em acompanhamento (cadência, planejado × realizado, reincidência) → operacoes-marketing** (`propria:operacoes-marketing`). Entregue: sinais ou fatos do negócio e propostas de melhoria com origem; decisões, fontes, restrições e pendências preservadas. Localização: `../operacoes-marketing/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir durabilidade, evidência, deduplicação e destino; não editar memória gerada ou transformar suposição em crença.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
