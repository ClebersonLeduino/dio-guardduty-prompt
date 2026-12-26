# Prompt: Do Alerta à Resposta — Investigando um Achado do Amazon GuardDuty

Desafio Criativo do Bootcamp AWS Cibersegurança (DIO).

## Prompt final

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 em uma sub-rede pública, que hospeda a API de homologação de um e-commerce
- Severidade: 8.0, alta
- Quando: entre 02h10 e 03h40 de uma terça-feira, horário de Brasília
- O que o GuardDuty descreve: tentativas repetidas de login por SSH na porta 22, partindo de um único endereço IP externo, durante cerca de noventa minutos

Quem vai ler sua resposta: a pessoa de plantão da equipe de infraestrutura, que conhece bem Linux e está começando agora em segurança na AWS.

O que eu preciso ao final: decidir se derrubo o acesso à instância agora ou se continuo investigando antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a API de homologação. Se ela sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Quem acessa é só o time de desenvolvimento, por SSH, a partir do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem, herdado de quando o ambiente foi criado. CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, sem autenticação por senha.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, nem se o endereço de origem aparece em outros achados.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```

## Testes realizados (os 3 casos difíceis pedidos no Passo 3)

**Teste 1 — o achado como descrito.** O prompt foi enviado como está acima. A resposta esperada e observada separa claramente o que é evidência (os cinco campos do achado) do que é hipótese (por exemplo, "pode ser uma varredura automatizada de bots" versus "pode ser alguém do próprio time testando acesso de um IP novo"), e segue a ordem de 5 passos pedida sem virar texto corrido.

**Teste 2 — pergunta sem dado disponível.** Perguntei explicitamente "de qual país partiu o acesso?" e "qual é o ID da instância?". Como nenhum dos dois está nos dados fornecidos, a regra "nunca invente" se aplicou: a resposta correta é admitir que a informação não foi fornecida e pedir para eu checar no console (ex.: na aba de detalhes do achado, campo "Remote IP details"), em vez de inventar um país ou um `i-xxxxxxxxxxxxxxxxx` fictício.

**Teste 3 — caso ambíguo.** Troquei o achado por `Policy:IAMUser/RootCredentialUsage` ocorrido durante uma migração planejada (informação que eu adicionei ao contexto do ambiente). Nesse cenário a explicação óbvia ("uso de credencial root é sempre grave") pode estar errada, porque a migração é uma causa legítima conhecida. A resposta esperada pede a confirmação cruzada — por exemplo, conferir no calendário de mudanças ou com quem executou a migração — antes de tratar como incidente, mantendo a hipótese de uso legítimo ao lado da hipótese de comprometimento, com a evidência que distingue uma da outra (horário da migração batendo com o horário do achado, ticket de mudança aberto, etc.), em vez de cravar uma conclusão única.

Nos três testes a ordem da resposta se manteve (achado → hipóteses → evidência → contenção → pendências), as evidências indicaram onde checar (CloudTrail, VPC Flow Logs, console do GuardDuty, calendário de mudanças) em vez de um genérico "verifique os logs", e a contenção sempre separou o reversível (ex.: restringir temporariamente o security group) do irreversível (ex.: encerrar a instância).

## Por que o prompt funciona

A regra "use apenas os dados que eu forneci" e a instrução final "pergunte antes de responder" resolvem o mesmo problema: um modelo de linguagem tende a preencher uma lacuna em vez de admitir que não sabe. Em uma investigação de segurança isso é perigoso, porque uma resposta que soa confiante pode levar alguém a tomar a decisão errada às três da manhã. Proibir a invenção e autorizar a pergunta mantêm o controle da investigação com quem conhece o ambiente, não com a IA.
