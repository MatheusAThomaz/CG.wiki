É interessante notar algo sobre como o Unity lida com triângulos.
Sempre que se tem um Mesh é necessário identificar todos os triângulos dizendo quais pontos formam cada.
Para fins de salvar processamento, o Unity verifica quais triângulos do mesh tem seus vértices mapeados no sentido horário (existe diferença entre declarar um triangulo com os pontos P1,P2,P3 e P1,P3,P2) e apenas estes triângulos são devidamente processados (Um processo chamado de Culling). A ideia é que os triangulos no sentido horario estão na frente do objeto. Se voce girar o objeto 180 graus no eixo y, ele ficará de costas para você, e aqueles mesmos 3 pontos do triangulos que estavam no sentido horario, agora estão no sentido anti-horario. Então os triangulos que estão no sentido horario estão na frente do objeto e devem ter suas texturas executadas, mas os que estão no sentido anti-horario estão atras do objeto e portanto não serão vistos, e seria desperdicio de processamento executar qualquer operação nestes triângulos.

Essa propriedade pode ser vista no modelo do canhão. Bem na ponta do canhão há triangulos no sentido anti-horario, e é possível perceber uma espécie de "buraco" no canhão. O Unity reserva aquele espaço para o triangulo mas não faz mais nada alem disso, então fica um espaço vazio.

Edit: Não é mais possível observar isso já que desativamos o Culling e agora todos os triângulos são processados normalmente, mas é possível observar esse comportamento bizarro na imagem abaixo.

![](https://i.imgur.com/wqTZnUO.png)