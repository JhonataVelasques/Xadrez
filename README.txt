Jogo de Xadrez

Funcionalidades Adicionadas

1. Contador de Duração de Partida

•
Localização: Canto superior direito da interface

•
Funcionalidade:

•
Inicia automaticamente quando uma nova partida é iniciada

•
Mostra o tempo decorrido no formato MM:SS

•
Para automaticamente quando o jogo termina

•
Reinicia a cada nova partida



2. Reorganização da Interface

•
Botões de Opção: Movidos para o canto superior esquerdo

•
Botão "Novo Jogo"

•
Checkbox "PC (Pretas)" para ativar/desativar IA

•
Controle de profundidade da IA

•
Botão de alternância de tema



3. Modo Claro/Escuro

•
Botão de Alternância: Localizado no painel superior esquerdo

•
Funcionalidades:

•
Alterna entre modo escuro (padrão) e modo claro

•
Muda as cores do tabuleiro:

•
Modo escuro: Cinza escuro e bordô escuro

•
Modo claro: Bege claro e marrom claro



•
Atualiza cores de fundo, texto e painéis

•
Ícone do botão muda conforme o tema (☀ para claro, 🌙 para escuro)



Detalhes Técnicos

Estrutura do Código

•
ChessGUI.java: Classe principal da interface gráfica

•
Game.java: Lógica do jogo de xadrez

•
ImageUtil.java: Utilitário para carregamento de imagens das peças

Compatibilidade

•
Código adaptado para Java 11 (sintaxe switch tradicional)

•
Mantém compatibilidade com versões anteriores do Java

•
Fallback para símbolos Unicode quando imagens não estão disponíveis

Recursos Visuais

•
Símbolos Unicode para peças de xadrez como fallback

•
Cores adaptáveis para ambos os temas

•
Interface responsiva que se adapta ao redimensionamento

Correção de Bug

•
Nível de Dificuldade da IA: Corrigido o problema onde o JSpinner de profundidade da IA no painel superior não estava sincronizado corretamente com a lógica interna do jogo. Agora, a alteração do valor no spinner afeta diretamente a profundidade da IA.

Como Executar

1.
Compile o projeto:

2.
Execute o jogo:

3.
Ou use o JAR executável:

Funcionalidades do Jogo Original Mantidas

•
Jogo completo de xadrez com todas as regras

•
IA configurável (1-4 níveis de profundidade)

•
Histórico de movimentos

•
Detecção de xeque, xeque-mate e empate

•
Movimentos especiais (roque, en passant, promoção)

•
Interface gráfica intuitiva com realce de movimentos

Melhorias de Usabilidade

•
Timer visível para acompanhar duração da partida

•
Controles organizados e acessíveis

•
Alternância fácil entre temas claro e escuro

•
Interface mais limpa e moderna

