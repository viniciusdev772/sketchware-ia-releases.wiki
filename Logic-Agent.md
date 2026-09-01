# Logic Agent

Assistente de IA que edita a lógica em blocos do seu projeto (a parte de "quando o botão for clicado, faz isso") a partir de pedidos em texto.

## O que ele faz

- Cria variáveis, componentes e blocos de evento/ação.
- Aplica as mudanças uma operação por vez, com preview ao vivo no editor.
- Pergunta antes de adivinhar quando o pedido é ambíguo, com opções pra tocar ou campo de texto.
- Roda em Modo Automático pra tarefas maiores, continuando sozinho até terminar, inclusive
  alternando entre vários eventos configurados na mesma tarefa quando precisa.
- No Modo Automático, pode pedir ao AI Designer pra criar ou ajustar um widget que falta, sem você
  precisar trocar de tela.
- No Modo de Planejamento, primeiro explora o projeto e mostra um plano pra você aprovar (ou dar
  feedback) antes de aplicar qualquer coisa.

## Limites

- Só usa blocos permitidos (lista de segurança); blocos perigosos (código Java/XML direto, imports customizados etc.) são bloqueados por padrão.
- Uso é limitado pelos tokens resgatados na conta e pelas janelas de sessão, semana e mês.

---
Pra tarefas de layout, veja [[AI-Designer]]. Cota de uso: [[Conta-e-Login]] e [[Planos-e-Ativacao]].
