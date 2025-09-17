# Documentação do projeto: Jogo de forca por comando de voz
## 1. Visão geral:
**Tecnologia Utilizada:** Python + Pygame<br>
**Descrição:** Implementação do jogo de forca utilizando a biblioteca pygame para renderização gráfica e lógica de jogo, e usando comando de voz para o desenvolvimento principal e uma interface gráfica simples, porém atrativa, tendo como tema o IFRN Campus Caicó.<br>
**Objetivo**: Criar uma versão funcional e com boa jogabilidade do jogo de forca, com o recurso de escolher as letras por meio de comando de voz, inovando assim a experiência e tornando-a mais atrativa e acessível para indivíduos com limitações motoras, além de adicionar um aspecto mais distinto e cativante.
## 2. Descrição detalhada do projeto:
**O que representa o jogo da Forca?**<br>
A Forca é um jogo de adivinhação de palavras, supostamente originário da Inglaterra. O primeiro registro oficial foi encontrado em 1894 no livro “Traditional Games". O principal objetivo é descobrir a palavra escolhida, tendo como pistas a quantidade de letras e o tema relacionado. A cada letra que é errada, uma parte do corpo do enforcado é desenhada. O jogo se encerra quando a palavra é adivinhada corretamente ou quando todas as partes do enforcado são completadas.<br>
**Curiosidade:**<br> Embora seja um jogo bastante simples, ele ativa várias áreas cognitivas do cérebro, além de aumentar o vocabulário, o raciocínio lógico, a memória e aprimorar a habilidade de fazer inferências a partir de informações limitadas.<br>
**Jogabilidade:** <br> Na tela inicial teremos três botões, sendo eles iniciar jogo, opções (que irá conter algumas configurações que podem ser alteradas) e sair, todos esses botões ficaram sobre o plano de fundo, sendo ele um desenho do IFRN Campus Caicó. Após clicar em iniciar jogo, será apresentado ao jogador 4 opções de temas, sendo eles: professores, cursos (vestuário, têxtil, eletrotécnica ou informática), matérias e geral (temas gerais sobre o IFRN Campus caicó). Esses temas correspondem ao assunto ao qual as palavras que o usuário vai ter que adivinhar correspondem, dando assim, mais autonomia e escolha para o jogador, que depois de escolher o tema terá que escolher letras para acertar a palavra inicialmente oculta na tela principal. A cada letra certa a mesma aparecerá na tela, e a cada letra errada, irá aparecer uma parte do corpo do enforcado. As letras serão escolhidas por comando de voz, e de acordo com a letra dita a mesma ficará vermelha se estiver errada e verde se estiver certa no alfabeto exibido na parte inferior da tela, facilitando desta forma suas próximas escolhas. Para finalizar o jogo, depois do encerramento na página principal, será exibida a pontuação do jogador.
### 2.1 Funcionalidades principais:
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
### 2.2 Arquitetura do código:
```
hangman_game/
├── main.py            # Ponto de entrada do jogo (inicialização e loop principal)
├── game.py            # Lógica principal do jogo (controle de estado, verificação de vitória/derrota)
├── gerenciador.py     # Gerenciamento de temas e palavras
├── ui/                # Interface do usuário
│   ├── render.py      # Renderização gráfica utilizando Pygame
│   └── sons.py        # Gerenciamento de efeitos sonoros
├── ativas/            # Recursos do jogo
│   ├── imagens/        # Imagens utilizadas no jogo (ex: forca, letras)
│   └── sons/        # Arquivos de áudio (ex: acertos, erros)
├── utili/             # Utilitários
│   ├── config.py      # Configurações e constantes (cores, fontes, tamanhos)
│   └── ajudantes.py     # Funções auxiliares diversas
└── data/
    └── palavras.json     # Arquivo JSON contendo os temas e suas respectivas palavras
```
## 3. Etapas de entrega(Cronograma detalhado):

### Etapa 1: Protótipo Inicial (Mês 1)
* Configuração do Ambiente (Python 3.10+ e Pygame 2.5+).
* Estrutura inicial do projeto (módulos principais).
* Implementação do Grid e renderização básica.


### Etapa 2: Lógica Avançada e Interface (Mês 2)

* Gerenciamento de Temas e Palavras
* Aprimoramento da Interface Gráfica
* Melhorias na Jogabilidade


### Etapa 3: Polimento e Recursos Adicionais (Mês 3)

* Interface de Usuário Aprimorada
* Sistema de Pontuação 
* Recursos Multimídia


### Etapa 4: Testes e Entrega Final (Mês 4)

* Testes de Usabilidade
* Correção de Bugs e Otimizações
* Documentação e Preparação para Entrega

## 4. Requisitos técnicos: 
### 4.1 Dependências:
```
Pygame==2.5.2


