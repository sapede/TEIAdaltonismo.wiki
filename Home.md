# Geração de imagens corrigidas para daltônicos

### Objetivo do trabalho
<p>Utilizar-se de uma rede de deep learning para gerar imagens com as correções de cores necessárias para que uma pessoa com deficiência na visualização de cores tenha meno dificuldade.
</p>

### Introdução
<p>Aproximadamente 4,5% de toda a população mundial [1] possuí algum nível de deficiência na visualização de cores, mais conhecido como daltonismo. Esta perturbação tem normalmente origem genética, mas pode também resultar de lesão nos olhos, ou de lesão de origem neurológica. Essa deficiência gera inúmeros problemas para o portador, que muitas das vezes não sabe que a possuí.
</p>

<p>A dificuldade gerada na diferenciação do verde e do vermelho é a mais comum, visto isso o artigo "Traffic light detection for colorblind individuals"[2] resolveu o problema da identificação dos semáforos com um algoritmo que na sua base possuí 22 templates para a comparação e identificação se o semáforo está verde ou vermelho. Por ter sido utilizado um método que não utiliza inteligência artificial ele se torna mais rígido, portanto se surgir algum tipo semáforo que não está na base de dados, o programa não conseguira identificar, limitando então a solução do problema.
</p>

<p>Já no artigo "Efficient Edge-Services for Colorblind Users"[3] ele sugere um algoritmo para corrigir o contraste, saturação e brilho de cada pixel dependendo de quantos pixels vermelhos e verdes existem na imagem. O que gera um resultado bom para a correção das imagens mas ainda é algo rígido, pois para um daltônico a identificação das cores podem ter fatores externos que influenciam, como a distância do objeto e a textura que nesse caso não é levado em consideração.
</p>
<p>A solução feita pelo artigo "Deep Visual Sharing with Colorblind"[1] é utilizar-se de deep learning para que com uma imagem de entrada a rede gere uma imagem binocular, para que possa ser construído um óculos que simule essa correção que a rede encontrou.
</p>
<p>O artigo "Deep Learging"[4] traz um panorama geral do que é deep learning e de seus benefícios junto com uma visão técnica. Os métodos de Deep Learning são baseados em um conjunto de algoritmos métodos de aprendizado de máquina que tentam modelar abstrações de alto nível de dados usando um grafo profundo com várias camadas de processamento, compostas de várias transformações lineares e não lineares.</p>

### Obtenção dos Dados
<p>Foi utilizado o algoritmo em python do google-images-download[5] para baixar imagens aleatórias do google com os seguintes temas: arco iris, cidade, escala de cores, paisagem e objetos. Com o objeto de utilizar imagens com muita variação de cores.</p>

<p>Com as imagens baixadas utilizou-se do algoritmo daltonize[6] o qual foi baseado no algoritmo do site oficial[7] que possibilita corrigir uma imagem para os 3 tipos de daltonismo(Protanopia, Deuteranopia, 
 Tritanopia) gerando então uma nova imagem com as cores de cada pixel alterada para uma cor que a pessoa possa identificar os elementos em tela. Esse script escrito em python tem como objetivo realizar algumas convoluções com Kernel fixos que possibilitam a correção da imagem.</p>



<p>Imagem Original</p>

![Imagem Original](https://i.imgur.com/6aVPzMB.png)

<p>Imagem corrigida Deuteranopia</p>

![Imagem corrigida Deuteranopia](https://i.imgur.com/FVgi48u.png)

<p>Imagem corrigida Protanopia</p>

![Imagem corrigida Protanopia](https://i.imgur.com/kMKl4I0.png)

<p>Imagem corrigida Tritanopia</p>

![Imagem corrigida Tritanopia](https://i.imgur.com/CshRswC.png)


### Métodologia
<p>Para esse projeto foi utilizado o framework Keras, o qual é um módulo do TensorFlow, essa aplicação é aplamente utilizada para criação de redes deep learning pela sua simplicidade de fazer um modelo do zero, ou até mesmo utilizar-se de transfer learning.</p>

### Modelagem da rede
<p>Para esses dados foi criado primeiramente uma rede(modelo 1) com uma camada convolucional com entrada de (300,300,3) e 32 filtros, uma camada Flatten, mais uma densa com 270000 neurôrios e como camada de saída foi adicionada um Reshape para converter o vetor de 270000 posições em uma imagem de (300,300,3). Porém esse modelo inicial tornou-se inviavél visto o número de parâmentros a se calcular, na casa de bilhões, utilizando então mais de 25GB de memória RAM.</p>

<p>Com a inviabilidade desse model, foi criado um novo(modelo 2) com as entradas e saídas alteradas para (50,50,3), possibilitanto então o trinamento da rede, já que os parâmentros a serem calculados abaixam para aproximadamente 90 milhões. Para utlizar esse modelo e treina-lo, foi realizado data augmentation e redimensionamento, após isso havia 1000 amostras. Com isso iniciou-se o treinamento da rede, algum tempo depois a rede estava com overfitting, devido a baixa quantidade de dados, e a pequena variadade de imagens.</p>

<p>A estratégia utilizada para corrigir isso foi utilizar uma base de dados que o próprio framework do Keras dispolibiliza, o dataset cifar100 e cifar10 , os quais cada um possuí 50000 imagens para treino e 10000 para test. Mas para utilizar essas figuras foi necessário alterar as entradas e saídas do modelo(modelo 3) para (32,32,3). Após isso inicio-se o treinamento com as duas base de dados. A imagem resultante da rede corrigia as cores com uma precição muito aceitavél, porém a imagem estava sendo gerada com muito ruído.</p>

<p>Em comparação com esse primeiro modelo, foi criado um segundo(modelo 4) utilizando transfer learning, no caso a rede dispolivél no Keras, a resnet. Mas como o esperado de múltiplas convoluções muita informação era perdida, gerando então uma imagem completamente diferente do esperado, sem informação alguma.</p>

<p>Outra tentativa feita com o intuito de melhorar os resultados foi utilizar do modelo 3 como entrada de uma segunda copia do mesmo modelo, treinando então somente a copia. Entretando a precição diminuiu bastante, portanto a rede que obteve os melhores resultado foi o modelo 3.</p>



### Referências Bibliográficas:

1. Deep Visual Sharing with Colorblind (2019) https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8676282
2. Traffic light detection for colorblind individuals (2017) https://ieeexplore.ieee.org/abstract/document/8257737
3. Efficient Edge-Services for Colorblind Users (2006) http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.76.3771&rep=rep1&type=pdf
4. Deep Learging (2015) https://www.cs.toronto.edu/~hinton/absps/NatureDeepReview.pdf
5. https://github.com/hardikvasa/google-images-download
6. https://github.com/joergdietrich/daltonize/blob/master/daltonize.py
7. http://www.daltonize.org/
8. https://drive.google.com/open?id=1gPUpmndPtAy1_1VcyAehjH1fOIAsNCcl
9. https://keras.io/


