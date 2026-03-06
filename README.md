<!DOCTYPE html>
<html>
<head>
<title>Quiz de Matemática</title>

<style>

body{
font-family: Arial, sans-serif;
background: linear-gradient(135deg,#6a11cb,#2575fc);
display:flex;
justify-content:center;
align-items:center;
height:100vh;
margin:0;
}

.container{
background:white;
padding:30px;
border-radius:15px;
width:320px;
text-align:center;
box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

h1{
margin-top:0;
}

#progresso{
font-size:14px;
color:gray;
margin-bottom:10px;
}

button{
display:block;
width:100%;
margin:8px 0;
padding:12px;
border:none;
border-radius:8px;
background:#2575fc;
color:white;
font-size:16px;
cursor:pointer;
transition:0.2s;
}

button:hover{
background:#1a5ad9;
}

#resultado{
font-size:18px;
font-weight:bold;
margin-top:15px;
}

</style>

</head>

<body>

<div class="container">

<h1>Quiz de Matemática</h1>

<p id="progresso"></p>

<p id="pergunta"></p>

<div id="opcoes"></div>

<p id="resultado"></p>

</div>

<script>

let perguntas = [

{
pergunta: "Quanto é 7² ?",
opcoes: ["14","21","49","42"],
correta: 2
},

{
pergunta: "Quanto é √64 ?",
opcoes: ["6","7","8","9"],
correta: 2
},

{
pergunta: "Resolva: x² - 5x + 6 = 0. Uma raiz é:",
opcoes: ["2","4","5","7"],
correta: 0
},

{
pergunta: "Em um triângulo retângulo com catetos 6 e 8, a hipotenusa é:",
opcoes: ["9","10","11","12"],
correta: 1
},

{
pergunta: "Quanto é log10(100)?",
opcoes: ["1","2","10","100"],
correta: 1
}

];

let atual = 0;
let pontos = 0;

function mostrarPergunta(){

let p = perguntas[atual];

document.getElementById("pergunta").innerText = p.pergunta;

document.getElementById("progresso").innerText =
"Pergunta " + (atual+1) + " de " + perguntas.length;

let opcoesHTML = "";

for(let i=0;i<p.opcoes.length;i++){

opcoesHTML += `<button onclick="responder(${i})">${p.opcoes[i]}</button>`;

}

document.getElementById("opcoes").innerHTML = opcoesHTML;

}

function responder(escolha){

if(escolha === perguntas[atual].correta){
pontos++;
}

atual++;

if(atual < perguntas.length){
mostrarPergunta();
}else{

document.getElementById("pergunta").innerText = "Resultado";

document.getElementById("opcoes").innerHTML = "";

let mensagem = "";

if(pontos <=2){
mensagem = "Precisa estudar mais 📚";
}
else if(pontos <=4){
mensagem = "Bom desempenho 👏";
}
else{
mensagem = "Excelente! 🎉";
}

document.getElementById("resultado").innerText =
"Você acertou " + pontos + " de " + perguntas.length + ". " + mensagem;

}

}

mostrarPergunta();

</script>

</body>
</html>
