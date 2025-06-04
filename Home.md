# Documentação do projeto: Jogo de forca por comando de voz
## 1. Visão geral:
**Tecnologia Utilizada:** Python + Pygame<br>
**Descrição:** Implementação do jogo de forca utilizando a biblioteca pygame para renderização gráfica e lógica de jogo, e usando comando de voz para o desenvolvimento principal e uma interface gráfica simples, porém atrativa.<br>
**Objetivo**: Criar uma versão funcional e com boa jogabilidade do jogo de forca, com o recurso de escolher as letras por meio de comando de voz, inovando assim a experiência e tornando-a mais atrativa e acessível para indivíduos com limitações motoras, além de adicionar um aspecto mais distinto e cativante.
## 2. Descrição detalhada do projeto:
**O que representa o jogo da Forca?**<br>
A Forca é um jogo de adivinhação de palavras, supostamente originário da Inglaterra. O primeiro registro oficial foi encontrado em 1894 no livro “Traditional Games". O principal objetivo é descobrir a palavra escolhida, tendo como pistas a quantidade de letras e o tema relacionado. A cada letra que é errada, uma parte do corpo do enforcado é desenhada. O jogo se encerra quando a palavra é adivinhada corretamente ou quando todas as partes do enforcado são completadas.<br>
**Curiosidade:**<br> Embora seja um jogo bastante simples, ele ativa várias áreas cognitivas do cérebro, além de aumentar o vocabulário, o raciocínio lógico, a memória e aprimorar a habilidade de fazer inferências a partir de informações limitadas.<br>
**Jogabilidade:** <br> Após a tela inicial, será apresentado ao jogador 4 opções de temas, sendo eles: Animais, cidades, profissões e objetos. Esses temas correspondem ao assunto ao qual as palavras que o usuário vai ter que adivinhar correspondem, dando assim, mais autonomia e escolha para o jogador, que depois de escolher o tema terá que escolher letras para acertar a palavra inicialmente oculta na tela principal. As letras serão escolhidas por comando de voz, e de acordo com a letra dita a mesma ficará vermelha no alfabeto exibido na parte inferior da tela, facilitando desta forma suas próximas escolhas. Para finalizar o jogo, depois do encerramento na página principal, será exibida a pontuação do jogador.
## 2.1 Funcionalidades principais:
1. Motor do jogo:
* Ordem aleatória de palavras pré definidas;
* Detecção de acertos e erros;
* Palavras de acordo com o tema;
* Sistema de pontuação;
2. Interface gráfica:
* Telas de início, principal e final;
* Partes do corpo do boneco;
* Aparição da letra em caso de acerto;
* Letras já selecionadas ficam vermelhas;
* Display de pontuação;
* Alfabeto
3. Efeitos sonoros:
* Som de acerto;
* Som de erro;
* Música de fundo;
* Game over;
* Vitória
## 2.2 Arquitetura do código:
```
hangman_game/
├── main.py            # Ponto de entrada do jogo (inicialização e loop principal)<br>
├── game.py            # Lógica principal do jogo (controle de estado, verificação de vitória/derrota)<br>
├── gerenciador.py     # Gerenciamento de temas e palavras<br>
├── ui/                # Interface do usuário<br>
│   ├── render.py      # Renderização gráfica utilizando Pygame<br>
│   └── sons.py        # Gerenciamento de efeitos sonoros<br>
├── ativas/            # Recursos do jogo<br>
│   ├── imagens/        # Imagens utilizadas no jogo (ex: forca, letras)<br>
│   └── sons/        # Arquivos de áudio (ex: acertos, erros)<br>
├── utili/             # Utilitários<br>
│   ├── config.py      # Configurações e constantes (cores, fontes, tamanhos)<br>
│   └── ajudantes.py     # Funções auxiliares diversas<br>
└── data/
    └── palavras.json     # Arquivo JSON contendo os temas e suas respectivas palavras<br>
```
## 3. Etapas de entrega(Cronograma detalhado):

### Etapa 1: Protótipo Inicial (Mês 1)
* Configuração do Ambiente (Python 3.10+ e Pygame 2.5+).
* Estrutura inicial do projeto (módulos principais).
* Implementação do Grid e renderização básica.


Desenvolvimento da lógica básica do jogo no terminal:

Seleção aleatória de palavras.

Entrada de letras pelo usuário.

Verificação de acertos e erros.

Contagem de tentativas restantes.

Criação de uma versão inicial da interface gráfica com Pygame:

Exibição da palavra com letras ocultas.

Exibição das letras já tentadas.

Representação gráfica da forca.

### Etapa 2: Lógica Avançada e Interface (Mês 2)

* Gerenciamento de Temas e Palavras:

Estruturação do arquivo words.json com 4 temas e 4 palavras cada:

json
CopiarEditar
{
  "Frutas": ["banana", "maçã", "uva", "abacaxi"],
  "Animais": ["cachorro", "gato", "elefante", "leão"],
  "Países": ["brasil", "canadá", "japão", "frança"],
  "Cores": ["vermelho", "azul", "verde", "amarelo"]
}
Implementação da seleção aleatória de tema e palavra no início do jogo.

* Aprimoramento da Interface Gráfica:

Exibição do tema atual na tela.

Atualização dinâmica da palavra oculta conforme o jogador acerta letras.

Indicação visual das letras erradas e número de tentativas restantes.

Animação progressiva da forca conforme o número de erros aumenta.

* Melhorias na Jogabilidade:

Implementação de controles via teclado para entrada de letras.

Prevenção de entradas repetidas.

Feedback visual e sonoro para acertos e erros.

### Etapa 3: Polimento e Recursos Adicionais (Mês 3)

* Interface de Usuário Aprimorada:

Criação de menus:

Tela inicial com opções de iniciar jogo, visualizar instruções e sair.

Tela de pausa acessível durante o jogo.

Tela de game over com opção de reiniciar ou voltar ao menu principal.

* Sistema de Pontuação e Níveis:

Implementação de sistema de pontuação baseado em acertos e erros.

Registro e exibição de pontuações mais altas.

Introdução de níveis de dificuldade ajustando o número de tentativas permitidas.

* Recursos Multimídia:

Adição de efeitos sonoros para eventos como acertos, erros, vitória e derrota.

Inclusão de músicas de fundo temáticas para cada tema.

### Etapa 4: Testes e Entrega Final (Mês 4)

* Testes de Usabilidade:

Realização de sessões de teste com usuários para coletar feedback sobre a jogabilidade e interface.

* Correção de Bugs e Otimizações:

Identificação e correção de erros no código.

Otimização do desempenho do jogo para diferentes sistemas.

* Documentação e Preparação para Entrega:

Criação de um arquivo README.md com instruções de instalação e uso.

Comentários no código explicando as principais funções e estruturas.

Organização dos arquivos e pastas para facilitar a manutenção e futuras atualizações.



