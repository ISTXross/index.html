<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Mini God Game</title>
<style>
body { margin:0; overflow:hidden; background:#111; color:white; font-family:sans-serif;}
#ui { position:absolute; top:10px; left:10px; }
</style>
</head>
<body>

<div id="ui">Vida: <span id="vida">100</span></div>

<canvas id="game"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let player = { x:200, y:200, size:30, vida:100 };
let enemy = { x:500, y:200, size:30, alive:true };

let keys = {};

document.addEventListener("keydown", e => keys[e.key] = true);
document.addEventListener("keyup", e => keys[e.key] = false);

document.addEventListener("click", () => attack());

function attack(){
    if(!enemy.alive) return;

    let dx = player.x - enemy.x;
    let dy = player.y - enemy.y;
    let dist = Math.sqrt(dx*dx + dy*dy);

    if(dist < 60){
        enemy.alive = false;
        alert("Inimigo derrotado!");
    }
}

function update(){
    if(keys["w"]) player.y -= 5;
    if(keys["s"]) player.y += 5;
    if(keys["a"]) player.x -= 5;
    if(keys["d"]) player.x += 5;

    // inimigo simples
    if(enemy.alive){
        let dx = player.x - enemy.x;
        let dy = player.y - enemy.y;
        let dist = Math.sqrt(dx*dx + dy*dy);

        if(dist > 1){
            enemy.x += dx/dist * 1.5;
            enemy.y += dy/dist * 1.5;
        }

        if(dist < 30){
            player.vida -= 0.2;
        }
    }

    document.getElementById("vida").innerText = Math.floor(player.vida);

    if(player.vida <= 0){
        alert("Você morreu 💀");
        location.reload();
    }
}

function draw(){
    ctx.clearRect(0,0,canvas.width,canvas.height);

    // player
    ctx.fillStyle = "blue";
    ctx.fillRect(player.x, player.y, player.size, player.size);

    // enemy
    if(enemy.alive){
        ctx.fillStyle = "red";
        ctx.fillRect(enemy.x, enemy.y, enemy.size, enemy.size);
    }
}

function loop(){
    update();
    draw();
    requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>
