<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>寶可夢倒數時鐘</title>

<style>

*{
    box-sizing:border-box;
}

body{
    margin:0;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    font-family:"Microsoft JhengHei",sans-serif;
    transition:1s;
    background:#1f2937;
    color:white;
}

.container{
    text-align:center;
    width:420px;
    max-width:95%;
}

.clock{
    position:relative;
    width:320px;
    height:320px;
    margin:auto;
    border-radius:50%;
    overflow:hidden;
    box-shadow:0 0 40px rgba(0,0,0,.5);
}

.pokeball-top{
    position:absolute;
    width:100%;
    height:50%;
    background:#e53935;
}

.pokeball-bottom{
    position:absolute;
    bottom:0;
    width:100%;
    height:50%;
    background:white;
}

.pokeball-line{
    position:absolute;
    top:50%;
    width:100%;
    height:10px;
    background:black;
    transform:translateY(-50%);
}

.center-ball{
    position:absolute;
    width:70px;
    height:70px;
    border-radius:50%;
    background:white;
    border:10px solid black;
    left:50%;
    top:50%;
    transform:translate(-50%,-50%);
    z-index:10;
}

.hand{
    position:absolute;
    left:50%;
    bottom:50%;
    transform-origin:bottom center;
    border-radius:10px;
    z-index:5;
}

.hour{
    width:8px;
    height:70px;
    background:#222;
}

.minute{
    width:6px;
    height:110px;
    background:#333;
}

.second{
    width:3px;
    height:130px;
    background:#ffd600;
}

.pokemon{
    width:180px;
    margin-top:-40px;
    filter:drop-shadow(0 0 10px rgba(255,255,255,.5));
}

.card{
    margin-top:20px;
    background:rgba(255,255,255,.1);
    border-radius:20px;
    padding:20px;
    backdrop-filter:blur(10px);
}

.big{
    font-size:36px;
    font-weight:bold;
}

.medium{
    font-size:22px;
}

.warning{
    animation:pulse .8s infinite;
}

@keyframes pulse{
    0%{transform:scale(1)}
    50%{transform:scale(1.05)}
    100%{transform:scale(1)}
}

.legend{
    color:#ffd700;
    text-shadow:0 0 15px gold;
}

</style>
</head>

<body>

<div class="container">

<div class="clock">

<div class="pokeball-top"></div>
<div class="pokeball-bottom"></div>
<div class="pokeball-line"></div>

<div class="hand hour" id="hour"></div>
<div class="hand minute" id="minute"></div>
<div class="hand second" id="second"></div>

<div class="center-ball"></div>

</div>

<img id="pokemonImg" class="pokemon">

<div class="card" id="card">

<div id="pokemonName" class="medium"></div>

<div id="countdown" class="big"></div>

<div id="timeNow"></div>

</div>

</div>

<script>

// ====== 倒數目標 ======

const START_KEY = "pokemonCountdownStart";

if(!localStorage.getItem(START_KEY)){
    localStorage.setItem(
        START_KEY,
        new Date().toISOString()
    );
}

const startDate =
    new Date(localStorage.getItem(START_KEY));

const targetDate =
    new Date(startDate.getTime() + 90*24*60*60*1000);

// ====== 每天不同寶可夢 ======

const totalPokemon = 1025;

if(!localStorage.getItem("pokemonOrder")){

    const arr = [...Array(totalPokemon)]
    .map((_,i)=>i+1);

    for(let i=arr.length-1;i>0;i--){
        const j=Math.floor(Math.random()*(i+1));
        [arr[i],arr[j]]=[arr[j],arr[i]];
    }

    localStorage.setItem(
        "pokemonOrder",
        JSON.stringify(arr)
    );
}

const order =
JSON.parse(localStorage.getItem("pokemonOrder"));

const todayNumber =
Math.floor(Date.now()/86400000);

let pokemonId =
order[todayNumber % totalPokemon];

// 最後7天傳說寶可夢
const legendary = [
144, // 急凍鳥
145, // 閃電鳥
146, // 火焰鳥
249, // 洛奇亞
250, // 鳳王
150, // 超夢
151  // 夢幻
];

function updatePokemon(daysLeft){

    if(daysLeft <= 7 && daysLeft > 0){
        pokemonId = legendary[7-daysLeft];
        document
        .getElementById('card')
        .classList.add("legend");
    }

    document.getElementById(
        "pokemonImg"
    ).src =
`https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/${pokemonId}.png`;

    document.getElementById(
        "pokemonName"
    ).innerText =
    `NO.${pokemonId}`;
}

// ====== 類比時鐘 ======

function updateClock(){

    const now = new Date();

    const h =
    now.getHours()%12;

    const m =
    now.getMinutes();

    const s =
    now.getSeconds();

    document.getElementById("hour")
    .style.transform=
    `translateX(-50%) rotate(${h*30+m/2}deg)`;

    document.getElementById("minute")
    .style.transform=
    `translateX(-50%) rotate(${m*6}deg)`;

    document.getElementById("second")
    .style.transform=
    `translateX(-50%) rotate(${s*6}deg)`;

    document.getElementById(
        "timeNow"
    ).innerText=
    now.toLocaleString("zh-TW");
}

// ====== 倒數 ======

function updateCountdown(){

    const now = new Date();

    const diff =
    targetDate - now;

    if(diff <= 0){

        document.body.style.background =
        "#000";

        document.getElementById(
            "countdown"
        ).innerHTML=
        "🎉 完成！";

        return;
    }

    const days =
    Math.floor(diff/86400000);

    const hours =
    Math.floor((diff%86400000)/3600000);

    const mins =
    Math.floor((diff%3600000)/60000);

    const secs =
    Math.floor((diff%60000)/1000);

    document.getElementById(
        "countdown"
    ).innerHTML=
    `${days}天 ${hours}時 ${mins}分 ${secs}秒`;

    // 氣氛變化

    if(days>60){

        document.body.style.background =
        "linear-gradient(135deg,#2e7d32,#1565c0)";

    }else if(days>30){

        document.body.style.background =
        "linear-gradient(135deg,#fbc02d,#f57f17)";

    }else if(days>7){

        document.body.style.background =
        "linear-gradient(135deg,#e53935,#b71c1c)";

        document.getElementById("card")
        .classList.add("warning");

    }else{

        document.body.style.background =
        "linear-gradient(135deg,#4a148c,#880e4f)";

        document.getElementById("card")
        .classList.add("warning");
    }

    updatePokemon(days);
}

setInterval(()=>{
    updateClock();
    updateCountdown();
},1000);

updateClock();
updateCountdown();

</script>

</body>
</html>
