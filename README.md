ÉLYS | Formulário de cadastro

Página de cadastro com validação de CPF, máscaras automáticas nos campos e uma animação de pétalas de sakura que reage ao mouse e ao clique. Projeto desenvolvido no Desafio 2 do Programa Trilhas.

✨ Funcionalidades
Campos de nome completo, CPF, e-mail, sexo, celular e aceite dos termos de cadastro.
Máscara de CPF: formata automaticamente enquanto a pessoa digita (000.000.000-00).
Máscara de celular: aceita telefone com 10 ou 11 dígitos, no formato (00) 00000-0000.
Validação de CPF: confere os dígitos verificadores e rejeita números inválidos ou repetidos, como 111.111.111-11.
Mensagens de retorno: avisa quando o CPF é inválido e confirma quando o cadastro é concluído.
Animação de pétalas de sakura, feita com a API Canvas:
pétalas caem continuamente pela tela, levadas por um vento que muda de direção;
ao clicar, uma explosão de pétalas aparece no ponto do clique;
ao mover o mouse, ele deixa um rastro de pétalas.
Layout responsivo, que se adapta a computadores e celulares.
🛠️ Tecnologias utilizadas
HTML5: estrutura e formulário.
CSS3: estilização, efeito de vidro no cartão (backdrop-filter) e responsividade.
JavaScript: máscaras, validação do CPF e animação em Canvas.
Google Fonts: Playfair Display e DM Sans.
📁 Estrutura do projeto
├── index.html        # estrutura da página e do formulário
├── csscadastro.css   # estilos
├── jscadastro.js     # máscaras, validação e animação
└── sakuraa.jpeg      # imagem de fundo
▶️ Como executar
Clone o repositório:
bash
git clone https://github.com/bellvieiira/tela-de-cadastro.git
Abra a pasta do projeto.
Dê dois cliques no arquivo index.html para abrir no navegador.

Não é preciso instalar nada. As imagens e os arquivos CSS e JS precisam ficar na mesma pasta do HTML.

ℹ️ Observação

Este é um projeto de estudo apenas de front-end. Os dados digitados no formulário não são enviados nem armazenados em nenhum servidor: ao concluir o cadastro, o formulário é apenas limpo.

👩‍💻 Autora

Isabelle Vieira

GitHub: @bellvieiira
LinkedIn: Isabelle Vieira
