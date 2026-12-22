# 🧩 Jogo Sudoku

Projeto pessoal desenvolvido em Python para praticar lógica de programação, manipulação de matrizes, recursividade e algoritmos de resolução de problemas.

O projeto combina a lógica de geração e resolução de tabuleiros de Sudoku com uma interface gráfica desenvolvida utilizando Pygame.

## Funcionalidades

- Geração aleatória de tabuleiros 9x9.
- Validação de números em linhas, colunas e blocos 3x3.
- Resolução automática por meio do algoritmo de backtracking.
- Interface gráfica interativa.
- Identificação visual de conflitos.
- Geração de novas partidas.
- Verificação do tabuleiro.
- Limpeza das células editáveis.

## Tecnologias utilizadas

- Python 3.12
- NumPy
- Pygame

## Estrutura do projeto

| Arquivo | Responsabilidade |
|---|---|
| `jogo_main.py` | Geração, validação e resolução dos tabuleiros. |
| `sudoku_interface_pygame.py` | Interface gráfica e gerenciamento das interações com o jogador. |

## Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/carrijogabriel/Jogo-Sudoku.git
cd Jogo-Sudoku
```

### 2. Instale as dependências

```bash
python -m pip install numpy pygame
```

### 3. Execute o jogo

```bash
python sudoku_interface_pygame.py
```

Para executar somente a demonstração de geração e resolução do Sudoku pelo terminal:

```bash
python jogo_main.py
```

## Aprendizados

Durante o desenvolvimento, foram aplicados conceitos como:

- Lógica de programação e estruturas de repetição.
- Manipulação de matrizes com NumPy.
- Funções e recursividade.
- Algoritmo de backtracking.
- Integração entre lógica computacional e interface gráfica.

## Sobre o desenvolvimento

A lógica inicial de geração, validação e resolução do Sudoku foi desenvolvida como exercício de aprendizagem em Python. A interface gráfica foi implementada com o auxílio da inteligência artificial Claude.

## Possíveis melhorias

- Implementação de níveis de dificuldade.
- Garantia de solução única para cada tabuleiro.
- Criação de testes automatizados.
- Separação da demonstração no terminal da lógica importada pela interface.

## Licença

Este projeto está sob a licença MIT.

## Autor

Gabriel Carrijo — Graduando em Inteligência Artificial na UFG.