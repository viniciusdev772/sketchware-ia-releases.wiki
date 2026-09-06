# Recursos

Sketchware IA é um editor visual de apps Android (blocos + layout drag-and-drop) com dois assistentes de IA embutidos:

- **AI Designer** — edita a árvore de layout (adicionar, mover, remover views, ajustar propriedades) a partir de instruções em texto.
- **Logic Agent** — edita a lógica em blocos (variáveis, componentes, eventos, parâmetros) a partir de instruções em texto. Também aceita a lógica descrita em Java e a transforma em blocos, inclusive uma Activity inteira de uma vez.

Os dois assistentes compartilham alguns modos de trabalho:

- **Modo Automático** — o agente aplica cada etapa sozinho, sem pedir confirmação a cada passo, e continua até terminar a tarefa.
- **Execução em segundo plano** — a tarefa continua rodando mesmo se você sair do editor.
- **Modo de Planejamento** — antes de tocar em qualquer coisa, o agente explora o projeto e mostra um plano pra você aprovar ou pedir ajuste.
- Quando o pedido é ambíguo, o agente pergunta em vez de adivinhar, com opções pra tocar ou campo de texto livre.

Outros recursos:

- **Importar projeto do Android Studio** (experimental) — abre o ZIP de um projeto Java e XML e o
  transforma num projeto do Sketchware: as telas remontadas no Editor de Layout, a lógica do
  `onCreate` virando blocos, cada `setOnClickListener` virando o evento de clique do botão certo, e
  o Firebase entrando como componente nativo. O que não vira bloco fica visível como bloco de
  código fonte, no evento onde estava.
- Conta com login, sessão persistente e revogação ao sair.
- Tokens de IA creditados por código de resgate, com limites de sessão, semana e mês.
- Seis lojas de conteúdo dentro do app: projetos, bibliotecas locais, snippets de lógica, receitas de IA, custom views e temas.
- Compila o APK real do projeto direto no aparelho.

Veja as páginas específicas no menu ao lado pra detalhe de cada recurso.

---
Dúvida rápida? Veja [[FAQ]]. Instalar o app? Veja [[Instalacao]].
