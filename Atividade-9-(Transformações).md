## Membros
| Nome | RA |
| ----------- | ----------- |
| Lucas Damasceno da Cunha Lima | 10389222 |
| Thiago Aidar Figueiredo | 10389723 |

## O que deve ser alterado no código original para que o programa exiba um cubo de cores que ficam girando em um ou mais eixos sem parar?

A  primeira alteração a ser feita seria dimensionalizar os vértices a serem renderizados de forma que forme um cubo modificando o conteúdo do vetor “float vertices[]”. A renderização se baseia na formação de 2 triângulos para representar cada face de um cubo, desta  maneira são necessários 12 triângulos para formar 6 faces. Para cada triângulo, são necessárias 3 coordenadas que representam a posição de seus vértices para sua formação.

Os vértices neste caso, ficariam da seguinte maneira:

```

 float vertices[] = {
        -0.5f, -0.5f, -0.5f,  
         0.5f, -0.5f, -0.5f,  
         0.5f,  0.5f, -0.5f,  
         0.5f,  0.5f, -0.5f,  
        -0.5f,  0.5f, -0.5f,  
        -0.5f, -0.5f, -0.5f,  

        -0.5f, -0.5f,  0.5f, 
         0.5f, -0.5f,  0.5f, 
         0.5f,  0.5f,  0.5f,  
         0.5f,  0.5f,  0.5f,  
        -0.5f,  0.5f,  0.5f, 
        -0.5f, -0.5f,  0.5f, 

        -0.5f,  0.5f,  0.5f, 
        -0.5f,  0.5f, -0.5f,  
        -0.5f, -0.5f, -0.5f, 
        -0.5f, -0.5f, -0.5f, 
        -0.5f, -0.5f,  0.5f, 
        -0.5f,  0.5f,  0.5f, 

         0.5f,  0.5f,  0.5f,  
         0.5f,  0.5f, -0.5f,  
         0.5f, -0.5f, -0.5f,  
         0.5f, -0.5f, -0.5f,  
         0.5f, -0.5f,  0.5f,  
         0.5f,  0.5f,  0.5f, 

        -0.5f, -0.5f, -0.5f,
         0.5f, -0.5f, -0.5f, 
         0.5f, -0.5f,  0.5f,  
         0.5f, -0.5f,  0.5f, 
        -0.5f, -0.5f,  0.5f, 
        -0.5f, -0.5f, -0.5f, 

        -0.5f,  0.5f, -0.5f,
         0.5f,  0.5f, -0.5f, 
         0.5f,  0.5f,  0.5f, 
         0.5f,  0.5f,  0.5f,
        -0.5f,  0.5f,  0.5f, 
        -0.5f,  0.5f, -0.5f, 
    };

```
Para esta solução, não será necessária a array  “colors[]” para armazenar as cores dos vértices. O Fragment Shader será responsável por isto, se utilizando das coordenadas dos  vértices.

No shader abaixo, gl_FragCoord.xyz é usado para obter as coordenadas do fragmento em espaço de tela. Essas coordenadas são então normalizadas para o intervalo [0, 1], que é a faixa válida para cores RGB. Finalmente, essa cor normalizada é atribuída a FragColor. Isso resultará em uma gradiente de cor onde a posição do vértice é mapeada diretamente para a cor de saída.

**Fragment Shader**
```
#version 330 core
out vec4 FragColor;

void main()
{
	// Mapeando a posição do vértice para a cor de saída
	vec3 vertexPosition = gl_FragCoord.xyz;
	vec3 normalizedColor = normalize(vertexPosition);
    
	// Atribuindo a cor normalizada como cor de saída
	FragColor = vec4(normalizedColor, 1.0f); 
}

```

As rotações do cubo seriam realizadas pelas funções com glm_rotate já presentes no código, com a rotação de seus 36 vértices.

## Referências
* [https://github.com/profkishimoto/HelloGL](https://github.com/profkishimoto/HelloGL)
* [https://learnopengl.com/Getting-started/Hello-Triangle ](https://learnopengl.com/Getting-started/Hello-Triangle )
* [https://registry.khronos.org/OpenGL-Refpages/gl4/html/gl_FragCoord.xhtml ](https://registry.khronos.org/OpenGL-Refpages/gl4/html/gl_FragCoord.xhtml )
* [https://learnopengl.com/Getting-started/Coordinate-Systems](https://learnopengl.com/Getting-started/Coordinate-Systems)
* [https://www.opengl-tutorial.org/beginners-tutorials/tutorial-4-a-colored-cube/](https://www.opengl-tutorial.org/beginners-tutorials/tutorial-4-a-colored-cube/)
