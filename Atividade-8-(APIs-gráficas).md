# Pesquisa sobre OpenGL

| Nome | RA |
| ----------- | ----------- |
| Lucas Damasceno da Cunha Lima | 10389222 |
| Thiago Aidar Figueiredo | 10389723 |

## Descrição da API gráfica

Para esta pesquisa utilizamos da Open Graphics Library (OpenGL), API utilizada para renderizar imagens 2D e 3D, podendo interagir com a GPU para acelerar o processo. A API foi lançada em junho de 1992 pela Silicon Graphics, Inc e hoje é mantida sem fins lucrativos pelo consórcio Khronos Group.
O OpenGL é multiplataforma, devido a vínculos a outras linguagens como WebGL,WGL,GLX e CGL. A API fornece apenas a renderização de imagens, dependendo de bibliotecas externas para a entrada de dados e áudio. Desde 2017 o OpenGL não recebe mais atualizações para o desenvolvimento de outra API gráfica, o Vulkan API. 

## Pipelines da API

A pipeline gráfica é representada de forma abstrata pelos desenvolvedores da API da seguinte maneira:

![pipeline](https://github.com/staplestable/visao-computacional-mack/assets/88636387/e0d34eab-4076-4f25-95d3-9ea0d59e87fb)

Fonte: [LearnOpenGL](https://learnopengl.com/Getting-started/Hello-Triangle)

A princípio, temos dois estágios principais da pipeline gráfica:
* Vertex Shader: É o primeiro estágio da pipeline, opera em cada vértice individualmente dos objetos renderizados. Sua principal função é transformar coordenadas de vértices do espaço de objeto para o espaço da tela.

* Fragment Shader: É o último estágio de shader da pipeline, opera em cada fragmento gerado pela rasterização das primitivas. Sua principal função é calcular a cor de cada fragmento, que será finalmente renderizado na tela. Também pode realizar operações como texturização, cálculos de iluminação por pixel, mistura de cores, entre outros.

Há outros estágios programáveis e opcionais como Geometry Shader, estágio responsável por realizar operações de geometria em nível primitivo, como subdivisão de primitivas, criação e descarte de novas primitivas, entre outros. Essas etapas seguem a ordem ilustrada pela imagem mostrada anteriormente e possuem funções e aplicações distintas que podem influenciar na imagem final que será renderizada.

No diagrama a seguir, podemos ver os estágios que são programáveis e obrigatórios que estão em azul como Vertex Shader e os que são programáveis e opcionais, ilustrados em azul com borda de traços. Os estágios dourados são operações que irão ser executadas automaticamente pela pipeline gráfica.

![RenderingPipeline](https://github.com/staplestable/visao-computacional-mack/assets/88636387/1418c45d-bea8-473f-9929-3f6f6ac50b84)

Fonte: [Khronos](https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview)

## Linguagens de shading

OpenGL suporta várias linguagens de shading, sendo as principais: GLSL e Cg. A GLSL é a linguagem padrão da linguagem e se assemelha à linguagem C. Outra linguagem de shading que pode ser utilizada é o Cg, desenvolvido pela Nvidia, que permite sua utilização em OpenGL e DirectX. Outras linguagens de shading podem ser utilizadas com OpenGL, caso convertidas para GLSL, como HLSL da Microsoft.

## Um exemplo de código que demonstra o uso da API (pode ser um "Hello, World!" gráfico – renderizar um triângulo na tela);

Repositório do GitHub: [Código no GitHub](https://github.com/staplestable/visao-computacional-mack/tree/main/atividade8)

Nesta aplicação foi utilizada a biblioteca GLFW com OpenGL.

## Um exemplo de código de shader suportado pela API
* Vertex Shader

```
#version 330 core
layout (location = 0) in vec3 aPos;

void main(){
    gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
}
```

* Fragment Shader

```
#version 330 core
out vec4 FragColor;

void main(){
    FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);
}
```

## A descrição de um exemplo de aplicação que usa a API.

Um motor gráfico de jogos usa APIs gráficas como OpenGL para renderizar os objetos 3D e imagens do jogo na tela, é responsável pela simulação da física e outras regras que são aplicadas nos objetos e personagens. 

Hoje em dia, temos até motores gráficos que dispõem de ferramentas para a criação e design dos mapas, modelagem 3D e animações. Podemos ver como exemplo, o popular motor gráfico Source 2.

Source 2 é um motor gráfico desenvolvido pela Valve Corporation como sucessor da Source. Foi anunciada em 2015, com o primeiro jogo a usá-lo, Dota 2, sendo portado a partir do motor original no mesmo ano. Desde então, Artifact, Dota Underlords e Half-Life: Alyx foram desenvolvidos através dela. 

## Referências utilizadas na atividade:
* https://learnopengl.com/Getting-started/Hello-Triangle
* https://en.wikipedia.org/wiki/OpenGL
* https://www.khronos.org/opengl/
* https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)
* https://en.wikipedia.org/wiki/High-Level_Shader_Language
* https://developer.nvidia.com/cg-toolkit
* https://pt.wikipedia.org/wiki/Source_2
* https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview



