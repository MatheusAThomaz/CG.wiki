**Rodando o programa**

Uma vez que o projeto está aberto, apenas clique no botão com um triângulo (quando o botão ficar azul significa que está rodando).
![imagem](https://i.imgur.com/Q3wDnPB.png)

Quando o programa começar a rodar os objetos aparecerão na tela e você estará na visão padrão do "jogo", onde estarão ativas as funcionalidades do projeto.
![](https://i.imgur.com/T26g1Te.png)

Para acessar as funcionalidades padrões do próprio editor do Unity (desnecessário para a avaliação do projeto), mude para a visão da cena:
![imagem](https://i.imgur.com/9YM7gXD.png)

**Visualização e Testes**

Dentro da janela "Game":
- Clique e arraste para movimentar a câmera/mudar a visualização (apenas rotaciona no eixo Y).
- Pressione a tecla Z no teclado para resetar a rotação para 0 graus.
- Pressione a tecla X no teclado para setar a rotação para 180 graus.

Dentro da janela "Scene" (desnecessário para a avaliação do projeto), para visualizar o objeto, enquanto pressiona Alt, use:
- Botão direito para rotacionar a câmera (Padrão do Unity)
- Botão esquerdo para aproximar ou distanciar a câmera (Padrão do Unity)

Para alterar as propriedades dos Materials, selecione um objeto clicando no nome dele (os quatro objetos tem seus nomes iniciados com MeshCreator). E a direita embaixo deve aparecer um menu drop down do material presente no objeto selecionado:
![image](https://i.imgur.com/vodciu5.png)
![image](https://i.imgur.com/YYByirf.png)

Basta se divertir mudando a cor do material e os valores de posição, escala e rotação. Também é possível mudar a cor da luz incidente e o brilho do material. O ideal seria não mexer nos valores das variáveis "Distortion" e "Distortion offset", mas o mesmo foi utilizado para causar o efeito de curva na cerca (essas variáveis são usadas para alterar as coordenadas dos vértices).

Para efeitos de comparação, é possível utilizar as propriedades que foram implementadas pelo próprio Unity, basta acessar o menu do Transform do objeto no canto superior direito:
![imagem](https://i.imgur.com/Gn3dLOi.png)