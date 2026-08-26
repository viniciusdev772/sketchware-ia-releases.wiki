# Changelog

Resumo das mudanças recentes mais relevantes pra quem usa o app (não é log completo de código).

## v7.0.0 — build 20260825.2150

### AI Designer + Logic Agent

- O AI Designer agora pode delegar uma tarefa de lógica ao Logic Agent **sem abrir a tela do
  Editor de Lógica**.
- A delegação só aparece no **Modo Automático**. Nesse modo, o Logic Agent executa a tarefa em
  segundo plano, aplica imediatamente as alterações validadas e devolve ao AI Designer um resumo
  do que foi feito.
- O Modo Manual continua sem essa delegação automática: ele não inicia alterações de lógica por
  conta própria.
- Quando a tarefa precisa de um componente novo, o Modo Automático primeiro aplica o layout e
  depois continua a tarefa de lógica no componente já criado.
- A execução automática pode continuar por mais de uma etapa quando o agente indicar que ainda há
  trabalho pendente; cada etapa passa pela mesma validação antes de ser salva.
- Continuam valendo as proteções do Logic Agent: somente blocos permitidos são usados e ações
  protegidas não são removidas automaticamente.

### Estabilidade

- Corrige um crash no Editor de Lógica ao abrir eventos de determinados componentes ou projetos
  legados.

## v1.0.0

- Rebrand: novo nome (Sketchware IA), ícone e marca.
- Ativação de plano pago por código de resgate (bottom sheet).
- Recompensa diária de tokens resgatável manualmente, com aviso de elegibilidade.
- Sessão de login com renovação automática, revogação no logout e resumo de tokens pós-login.
- Modo Automático do Logic Agent rodando de forma contínua, com preview ao vivo bloco a bloco.
- Vários ajustes de estabilidade no AI Designer e Logic Agent (evita duplicar árvore de views, corrige opcodes, valida parâmetros de blocos novos).

Pra detalhe técnico de cada versão, veja as notas de cada uma na aba [Releases](../releases).
