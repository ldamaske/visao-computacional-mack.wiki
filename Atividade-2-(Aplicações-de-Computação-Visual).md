## Introdução

Neste _post_ iremos abordar um pouco sobre as subáreas da Computação Visual e demonstrar alguns exemplos de suas aplicações.

## Computação Gráfica

Computação Gráfica é a subárea da Computação Visual responsável pela geração de imagens e arte visual com o auxílio de computadores. O termo pode ser usado para se referir a representação e manipulação de dados de imagens em um computador ou as tecnologias e métodos que são usados para efetuá-los.

Um exemplo de aplicação é a criação de interfaces gráficas para usuários ou _Graphical User Interface_ (GUI) onde imagens, ícones, objetos gráficos e menus são usados em conjunto para realização de um ambiente amigável para que a experiência do usuário no software em geral e/ou em ferramentas específicas sejam mais fáceis e agradáveis.

No processo de design dessas interfaces gráficas é preciso pensar bastante no sistema da aplicação, e no melhor jeito em que os seus elementos devem ser organizados e distribuídos na tela. É importante que essas distribuições atendam todas as funcionalidades requeridas, satisfazendo os objetivos, restrições do projeto e ao mesmo tempo se preocupando com a estética geral. O design de um produto é, geralmente, um dos fatores que mais influencia na aceitação do _software_ no mercado.


## Visão Computacional

Visão Computacional é a subárea da Computação Visual responsável pela descrição precisa de imagens a partir de seu reconhecimento automático por uma máquina. Uma das aplicações de visão computacional que ganhou destaque nos últimos anos foram os carros autônomos. Estes utilizam sensores e câmeras para identificar os arredores do veículo e tomar decisões quanto aos seus movimentos. A tecnologia se baseia em navegação, planejamento de um caminho e percepção.

A navegação consiste no uso de mapas para definir os possíveis caminhos para o trajeto entre origem e destino, principalmente com o uso de navegação híbrida. O planejamento de um caminho ocorre pela definição de uma sequência de segmentos dentro de um mapa que ligam a origem ao destino. Nesta etapa podem ser utilizados diferentes métodos para decidir por um caminho ótimo como grafos e técnicas de otimização.

A percepção do ambiente é fundamental para o funcionamento desta tecnologia, evitando possíveis colisões com objetos em seu trajeto. Dados obtidos pelo uso de câmeras, sensores, GPS, áudio e etc. são utilizados como entradas para uma rede neural (ANN), que a partir dos inputs determina as trajetórias dos objetos para determinar futuros movimentos.  Existem também, por exemplo, outras alternativas de aplicações para a percepção do ambiente, como _Detection and Tracking of Moving Objects_ (DATMO) para lidar com obstáculos no percurso e sistemas e _vision only_ da Tesla que substituiu o uso de sensores ultrassônicos por câmeras.

Carros autônomos também  utilizam de sistemas de monitoramento para identificar quão atento o motorista está. Uma das maiores dificuldades desta tecnologia é prever o comportamento de outros, o que traz a importância do monitoramento do motorista, que, apesar de não precisar estar ao volante o tempo inteiro, deve estar preparado para eventuais falhas. 

## Processamento de Imagens

Processamento de Imagens é a subárea da Computação Visual responsável em processar imagens digitais por meio de um algoritmo através de um computador. Entre suas aplicações, está a detecção facial, tecnologia que já está presente no âmbito comercial em setores de entretenimento e segurança. Um dos exemplos que mais se destaca é a sua utilização como ingresso para os jogos de futebol na Allianz Arena (estádio da Sociedade Esportiva Palmeiras).

A aplicação de detecção facial engloba técnicas de segmentação, extração  e verificação de faces dentro de uma determinada área de atuação. O método geral usufrui de características faciais, sendo elas, o tom da pele, curvatura, formato do rosto e suas características gerais (como olhos, boca, etc.).

Ao reconhecer uma face, o dispositivo determina as dimensões faciais e extrai as informações da imagem obtida pelo sensor de imagem. É preciso, antecipadamente, extrair as variedades de tons de pele das amostras para então criar um filtro de tons que será usado para filtrar somente as formas morfológicas do rosto. E então, após a remoção de cores da imagem usando o filtro, é obtido as bordas e morfologia da face que será posta em análise. Por fim, os componentes de um rosto e suas dimensões são utilizados para o reconhecimento facial.

## Referências

* [Wikipedia - Digital Image Processing](https://en.wikipedia.org/wiki/Digital_image_processing)
* [Wikipedia - Computer Graphics](https://en.wikipedia.org/wiki/Computer_graphics)
* [Geekforgeeks - Computer Graphics](https://www.geeksforgeeks.org/computer-graphics-2/)
* [Wikipedia - Computer Vision](https://pt.wikipedia.org/wiki/Vis%C3%A3o_computacional)
* [IBM - O que é Computer Vision](https://www.ibm.com/br-pt/topics/computer-vision)
* [Wikipedia - Self-driving car](https://en.wikipedia.org/wiki/Self-driving_car)
