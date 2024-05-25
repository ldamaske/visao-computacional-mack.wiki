## Membros
| Nome | RA |
| ----------- | ----------- |
| Lucas Damasceno da Cunha Lima | 10389222 |
| Thiago Aidar Figueiredo | 10389723 |

## Non Photorealistic Rendering e Toon Shading

Non Photorealistic Rendering ou NPR, é a área que consiste em estilizar as renderizações de maneira específica, de forma que os objetos não pareçam ser de nossa realidade. Uma técnica que entra neste escopo é a de _toon shading_.
_Toon shading_ é uma técnica de renderização NPR que sombreia objetos com cores constantes e bem delineadas, como se fossem desenhos ao invés de objetos do "mundo real". 

Na figura abaixo é possível visualizar o que se pode obter aplicando a técnica de _toon shading_. A imagem do lado esquerdo mostra uma arma de raio com iluminação difusa e especular comum, já o lado direito mostra uma versão equivalente com a técnica _toon shading_ aplicada.

<img alt="Toon Shading" src="https://developer.download.nvidia.com/CgTutorial/elementLinks/fig9_3.jpg" width="500" class="center">

Na maioria dos casos, a iluminação é usada para dar a um objeto uma aparência realista e sombreada. No entanto, para o toon shading, o objetivo é reduzir a variação no sombreamento.

O _toon shader_ tem três componentes principais:

* O _diffuse shading_ precisa ser representado por apenas dois valores: um para regiões claras e outro para regiões escuras.
* Os _specular highlights_ precisam ser identificados e representados como uma única cor quando sua intensidade for suficientemente alta.
* Os objetos precisam ser delineados para completar a aparência de desenho animado.

## Semelhanças e diferenças entre toon shading, Gouraud Shading e Phong Shading

Uma semelhança entre técnicas de Gouraud _shading_, Phong _shading_ e de _toon shading_ é que todas são técnicas utilizadas em computação gráfica para simular a iluminação de superfícies em gráficos 3D.

Em relação a suas diferenças, o Gouraud _shading_ calcula a iluminação por cada vértice (_Vertex Shader_) e o Phong _shading_ faz os cálculos por cada _pixel_ (_Fragment Shader_).
Portanto, o sombreamento Gouraud calcula a luz para os vértices de uma primitiva e interpola a luz para os fragmentos cobertos pela primitiva. Com o sombreamento Phong, a luz é calculada separadamente para cada fragmento.

Em conclusão, o _toon shading_ também é uma técnica para simular a iluminação, porém como vimos anteriormente, ela se dedica em sombrear os objetos com cores constantes e bem delineadas de forma que os objetos fiquem cartoonizados.

### Imagem de comparação entre as ténicas de iluminação
<img alt="Comparação entre as técnicas de iluminação" src="https://i.ytimg.com/vi/dHfu3VkoZ5U/maxresdefault.jpg" width="750" class="center">


## Referências
* [The Cg Tutorial - Chapter 9](https://developer.download.nvidia.com/CgTutorial/cg_tutorial_chapter09.html)
* [Computação Visual - Aula de Shaders/Iluminação](https://profkishimoto.github.io/compvis07g-2024-1/#-semana-14-0905-)
* [Phong, Gouraud, Flat, and Toon shading in OpenGL](https://www.youtube.com/watch?app=desktop&v=dHfu3VkoZ5U)