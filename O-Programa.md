**Rodando o programa**

Uma vez que o projeto está aberto, apenas clique no botão com um triângulo (quando o botão ficar azul significa que está rodando).
![imagem](https://i.imgur.com/0Esr3lw.png)

Quando o programa estiver rodando, mude para a visão da cena:
![imagem](https://i.imgur.com/bBCaBeg.png)

E clique duas vezes no objeto que deseja selecionar (Escolha entre MeshCreator and MeshCreator2):
![](https://i.imgur.com/b2oIpfe.png)

OBS: Pode ser que haja uma borda alaranjada aleatoriamente sobrepondo o objeto. Quando o shader modifica os vértices do objeto ele não modifica a ferramenta de seleção da UI, portanto os vértices mudam mas o outlining de seleção do objeto (que é criado por default pelo Unity) continua na posição original do objeto. Tanto que se você remover a seleção do objeto, clicando em outro objeto, esse outlining deve desaparecer.


**Visualização e Testes**

Para visualizar o objeto: pressionando Alt, utilize os botões do mouse.
- Botão direito para rotacionar a câmera (Padrão do Unity)
- Botão esquerdo para aproximar ou distanciar a câmera (Padrão do Unity)

Para alterar as propriedades do Shader, basta abrir o menu drop down do material presente no objeto selecionado:
![image](https://i.imgur.com/Xh5MneH.png)
![image](https://i.imgur.com/G6bJgrJ.png)

Basta se divertir mudando os valores de posição, escala e rotação.

Para efeitos de comparação, é possível utilizar as propriedades que foram implementadas pelo próprio Unity, basta acessar o menu do Transform do objeto no canto superior direito:
![imagem](https://i.imgur.com/h8UVjJK.png)