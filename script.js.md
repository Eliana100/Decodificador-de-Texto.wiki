var textinput = document.querySelector("#input-texto");
var output = document.querySelector("#output");

function criptografar() {
  var texto = textinput.value;
  var resultCript = texto.replace(/e/g, 'enter').replace(/i/g, 'imes').replace(/a/g, 'ai').replace(/o/g, 'obter').replace(/u/g, 'ufaut');
  output.innerHTML = '<textarea readonly id="input-texto">' + resultCript + '</textarea>' + '<button class="ntn-copiar" id="copiar" onclick="copiar()">copiar</button>';
}

function descriptografar() {
  var texto = textinput.value;
  var resultDescripto = texto.replace(/enter/g, 'e').replace(/imes/g, 'i').replace(/ai/g, 'a').replace(/obter/g, 'o').replace(/ufaut/g, 'u');
  output.innerHTML = '<textarea readonly id="input-texto">' + resultDescripto + '</textarea>' + '<button class="ntn-copiar" id="copiar" onclick="copiar()">copiar</button>';
}

function copiar() {
  var textoCop = document.querySelector('#input-texto');
  textoCop.select();
  document.execCommand('copy');
  alert('texto copiado!');
}
{
lert('texto copiado!');
}
