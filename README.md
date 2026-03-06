<!DOCTYPE html>
<html>
<head>
<title>Quiz de Matemática</title>

<style>

body{
font-family: Arial;
text-align:center;
background:#f2f2f2;
padding:20px;
}

button{
display:block;
margin:10px auto;
padding:10px;
font-size:16px;
}

#resultado{
font-size:22px;
font-weight:bold;
margin-top:20px;
}

</style>

</head>

<body>

<h1>Quiz de Matemática</h1>

<p id="pergunta"></p>

<div id="opcoes"></div>

<p id="resultado"></p>

<script>

let perguntas = [

{
pergunta: "Quanto é 6² ?",
opcoes: ["12","18","36","30"],
correta: 2
},

{
pergunta: "Quanto é √81 ?",
opcoes: ["7","8","9","6"],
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
document.getElementById("pergunta").innerText = "Quiz finalizado!";
document.getElementById("opcoes").innerHTML = "";
document.getElementById("resultado").innerText = "Você acertou " + pontos + " de " + perguntas.length + " perguntas.";
}

}

mostrarPergunta();

</script>

</body>
</html>
