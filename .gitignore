<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=Edge">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>HTML</title>
  
  <!-- HTML -->
  

  <!-- Custom Styles -->
  <link rel="stylesheet" href="style.css">
</head>

<body>
  <p>Nothing to see here...</p>
  <!-- Project -->
  <script src="main.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Servy - Conecta Profissionais</title>

<style>
body{
  margin:0;
  font-family:'Segoe UI', sans-serif;
  background: linear-gradient(to bottom, #ffffff, #6a0dad);
  text-align:center;
}

.logo{ margin-top:30px; }
.logo img{ width:180px; }

h2{ color:white; }

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
  gap:20px;
  padding:30px;
  max-width:1100px;
  margin:auto;
}

.circle-btn{
  width:130px;
  height:130px;
  border-radius:50%;
  background:white;
  color:#6a0dad;
  display:flex;
  align-items:center;
  justify-content:center;
  cursor:pointer;
  font-weight:bold;
  box-shadow:0 8px 20px rgba(0,0,0,0.2);
  transition:0.3s;
  margin:auto;
  text-align:center;
}
.circle-btn:hover{ transform:scale(1.1); }

.hidden{ display:none; }

.card{
  background:white;
  color:#333;
  padding:20px;
  margin:20px auto;
  width:350px;
  border-radius:15px;
  box-shadow:0 8px 20px rgba(0,0,0,0.3);
}

button{
  padding:10px 15px;
  border:none;
  border-radius:8px;
  cursor:pointer;
  margin-top:10px;
  font-weight:bold;
}

.back{ background:#555; color:white; }

.hire{ background:#28a745; color:white; font-size:16px; }
.hired{ background:#1e7e34; color:white; font-size:16px; }

.chat-box{
  margin-top:15px;
  border:1px solid #ccc;
  border-radius:10px;
  padding:10px;
  height:200px;
  overflow-y:auto;
  background:#f9f9f9;
  text-align:left;
}

.chat-input{
  display:flex;
  margin-top:10px;
}

.chat-input input{
  flex:1;
  padding:8px;
  border-radius:5px;
  border:1px solid #ccc;
}

.chat-input button{
  background:#6a0dad;
  color:white;
  margin-left:5px;
}
</style>
</head>

<body>

<div class="logo">
  <img src="logo.png" alt="Servy Logo">
</div>

<div id="home" class="grid"></div>

<div id="lista" class="hidden"></div>
<div id="perfil" class="hidden"></div>

<script>

const telefone="40028922";

const dados={
programador:[{nome:"Lucas Andrade",idade:25,exp:"8 anos de experiência",avaliacao:"4.9 ⭐"}],
cozinheiro:[{nome:"Marcos Silva",idade:45,exp:"30 anos de experiência na cozinha",avaliacao:"5.0 ⭐"}],
motorista:[{nome:"Carlos Mendes",idade:38,exp:"10 anos como motorista",avaliacao:"4.8 ⭐"}],
pedreiro:[{nome:"João Pedro",idade:50,exp:"25 anos em construção",avaliacao:"4.8 ⭐"}],
faztudo:[{nome:"Rafael Costa",idade:33,exp:"12 anos em serviços gerais",avaliacao:"4.9 ⭐"}],
eletricista:[{nome:"Daniel Martins",idade:36,exp:"15 anos elétrica",avaliacao:"4.9 ⭐"}],
diarista:[{nome:"Patricia Gomes",idade:41,exp:"20 anos limpeza profissional",avaliacao:"5.0 ⭐"}],
encanador:[{nome:"Eduardo Santos",idade:39,exp:"18 anos hidráulica",avaliacao:"4.7 ⭐"}],
pintor:[{nome:"Gustavo Ribeiro",idade:42,exp:"22 anos pintura",avaliacao:"4.8 ⭐"}],
entregador:[{nome:"Mateus Lima",idade:29,exp:"6 anos entregas",avaliacao:"4.7 ⭐"}],
enfermeiro:[{nome:"Ana Paula",idade:37,exp:"14 anos enfermagem",avaliacao:"4.9 ⭐"}],
professor:[{nome:"Ricardo Alves",idade:46,exp:"20 anos lecionando",avaliacao:"4.8 ⭐"}],
cabeleireiro:[{nome:"Juliana Rocha",idade:34,exp:"15 anos salão",avaliacao:"4.9 ⭐"}],
veterinario:[{nome:"Carla Mendes",idade:40,exp:"16 anos veterinária",avaliacao:"5.0 ⭐"}],
advogado:[{nome:"Felipe Costa",idade:44,exp:"18 anos advocacia",avaliacao:"4.8 ⭐"}],
designer:[{nome:"Bruna Silva",idade:28,exp:"9 anos design gráfico",avaliacao:"4.9 ⭐"}],
seguranca:[{nome:"Roberto Santos",idade:41,exp:"17 anos segurança",avaliacao:"4.7 ⭐"}],
personal:[{nome:"Thiago Souza",idade:35,exp:"12 anos personal trainer",avaliacao:"4.9 ⭐"}]
};

const emojis={
programador:"💻",cozinheiro:"🍳",motorista:"🚗",pedreiro:"🧱",
faztudo:"🛠",eletricista:"⚡",diarista:"🧹",encanador:"🚰",
pintor:"🎨",entregador:"📦",enfermeiro:"👩‍⚕️",professor:"👨‍🏫",
cabeleireiro:"💇",veterinario:"🐶",advogado:"⚖",
designer:"🖥",seguranca:"🛡",personal:"🏋"
};

const home=document.getElementById("home");

for(let profissao in dados){
home.innerHTML+=`
<div class="circle-btn" onclick="mostrar('${profissao}')">
${emojis[profissao]} <br>${profissao}
</div>
`;
}

function mostrar(tipo){
home.classList.add("hidden");
let div=document.getElementById("lista");
div.innerHTML="<h2>Profissionais</h2>";
div.classList.remove("hidden");

dados[tipo].forEach(p=>{
div.innerHTML+=`
<div class="card">
<h3>${p.nome}</h3>
<p>${p.exp}</p>
<p>Avaliação: ${p.avaliacao}</p>
<button onclick="verPerfil('${tipo}','${p.nome}')">Ver Perfil</button>
</div>
`;
});
}

function verPerfil(tipo,nome){
let pessoa=dados[tipo].find(p=>p.nome===nome);
document.getElementById("lista").classList.add("hidden");
let perfil=document.getElementById("perfil");
perfil.classList.remove("hidden");

perfil.innerHTML=`
<div class="card">
<h2>${pessoa.nome}</h2>
<p><strong>Idade:</strong> ${pessoa.idade}</p>
<p><strong>Profissão:</strong> ${tipo}</p>
<p><strong>Experiência:</strong> ${pessoa.exp}</p>
<p><strong>Avaliação:</strong> ${pessoa.avaliacao}</p>
<p><strong>Contato:</strong> ${telefone}</p>

<button id="hireBtn" class="hire" onclick="contratar()">+ Contratar</button>

<div id="chatArea" class="hidden">
  <div id="chatBox" class="chat-box"></div>
  <div class="chat-input">
    <input type="text" id="msgInput" placeholder="Digite sua mensagem...">
    <button onclick="enviarMsg()">Enviar</button>
  </div>
</div>

<button class="back" onclick="voltar()">Voltar</button>
</div>
`;
}

function contratar(){
let btn=document.getElementById("hireBtn");
btn.innerHTML="✔ Contratado";
btn.classList.remove("hire");
btn.classList.add("hired");
document.getElementById("chatArea").classList.remove("hidden");
}

function enviarMsg(){
let input=document.getElementById("msgInput");
let chat=document.getElementById("chatBox");
if(input.value.trim()!==""){
chat.innerHTML+=`<p><strong>Você:</strong> ${input.value}</p>`;
chat.innerHTML+=`<p><strong>Profissional:</strong> Perfeito! Podemos combinar 😊</p>`;
input.value="";
chat.scrollTop=chat.scrollHeight;
}
}

function voltar(){
document.getElementById("perfil").classList.add("hidden");
document.getElementById("lista").classList.add("hidden");
home.classList.remove("hidden");
}

</script>
</body>
</html>
