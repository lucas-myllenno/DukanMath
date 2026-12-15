# DukanMath

DukanMath é um jogo educacional 3D desenvolvido com Unity. O jogador percorre um labirinto, resolve equações de primeiro grau e encontra as provas espalhadas pelo cenário.

O projeto foi criado em 2016 como atividade da disciplina de Software Educacional do curso de Ciência da Computação da Universidade Estadual da Paraíba (UEPB).

> Status: projeto inacabado e baseado em uma versão antiga do Unity.

## Objetivo do jogo

Uma equação matemática é gerada aleatoriamente e o jogador deve calcular o valor de `X`. Depois, ele percorre o mapa e destrói a quantidade de provas correspondente à resposta.

Ao concluir o percurso, o desempenho pode ser apresentado a partir das questões respondidas e acertadas.

## Funcionalidades

- Geração aleatória de equações de primeiro grau;
- Quatro níveis de complexidade, com números de 1 a 10, 20, 50 ou 100;
- Operadores de soma e subtração;
- Controles de personagem em terceira pessoa;
- Troca entre a câmera do personagem e uma câmera do labirinto;
- Telas de menu, jogo, cálculos, instruções e desempenho;
- Efeitos sonoros.

## Como o jogo funciona

A classe `GeradorDeEquacoes` sorteia os valores da equação e mantém a resposta correta. A equação é formada no padrão:

```text
A * X + B = resultado
A * X - B = resultado
```

A complexidade define o intervalo usado para sortear os valores. O resultado correto é armazenado em `respostaCorreta`.

As telas e ações principais são coordenadas por `EventoMenu`, enquanto `Controle` alterna as câmeras do personagem e do labirinto. `Desempenho` apresenta textos sobre as questões respondidas e o desempenho do jogador.

## Executando o projeto

Este projeto foi salvo com Unity `5.3.5f1`.

1. Instale uma versão do Unity compatível com projetos Unity 5 ou importe o projeto em uma versão moderna após verificar possíveis incompatibilidades.
2. Abra a pasta `DukanMath` pelo Unity Hub.
3. Aguarde a importação dos assets.
4. Abra o arquivo `Assets/Projeto.unity`.
5. Execute a cena pelo editor.

> Scripts e recursos antigos podem exigir ajustes durante a importação em versões atuais do Unity.

## Controles

- Controle padrão do personagem fornecido pelos scripts do `Standard Assets`;
- Tecla `B`: alterna a câmera do personagem pela visão do labirinto;
- Botões da interface: navegação entre menu, instruções, jogo e desempenho.

## Estrutura principal

```text
Assets/
├── Scripts/
│   ├── EventoMenu.cs
│   ├── GeradorDeEquacoes.cs
│   ├── Outros/
│   ├── Personagem/
│   │   ├── Controle.cs
│   │   ├── Desempenho.cs
│   │   └── Pontuacao.cs
│   └── Provas/
│       └── Objeto.cs
├── Standard Assets/
├── Capturas/
└── Projeto.unity
```

## Capturas

Menu inicial:

<img src="Capturas/img_menu.png" width="450" alt="Tela do menu inicial" />

Mapa:

<img src="Capturas/img_mapa1.png" width="450" alt="Primeira captura do mapa" />

<img src="Capturas/img_mapa2.png" width="450" alt="Segunda captura do mapa" />

Tela do jogo:

<img src="Capturas/img_jogo.png" width="450" alt="Tela do jogo" />
