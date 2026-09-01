# AI Designer

Assistente de IA que edita a tela (layout) do seu projeto direto na árvore de views, a partir de pedidos em texto — "adiciona um botão embaixo da imagem", "centraliza esse texto", etc.

## O que ele faz

- Adiciona, move, remove e ajusta propriedades de views.
- Inspeciona a árvore atual antes de decidir o que mudar.
- Pergunta antes de adivinhar quando o pedido é ambíguo, com opções pra tocar ou campo de texto.
- Roda em Modo Automático pra tarefas maiores, continuando sozinho até terminar.
- No Modo de Planejamento, primeiro explora o projeto e mostra um plano pra você aprovar (ou dar
  feedback) antes de aplicar qualquer coisa.
- Pode delegar parte da tarefa pro Logic Agent quando o pedido envolve lógica, não só layout.

## Limites

- Segue as regras de estrutura de views do editor (nem toda combinação de widget/layout é válida).
- Uso é limitado pelos tokens resgatados na conta e pelas janelas de sessão, semana e mês.

---
Pra tarefas de lógica, veja [[Logic-Agent]]. Cota de uso: [[Conta-e-Login]] e [[Planos-e-Ativacao]].
