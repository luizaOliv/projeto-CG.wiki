# Sistema Solar 3D com OpenGL e Pygame

## Introdução

Este sistema solar 3D é uma aplicação gráfica interativa criada com OpenGL e Pygame. Ele representa o sistema solar com o Sol e seus planetas, cada um orbitando em torno do Sol. A aplicação permite a rotação da visão e o zoom para explorar o sistema solar de diferentes ângulos.

## Requisitos

Para executar esta aplicação, você precisa ter os seguintes requisitos instalados em seu sistema:

- **Python**: A aplicação é escrita em Python.
- **Pygame**: Uma biblioteca para criar jogos e aplicações multimídia em Python.
- **OpenGL**: Uma API gráfica 3D de código aberto.

## Inicialização

Para iniciar a aplicação, execute o arquivo `solar_system.py`. Isso abrirá uma janela que representa o sistema solar em 3D.

## Controles

- **Setas do Teclado**: Rotacionam a visão do sistema solar.
- **Roda do Mouse para Cima/Para Baixo**: Amplia/Reduz a visão do sistema solar.
- **Botão Esquerdo do Mouse + Movimento**: Rotaciona a visão do sistema solar.

## Estrutura do Código

- **`main()`:** Função principal que inicia o Pygame, cria a janela e gerencia a lógica do sistema solar.
- **`start_window()`:** Inicializa a janela com as configurações padrão e define as projeções de perspectiva.
- **`OrbRotation` e `OrbPosition`:** Classes que controlam a rotação e a posição dos planetas.
- **`Orb`:** Classe que representa um planeta com suas propriedades de rotação, posição, escala e textura.
- **`SolarSystem`:** Classe que representa o sistema solar com o Sol e os planetas.
- **`texture.read(filename)`:** Função que lê um arquivo de imagem e converte-o em um formato compatível com OpenGL para texturização.

## Texturas

Cada planeta é texturizado com uma imagem correspondente. As texturas estão localizadas na pasta `assets` e são carregadas dinamicamente durante a execução.

## Conclusão

Este projeto oferece uma visualização interativa e educativa do sistema solar em 3D. É uma demonstração de como o Pygame e o OpenGL podem ser combinados para criar ambientes gráficos interativos.

Para mais informações sobre Pygame e OpenGL, consulte a documentação oficial:

- [Pygame Documentation](https://www.pygame.org/docs/)
- [OpenGL Documentation](https://www.opengl.org/documentation/)