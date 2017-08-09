[Redesenhamos](https://github.com/erijonhson/si1-disque-saude-backend/issues/2) o diagrama de classes da seguinte maneira. 

![Diagrama Model Melhorado](http://i.imgur.com/6NI7Ju1.png)

Note nas relações bidirecionais em destaque, tais como um Comentário faz parte de uma Queixa que, por sua vez, tem um conjunto de Comentários. Um Cidadão é morador de um Endereço que, por sua vez, é morada para um conjunto de Moradores (Cidadãos). Assim por diante. 
Para ser mais assertivos, mostramos abaixo que as estruturas internas são, de fato, conjuntos (Set) da coleção de java. 