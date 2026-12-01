# lumina-flow
✨ LUMINA FLOW — Puzzle Zen de Circuitos

Um jogo de quebra-cabeça lógico, relaxante e antiestresse com geração procedural de circuitos, música ambiente pentatônica sintetizada em tempo real e design responsivo em arquivo único.

🎯 Sobre o Projeto

O LUMINA FLOW foi desenvolvido como uma experiência interativa de raciocínio lógico sem pressão de tempo, ideal para aliviar o estresse e estimular a concentração. Hospedado diretamente via GitHub Pages, o jogo funciona em qualquer navegador moderno sem dependências externas.

O objetivo do jogador é girar as peças de circuito no tabuleiro para conduzir a energia do Núcleo Central (⚡) até iluminar todos os Cristais Receptores (💎), restaurando a harmonia do sistema.

✨ Funcionalidades Principais

🧩 Gerador Procedural de Circuitos 100% Solucionáveis:

Utiliza algoritmos de geração de árvores geradoras (Randomized Prim/DFS) para criar tabuleiros inéditos a cada partida, garantindo que todo quebra-cabeça tenha solução real.

⚡ Propagação de Energia em Tempo Real (Algoritmo BFS):

A cada rotação de peça, uma Busca em Largura (Breadth-First Search) calcula instantaneamente quais caminhos estão conectados ao núcleo central e acende os circuitos energizados.

📈 Níveis Progressivos & Zero Estresse:

Começa no Nível 1 (3×3 Iniciante) e evolui gradualmente para 4×4, 5×5 e 6×6 (Mestre Zen), sem cronômetro e com botões de Desfazer (↩️) e Dica (💡).

🎵 Música Ambiente Suave & Escala Pentatônica (Web Audio API):

Trilha sonora relaxante contínua com acordes estilo spa/meditação e notas musicais em escala pentatônica que sempre harmonizam a cada toque.

🌌 3 Atmosferas Visuais Zen:

Alterne a qualquer momento entre 🌌 Aurora, 🌊 Oceano e 🌸 Sakura, com efeitos de luz e orbes animados.

📖 Guia "Como Jogar" & ⚙️ Painel de Configurações:

Instruções rápidas na tela inicial, controle de volume da música ambiente, opção para ativar/desativar efeitos sonoros e avanço automático de nível.

🛠️ Tecnologias Utilizadas

HTML5 & SVG Dinâmico: Renderização vetorial nítida das peças de circuito e cristais em qualquer resolução de tela.

CSS3 Moderno: Animações suaves de rotação (cubic-bezier), variáveis dinâmicas de tema, orbes com efeito de respiração e interface Glassmorphism.

JavaScript (ES6+ Orientado a Objetos): Algoritmos de grafos (geração procedural e BFS), gerenciamento de histórico de jogadas e persistência de progresso no localStorage.

Web Audio API: Síntese sonora nativa de acordes ambientes e notas musicais sem necessidade de arquivos de áudio externos.

🚀 Como Executar ou Publicar no GitHub Pages

Faça o download ou clone o repositório:

git clone https://github.com/seu-usuario/lumina-flow.git


Renomeie o arquivo lumina-flow.html para index.html (caso queira que ele seja a página inicial do repositório) e abra-o em qualquer navegador.

Para publicar online no GitHub Pages:

Acesse Settings > Pages no seu repositório do GitHub.

Em Source, selecione a branch main e a pasta / (root).

Clique em Save e abra o link gerado!

👨‍💻 Autor

Desenvolvido como projeto prático de lógica de programação, algoritmos de grafos e desenvolvimento Web interativo.
