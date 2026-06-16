# Custom Radio Buttons

Um componente de formulário interativo, moderno e responsivo focado na personalização de botões de seleção (Radio Buttons) utilizando exclusivamente HTML5 e CSS3. O projeto substitui o design padrão dos seletores nativos do navegador por blocos visuais estilizados em formato de botões de alternância (*toggle blocks*), otimizando a experiência de escolha do utilizador.

## Tecnologias Utilizadas

* HTML5: Estruturação semântica do formulário através de inputs do tipo radio (`<input type="radio">`) e suas respectivas etiquetas vinculadas (`<label>`).
* CSS3: Estilização avançada para ocultar os seletores nativos, gerenciamento de estados visuais, aplicação de bordas arredondadas e sombras discretas.
* Flexbox: Alinhamento horizontal dos blocos de seleção e centralização perfeita dos elementos circulares internos ao lado do texto.

## Funcionalidades e Técnicas Aplicadas

* Customização Completa de Input Radio: Uso da técnica de ocultação do seletor padrão combinado com o seletor irmão CSS (`input:checked + label`) para modificar inteiramente o estilo do elemento visual.
* Identificação Visual de Estado Ativo: 
  * **Opção Selecionada ("Student"):** Ganha um fundo azul sólido de alto contraste, texto em branco e um círculo interno destacado com miolo preenchido.
  * **Opção Inativa ("Teacher"):** Mantém uma estética minimalista com bordas cinzas sutis, fundo branco e texto em tom de cinza suave.
* Microinterações Fluidas: Transições suaves de cor de fundo e borda ao alternar entre as opções disponíveis.
* Layout Limpo e Destacado: Uso de Flexbox para centralização do card de opções sobre um plano de fundo azul de alta vivacidade, garantindo foco total no componente.

## Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone 
