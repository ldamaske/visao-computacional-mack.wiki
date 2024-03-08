## Membros
| Nome | RA |
| ----------- | ----------- |
| Lucas Damasceno da Cunha Lima | 10389222 |
| Thiago Aidar Figueiredo | 10389723 |

## **Formato escolhido: PNG**

_Sabendo disso, escolha um formato de arquivo de imagem e descreva como o conteúdo do arquivo é organizado. Na descrição, detalhe as principais seções do formato de arquivo de imagem escolhido._

### Descrição geral:
O formato Portable Network Graphic Format (PNG), de tipo bitmap, suporta de 1 a 48 bits de cores, possuindo a variante LZ77 de compressão e tamanho máximo de 2Gx2G pixels por imagem. É usado para armazenar e transmitir imagens bitmapped, não permite múltiplas imagens por arquivo e tem big-endian como formato numérico.

### Estrutura do formato PNG:

Um arquivo em formato PNG consiste em uma assinatura de identificação de 8 bytes seguidos de 3 ou mais chunks de dados. Os dados neste formato são lidos de forma serial do começo ao final, tornando sua estrutura ideal para protocolos de transmissão de dados e networking. A assinatura consiste de 8 bytes de comprimento que contém os valores 89, 50, 4E, 47, 0D, 0A, 1A e 0A ('\211PNG\r\n\032\n"). Esses bytes permitem a identificação do stream de dados, como o tipo PNG e problemas de transferência. Existem quatro chunks padrões, também, denominados critical chunks, que devem ser considerados em todos programas de leitura e escrita de arquivos PNG. Estes chunks são:
* Header Chunk (IHDR):
	Contém informações básicas sobre os dados da imagem e deve aparecer como primeiro chunk, não podendo ser utilizado em outras posições e repetido, na stream de dados do PNG .
* Palette Chunk (PLTE):
	Contém os dados sobre a mapeação de cores (colormap) associada com os dados da imagem. Este chunk estará presente antes do IDAT caso a imagem utilize uma paleta de cores, caso contrário, não estará presente.
* Image Data Chunk (IDAT):
	Contém informações sobre os dados da imagem e múltiplos chunks de imagem podem ocorrer na stream de dados. Estes devem estar em ordem contínua.
* Image Trailer Chunk (IEND):
Contém a marcação do final da stream de dados do arquivo PNG, sendo o último chunk do arquivo.

Dessa maneira, todo arquivo PNG conterá obrigatoriamente uma assinatura e os chunks IHDR, IDAT e IEND. O PLTE só será utilizado caso a imagem contenha uma paleta de cores e é possível a ocorrência de múltiplos IDATs para imagens grandes. Também há chunks opcionais chamados de ancillary chunks, que são recomendados mas podem ser ignorados por leitores e escritores de arquivos PNG. O conjunto de critical chunks e ancillary chunks, definidos na especificação PNG, são chamados de standard chunks. É mantido pela comunidade uma lista de chunks adicionais, os special-purpose public chunks e aplicações podem definir seus próprios private chunks para seus propósitos.

## Desafio opcional
_Desenvolva um programa em C que lê o conteúdo de um arquivo no formato da imagem escolhida por você e exibe todas as informações do arquivo (assinatura, cabeçalho, dados, etc.) em modo texto._

O código do desafio opcional está disponível neste [link](https://github.com/staplestable/visao-computacional-mack/tree/main/atividade3). Após a leitura de um arquivo PNG (“RAPOSA.PNG” disponível no repositório), foi gerado o arquivo de texto “image_data.txt”, que contém a representação da imagem em hexadecimal em texto. Na primeira linha, está contida a assinatura de PNG e em seguida estão os chunks, que estão dispostos por tipo de chunk, seu tamanho, dados e CRC. Para acessar o arquivo de texto gerado, clique [aqui](https://github.com/staplestable/visao-computacional-mack/blob/main/atividade3/build/image_data.txt).

## Desafio opcional++

_Incremente o programa do desafio anterior, de forma que o programa exiba a imagem (pixels) na tela._

Para a implementação desse exercício, utilizamos as bibliotecas stb_image.h, GLFW e GLAD. GLFW é uma biblioteca escrita em C para OpenGL. Como há muitas implementações diferentes de drivers OpenGL, não sabemos as posições da maioria das funções durante a compilação, estas precisam ser consultadas pelo programador no momento da execução. O GLAD nos ajuda a achar as funções e armazená-las em ponteiros para seus usos. Após abrir a imagem com a biblioteca stb_image, utilizamos a função glTexImage2D() para usar a imagem como textura de um retângulo que resulta na exibição no Image Viewer.


### Imagem 1: Raposa.png no Image Viewer
![image](https://github.com/staplestable/visao-computacional-mack/assets/88636387/ada34790-575d-4fb4-930d-e7a7b2356f1a)
Fonte: Própria

## Referências:
* MURRAY, James D.; VANRYPER, William. Encyclopedia of graphics file formats. Sebastopol: O'Reilly, 1996.
* https://progbook.org/png.html (Acesso em: 07/03/2024)
* http://vision.ime.usp.br/~cejnog/librealsense/examples/third_party/stb_image.h (Acesso em 08/03/2024)
* https://learnopengl.com/ (Acesso em: 08/03/2024)
* https://registry.khronos.org/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml (Acesso em: 08/03/2024)