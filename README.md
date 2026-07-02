# meu-site.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gerador de Sensi</title>
<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#121212;
    color:#fff;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}
.card{
    width:340px;
    background:#1e1e1e;
    padding:20px;
    border-radius:15px;
    text-align:center;
    box-shadow:0 0 15px rgba(0,255,255,.25);
}
button{
    margin-top:15px;
    padding:12px 20px;
    border:none;
    border-radius:10px;
    background:#00c8ff;
    color:#fff;
    font-size:16px;
    cursor:pointer;
}
.item{
    display:flex;
    justify-content:space-between;
    margin:8px 0;
    background:#2b2b2b;
    padding:10px;
    border-radius:8px;
}
</style>
</head>
<body>

<div class="card">
    <h2>🎯 Gerador de Sensi</h2>

    <div class="item"><span>Geral</span><b id="geral"></b></div>
    <div class="item"><span>Ponto Vermelho</span><b id="red"></b></div>
    <div class="item"><span>Mira 2x</span><b id="m2"></b></div>
    <div class="item"><span>Mira 4x</span><b id="m4"></b></div>
    <div class="item"><span>AWM</span><b id="awm"></b></div>
    <div class="item"><span>Olhadinha</span><b id="look"></b></div>

    <button onclick="gerar()">Gerar Nova Sensi</button>
</div>

<script>
function aleatorio(min,max){
    return Math.floor(Math.random()*(max-min+1))+min;
}

function gerar(){
    document.getElementById("geral").textContent = aleatorio(160,200);
    document.getElementById("red").textContent = aleatorio(150,200);
    document.getElementById("m2").textContent = aleatorio(140,190);
    document.getElementById("m4").textContent = aleatorio(120,180);
    document.getElementById("awm").textContent = aleatorio(10,80);
    document.getElementById("look").textContent = aleatorio(80,150);
}

gerar();
</script>

</body>
</html>