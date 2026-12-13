# brief-before-answering

Skill em português que faz o assistente pedir o contexto que falta antes de responder, para evitar resposta genérica.

*A Portuguese-language agent skill that asks for missing context before answering.*

## Como funciona
- Pergunta só o que falta e muda a resposta, em uma única mensagem.
- Responde direto quando o pedido é simples ou já tem contexto.
- Aceita "pula" e responde dizendo o que teve que supor.

## Instalação
Claude Code e agentes compatíveis:

    npx skills add Giovany667/brief-before-answering

Claude (app ou web): compacte a pasta `skills/brief-before-answering` em um .zip e envie na área de skills.

## Licença
MIT
