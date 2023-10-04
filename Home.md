# Visualização do Sistema Solar

Esta documentação fornece uma visão geral de um script em Python que utiliza a biblioteca OpenGL para criar uma visualização 3D do sistema solar. O script demonstra o uso de shaders, texturas e transformações 3D para renderizar corpos celestes e suas órbitas.

## Pré-requisitos
Certifique-se de ter as seguintes bibliotecas instaladas:
- **glfw**: Uma biblioteca multiplataforma para criar janelas com contextos OpenGL e receber entrada e eventos.
- **OpenGL**: Uma API gráfica e de computação multiplataforma.
- **Pillow (PIL)**: Uma biblioteca Python de manipulação de imagens que adiciona capacidades de processamento de imagem ao seu interpretador Python.

## Instalação
Você pode instalar as bibliotecas necessárias usando `pip`:
```bash
pip install glfw PyOpenGL Pillow
```

## Visão Geral do Código
### Importação de Bibliotecas
```python
import glfw
import glm
from OpenGL.GL import *
import ctypes
import numpy as np
from OpenGL.GL.shaders import compileProgram, compileShader
from PIL import Image
```

### Código dos Shaders
O script define o código do vertex shader e do fragment shader para renderizar os objetos 3D.

### Inicialização
```python
if not glfw.init():
    raise Exception("Erro")

janela = glfw.create_window(800, 600, "Sistema Solar", None, None)
glfw.make_context_current(janela)
```

### Criação de Corpos Celestes e Texturas
O script define os vértices e faces para diferentes corpos celestes (por exemplo, Sol, Mercúrio, Vênus) e carrega imagens de textura correspondentes.

### Configuração do OpenGL
```python
glEnable(GL_DEPTH_TEST)
glEnable(GL_BLEND)
glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)
```

### Loop Principal de Renderização
O script entra em um loop onde ele renderiza continuamente os objetos do sistema solar. Ele manipula a visualização da câmera, aplica transformações e vincula texturas aos corpos celestes.

### Entrada do Usuário
O script permite que o usuário feche a janela pressionando a tecla 'X'.

## Como Executar
1. Certifique-se de ter as bibliotecas necessárias instaladas.
2. Salve o código fornecido em um arquivo Python (por exemplo, `sistema_solar.py`).
3. Coloque as imagens de textura (por exemplo, `sol.jpg`, `Mercurio.jpg`, etc.) no mesmo diretório do arquivo Python.
4. Execute o script usando um interpretador Python.
5. A janela será aberta, exibindo a visualização 3D do sistema solar.
6. Pressione 'X' para fechar a janela.

**Nota**: Certifique-se de que os arquivos de imagens de textura estejam presentes no mesmo diretório do script Python e tenham os nomes de arquivo corretos referenciados no script (por exemplo, `sol.jpg`, `Mercurio.jpg`, etc.).

Sinta-se à vontade para modificar o script e as texturas para aprimorar ou personalizar a visualização do sistema solar de acordo com suas preferências.