# Documentacao do Formulario de Contato

Projeto criado por Codex, assistente de programacao da OpenAI.

Este projeto e um formulario de contato feito apenas com HTML e CSS. Ele nao usa JavaScript, banco de dados ou backend.

## Arquivos do projeto

- `index.html`: contem a estrutura da pagina e os campos do formulario.
- `styles.css`: contem toda a aparencia visual da pagina.
- `DOCUMENTACAO.md`: este arquivo, com a explicacao do projeto.

## Como abrir

1. Abra a pasta `teste codex` na Area de Trabalho.
2. De dois cliques no arquivo `index.html`.
3. O formulario sera aberto no navegador.

## O que o formulario tem

O formulario possui os seguintes campos:

- Nome completo
- E-mail
- Telefone
- Assunto
- Mensagem

Tambem possui um botao para alternar entre modo claro e modo escuro.

O formulario aparece em formato de pop-up depois de 5 segundos na pagina.

Tambem existe uma area lateral com informacoes de contato, como e-mail, telefone e horario de atendimento.

## Como o HTML funciona

O arquivo `index.html` organiza o conteudo da pagina.

Ele cria:

- O titulo "Entre em contato".
- Um texto curto de apresentacao.
- Uma lista com informacoes de contato.
- Uma tela inicial simples enquanto o pop-up ainda nao apareceu.
- O formulario com campos para o usuario preencher.
- Um controle para trocar entre modo claro e modo escuro.
- Um botao para enviar a mensagem.

Cada campo tem uma `label`, que e o texto que identifica o campo. Isso ajuda na leitura e tambem melhora a acessibilidade.

## Como o CSS funciona

O arquivo `styles.css` deixa o formulario bonito e responsivo.

Ele controla:

- Cores da pagina.
- Tamanho e espacamento dos elementos.
- Bordas e sombra do bloco principal.
- Estilo dos campos de texto.
- Cor e efeito do botao.
- Cores diferentes para o modo claro e o modo escuro.
- A animacao que mostra o pop-up depois de 5 segundos.
- Adaptacao do layout para telas menores, como celulares.

## Como funciona o pop-up

O pop-up tambem foi feito sem JavaScript.

No CSS, o formulario com a classe `contact` comeca invisivel. Depois de 5 segundos, uma animacao chamada `show-popup` deixa o formulario visivel no centro da tela.

Ao mesmo tempo, a pagina mostra um fundo escurecido por tras do formulario usando a animacao `show-backdrop`.

## Como funciona o modo escuro

O modo escuro foi feito sem JavaScript.

No HTML existe um campo do tipo `checkbox` escondido. A etiqueta visual dele aparece como um botao escrito "Modo escuro" ou "Modo claro".

Quando esse checkbox fica marcado, o CSS detecta isso e troca as variaveis de cor da pagina. Assim o fundo, o formulario, os textos e os campos mudam para a versao escura.

## Observacao importante

O botao "Enviar mensagem" aparece na tela, mas ainda nao envia os dados para nenhum lugar.

Isso acontece porque o projeto foi feito apenas com HTML e CSS. Para receber as mensagens de verdade, seria necessario adicionar uma parte de backend ou integrar o formulario com algum servico externo.

## Como personalizar

Voce pode editar o arquivo `index.html` para trocar textos, e-mail, telefone ou opcoes de assunto.

Voce pode editar o arquivo `styles.css` para mudar cores, tamanho das letras, espacamentos e aparencia geral.
