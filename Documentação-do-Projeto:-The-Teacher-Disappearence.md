
# Documentação do Projeto: The Teacher Disappearence
## 1. Visão Geral  
**Tecnologia Utilizada:** Python + Pygame  
**Descrição:** Jogo 2D de suspense investigativo com ambientação no Instituto Federal do Rio Grande do Norte, Campus Caicó, utilizando a biblioteca Pygame para renderização gráfica e lógica do jogo.  
**Objetivo:** Criar um jogo cativante no qual o jogador tem como objetivo desvendar um mistério, lidando com desafios de raciocínio lógico e obstáculos a partir da interação com personagens, tendo como foco a narrativa não-linear. 
  
***
  
## 2. Descrição Detalhada do Projeto  
### O que é o The Teacher Disappearence?  
The Teacher Disappearence é um jogo de suspense investigativo, criado pelos alunos, composto por enigmas e obstáculos a serem superados. O jogador, aluno da escola, tem como objetivo descobrir o que aconteceu com a professora Maíra, que está desaparecida do Instituto Federal do Rio Grande do Norte Campus Caicó há alguns dias. O mistério começa quando o aluno encontra uma matrícula estranha em um livro incomum da biblioteca do Campus, que tem gravado no interior de sua capa o nome da professora sumida, esse livro leva o usuário a um grande quebra-cabeça de pistas a serem desvendadas. Sua trajetória no jogo envolve coletar itens, explorar a escola e conversar com personagens, com o auxílio de um mapa para guiá-lo pelos caminhos incertos, descobrindo lugares nunca antes vistos. 
  
Curiosidade: The Teacher Disappearence envolve o uso de comandos de voz em seu funcionamento geral (pausar, começar, sair, pegar, entre outros) e para entrar em salas restritas ou acessar informações em computadores. O uso dessa funcionalidade melhora a inserção do jogador com o ambiente digital, aumentando o divertimento.
  
### 2.1 Funcionalidades Principais  
* **Motor do Jogo**:  
  
  * Navegação por salas (mapeamento do IFRN).  
  * Sistema de coleta de itens (livros, bilhetes, entre outros).  
  * Detecção de eventos (ao entrar em salas específicas).  
  * Sistema de pistas e progressão narrativa.  
  * Comandos de voz (utilizados em seu funcionamento geral e em partes específicas).
  
* **Interface Gráfica**:  
  
  * Estilo pixel art 2D com estética sombria.  
  * Inventário com itens coletados e mapa do Campus.  
  * Telas de início/pausa/game over.  
  
* **Extras**:  
  
  * Trilhas sonoras e efeitos sonoros personalizados.  
  * Sistema de múltiplos finais.  
  
### 2.2 Arquitetura do Código
  
```
TheTeacherDisappearance/
├── main.py              # Ponto de entrada do jogo (inicialização do Jogo)
├── player.py            # Classe do jogador: movimentação, inventário e interação com objetos
├── voice.py             # Comandos de voz
├── puzzles/             # Desafios e enigmas para desbloquear novas salas e pistas
│   ├── base.py          # Estrutura base de enigmas
│   └── puzzles.py       # Implementação de puzzles
├── items/               # Itens e Inventário
│   ├── keys.py          # Chaves para destrancar salas ou armários
│   ├── notes.py         # Bilhetes, livros e pistas
│   ├── tools.py         # Lanternas, rádios e outros itens interativos
├── characters/          # Personagens do jogo (colegas, professores, servidores suspeitos)
│   ├── base.py          # Classe base para personagens
│   └── dialogue.py      # Diálogos e interações dinâmicas
├── ui/                  # Interface gráfica
│   ├── render.py        # Renderização
│   ├── hud.py           # HUD (inventário, mapa, status)
│   └── sounds.py        # Efeitos sonoros e música
├── utils/               # Funções auxiliares
│   ├── config.py        # Cores, fontes, etc.
│   └── save.py          # Salvamento de progresso
├── data/                # Recursos externos
│   ├── savegame.json    # Arquivo de salvamento
│   ├── maps/            # Mapas do IFRN Caicó
│   ├── images/          # Sprites e gráficos
│   └── sounds/          # Sons ambiente e efeitos
```
  
## 3. Descrição Detalhada do Projeto  
### Etapa 1: Protótipo Básico (Mês 1)  
* Configuração do ambiente (Python, Pygame). 
* Estrutura dos arquivos (criação).  
* Criação do máximo de artes de personagens + backgrounds (corredores do IFRN).
* Renderização básica. 
* Adição de personagem no mapa.
* Movimentação manual simples do personagem no mapa.  
  
### Etapa 2: Interface básica/ambientação (Mês 2)  
* Criação do HUD inicial (inventário e itens).
* Detecção de colisões (do personagem com os limites).
* Criação de mais artes da interface gráfica.
* Menu inicial e telas auxiliares (pausa, sair, continuar).
* Criação dos primeiros enigmas.  
  
### Etapa 3: Elementos importantes para a história (Mês 3)
* Adicionar novos personagens (presentes nos puzzles).
* Adicionar diálogos simples e interações com os personagens.
* Criação de mais artes para itens (necessário) e interface (caso necessário).
* Adicionar itens ao mapa.
* Finalização do HUD. 
  
### Etapa 4: Progressão da história (Mês 4)
* Implementação do salvamento do jogo.
* Adição de elementos gráficos ao mapa (itens, salas, inventário).
* Criação de mais puzzles e implementação no mapa.
* Finalização dos diálogos + interações.
* Criação de mais artes (caso necessário).  

### Etapa 5: Funcionalidades necessárias (Mês 5)  
* Implementação dos efeitos sonoros e músicas de fundo.
* Implementação dos comandos de voz.
* Ajustes nos puzzles (dificuldade, fluidez).
* Ajustes nas artes.
* Easter Egg do jogo.

### Etapa 6: Polimento, Testes e Entrega Final (Mês 6)  
* Testes de usabilidade (feedback de jogadores).
* Correção de bugs.
* Ajustes finais.
* Documentação final (Documentação do Projeto: The Teacher Disappearence + comentários no código).  

## 4. Requisitos técnicos  
### 4.1 Exemplo de dependências (requirements.txt)  

```
pygame==2.5.2
numpy==1.26.0  # Opcional para cálculos de matrizes
```

