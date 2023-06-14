# Caderno JS

## 1 - Tutorial - como exibir data e hora em documento html

### Introdução:

Neste tutorial iremos aprender como criar uma pagina WEB HMTL básica com um botão, ao clicar nesse botão a pagina, chama uma função JavaScript e  exibe a data e hora atuais.

### Passo 1 - Preparação

Precisamos de um editor para executar esse tutoria com êxito, podemos usar o Bloco de notas do Windows, o TextEdit no Mac, o Gedit no Linux ou ainda instalar um editor HTML e JS especializado, como por exemplo o VS-Code(recomendado). Um navegador WEB para exibir nossa pagina WEB, como por exemplo FireFox ou Chrome.

### Passo 2 - Criação de arquivo HTML

Em seu editor de texto escolhido, crie um arquivo novo e dê o nome de `index.html`, observe que este arquivo deve necessariamente ter a extensão `.html`. Agora você está pronto para escrever seu código HTML

### Passo 3 - Código HTML básico

No arquivo index.html criado escreva o código HTML básico:

     <!DOCTYPE html>
     <html>
     <head>
     <title>Pagina HMTL e JS</title>
     </head>
     <body>

     <h1>Página HMTL JS</h1>

     <button type="button" onclick="dataJS()">exibe data e hora</button>
     <p id="data2"></p>

     <script src="data.js"></script>

     </body>
     </html>


* Neste código HTML a tag `<title>Pagina HMTL e JS</title>` define o título da Pagina, 
* Depois temos a tag `<boby>` onde temos o corpo do documento
* A Seguir a tag `<h1>Página HMTL JS</h1>` Exibe o cabeçário da pagina para o usuário
* criamos o botão html com ocódigo: `<button type="button" onclick="dataJS()">exibe data e hora</button>`
     `<p id="data2"></p>`
* Também incluímos um link para o arquivo `data.js` com o código: `<script src="data.js"></script>`
* Ao clicar no botão ele chama a função `dataJS()`
* por fim temos um parágrafo com a identificação `data2` `<p id="data2"></p>`


### Passo 4 - Arquivo JavaScript

Crie um arquivo e salve como `data.js`, insira o seguinte código JavaScript:

     function dataJS() {
         document.getElementById('data2').innerHTML = Date();
     }

* Este código exibe a função `dataJS()`
* Em seguida obtemos o elemento HTML usando `document.getElementById('data2').innerHTML`
* Que é atualizado pelo objeto `Date()`

### Passo 5 - Colocando para Funcionar

Abra em seu navegador web o arquivo `index.html` e clique no botão, sua pagina HTML deverá exibir a data e hora atuais.

Passo 6 - Ajuste para língua portuguesa

Código HTML final com ajuste de língua e outras metatags

     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <meta http-equiv="X-UA-Compatible" content="IE=edge">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Página HMTL JS</title>
     </head>
     <body>
         <h1>Página HMTL JS</h1>

     <button type="button" onclick="dataJS()">exibe data e hora</button>
     <p id="data2"></p>

     <script src="data.js"></script>
     </body>
     </html>


* Arquivos html e JS: https://github.com/profedney/cadernojs/tree/main/1htmljs
* Demonstração: https://profedney.github.io/cadernojs/1htmljs/

## 2 - Tutorial - Como mudar uma imagem html usando JavaScrip

### Introdução:

Neste tutorial iremos aprender a mudar uma imagem usando JavaScript, criando uma pagina WEB HMTL, JavaScrip e CSS básica com dois botões, ao clicar nesse botão Led Verde , chama uma função JavaScript e exibe um LED Verde, o mesmo com botão LED Vermelho

### Passo 1 - Criação arquivo HTML

Em seu editor crie um arquivo novo com o nome `index.html`  e  coloque o codigo a seguir dentro e salve o arquivo:

     <!DOCTYPE html>
     <html lang="pt-br">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <link rel="stylesheet" href="style.css">
         <title>Acendendo Led</title>
     </head>
     <body>
         <h1>Acendendo um led com JavaSript</h1>
         <h2>O que o JavaScript pode fazer?</h2>
         <p>JavaScript pode mudar um atributo HTML.</p>
         <p>Nesse caso JavaScript muda o valor de src (source) atributo de uma imagem.</p>
         <button onclick="mudaGRE()">Led Verde</button>
         <img id="myImage" src="led_gre.png">
         <button onclick="mudaRED()">Led Vermelho</button>
    <!--Uma maneira mais elgante de criar a função JavaScript é criar uma unica função passando como paramentro a imagem a ser trocada como a seguir-->
        <button onclick="mudaIMG('led_red.png')">outro Led Vermelho</button>
        <script src="script.js"></script>
     </body>
     </html>



* Observe que temos a linha: `<link rel="stylesheet" href="style.css">` dentro da tag `<head>` que ira fazer o link com o arquivo CSS
* E temos a linha: `<script src="script.js"></script>`  que faz o link com o arquivo JavaScript

### Passo 2 - Arquivo JS

crie um arquivo `script.js` e coloque o código JS abaixo dentro:

     function mudaRED(){
         document.getElementById('myImage').src='led_red.png'
     }

     function mudaGRE(){
         document.getElementById('myImage').src='led_gre.png'
     }

     function mudaIMG(img){
         document.getElementById('myImage').src=img;
     }


* A Função `mudaRED()` é encarregada de mudar a imagem para LED Vermelho, e a função `mudaGRE()` tem funcionamento semelhante
* A função `mudaIMG()` é  uma maneira melhor de mudar a imagem, pois uma única função é usada, ao chamar a função passamos como parâmetro que no caso é o nome da imagem.












