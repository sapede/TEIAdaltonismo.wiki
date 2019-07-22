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


### Referências Bibliográficas:

1. Deep Visual Sharing with Colorblind (2019) https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8676282
2. Traffic light detection for colorblind individuals (2017) https://ieeexplore.ieee.org/abstract/document/8257737
3. Efficient Edge-Services for Colorblind Users (2006) http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.76.3771&rep=rep1&type=pdf
4. https://github.com/joergdietrich/daltonize/blob/master/daltonize.py


