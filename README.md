# fortinite-2d-hmtl-simples-arena-2d-
e um jogo parecido com o fortnite mas o nome oficial que dou e arena 2d
esse e o codigo:
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Fortnite RPG - Versão Definitiva</title>
    <style>
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #1a1a1a; }
        canvas { display: block; background: #2e7d32; width: 100vw; height: 100vh; }
        
        .ui { 
            position: absolute; top: 20px; left: 20px; 
            pointer-events: none; background: rgba(0,0,0,0.85); 
            padding: 20px; border-radius: 15px; color: white;
            font-family: sans-serif; border: 2px solid #00e5ff;
            box-shadow: 0 0 15px rgba(0, 229, 255, 0.4);
        }
        .inventory { margin-top: 10px; display: flex; gap: 8px; }
        .slot { padding: 8px; border: 1px solid #444; background: #222; font-size: 11px; text-transform: uppercase; }
        .active { border-color: #00e5ff; background: #004455; color: #00e5ff; font-weight: bold; }
        .locked { opacity: 0.2; }
    </style>
</head>
<body>
    <div class="ui">
        <h2 style="margin:0; color:#00e5ff">MODO LENDÁRIO</h2>
        <p>NÍVEL: <span id="lvl" style="color:#ffeb3b">9</span> | XP: <span id="xp">0</span>/100</p>
        <p>VIDA: <span id="hp" style="color:#ff5252">100</span> | MADEIRA: <span id="wood" style="color:#ffa726">10</span></p>
        
        <div class="inventory">
            <div id="slot1" class="slot active">1. Pistola</div>
            <div id="slot2" class="slot">2. SMG</div>
            <div id="slot3" class="slot">3. SCAR</div>
            <div id="slot4" class="slot">4. RAY GUN ⚡</div>
        </div>
    </div>
    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            if (player) { player.x = canvas.width/2; player.y = canvas.height/2; }
        }
        window.addEventListener('resize', resize);

        let player = { 
            x: 0, y: 0, hp: 100, wood: 10, lvl: 9, xp: 0, 
            weapon: "Pistola", lastShot: 0, dirX: 0, dirY: 1 
        };

        const armas = {
            "Pistola": { rate: 400, speed: 12, dmg: 20, color: 'yellow' },
            "SMG":     { rate: 120, speed: 18, dmg: 12, color: 'white' },
            "SCAR":    { rate: 250, speed: 15, dmg: 40, color: 'orange' },
            "Ray Gun": { rate: 80,  speed: 25, dmg: 50, color: '#00e5ff' }
        };

        let bullets = [];
        let enemyBullets = [];
        let enemies = [];
        let builds = [];
        let keys = {};

        resize();

        window.onkeydown = e => {
            keys[e.key.toLowerCase()] = true;
            if (e.key === '1') changeWeapon("Pistola");
            if (e.key === '2' && player.lvl >= 2) changeWeapon("SMG");
            if (e.key === '3' && player.lvl >= 4) changeWeapon("SCAR");
            if (e.key === '4' && player.lvl >= 9) changeWeapon("Ray Gun");
            if (e.key.toLowerCase() === 'e') buildWall();
        };

        function changeWeapon(name) {
            player.weapon = name;
            document.querySelectorAll('.slot').forEach((s, i) => {
                s.classList.remove('active');
                if((i+1).toString() === "1" && name === "Pistola") s.classList.add('active');
                if((i+1).toString() === "2" && name === "SMG") s.classList.add('active');
                if((i+1).toString() === "3" && name === "SCAR") s.classList.add('active');
                if((i+1).toString() === "4" && name === "Ray Gun") s.classList.add('active');
            });
        }

        window.onkeyup = e => keys[e.key.toLowerCase()] = false;

        function buildWall() {
            if (player.wood > 0) {
                builds.push({ 
                    x: player.x + (player.dirX * 50) - 20, 
                    y: player.y + (player.dirY * 50) - 20, 
                    w: 40, h: 40, hp: 100 
                });
                player.wood--;
                updateUI();
            }
        }

        window.onmousedown = e => {
            let stats = armas[player.weapon];
            if (Date.now() - player.lastShot > stats.rate) {
                const angle = Math.atan2(e.clientY - player.y, e.clientX - player.x);
                bullets.push({ x: player.x, y: player.y, vx: Math.cos(angle) * stats.speed, vy: Math.sin(angle) * stats.speed, color: stats.color });
                player.lastShot = Date.now();
            }
        };

        function update() {
            if (player.hp <= 0) { alert("Fim de Jogo!"); location.reload(); return; }

            // Movimento com limite de tela
            if (keys['w'] && player.y > 20) { player.y -= 6; player.dirY = -1; player.dirX = 0; }
            if (keys['s'] && player.y < canvas.height - 20) { player.y += 6; player.dirY = 1; player.dirX = 0; }
            if (keys['a'] && player.x > 20) { player.x -= 6; player.dirX = -1; player.dirY = 0; }
            if (keys['d'] && player.x < canvas.width - 20) { player.x += 6; player.dirX = 1; player.dirY = 0; }

            // Balas do Jogador
            bullets.forEach((b, i) => {
                b.x += b.vx; b.y += b.vy;
                enemies.forEach((en, ei) => {
                    if (Math.hypot(b.x - en.x, b.y - en.y) < 30) {
                        en.hp -= armas[player.weapon].dmg;
                        bullets.splice(i, 1);
                        if (en.hp <= 0) {
                            enemies.splice(ei, 1);
                            player.xp += 20; player.wood += 3;
                            if(Math.random() > 0.7) player.hp = Math.min(100, player.hp + 20);
                            if (player.xp >= 100) { player.lvl++; player.xp = 0; }
                            updateUI();
                        }
                    }
                });
            });

            // Balas Inimigas com colisão em Paredes
            enemyBullets.forEach((eb, i) => {
                eb.x += eb.vx; eb.y += eb.vy;
                
                // Colisão com Paredes construídas
                builds.forEach((wall, wi) => {
                    if(eb.x > wall.x && eb.x < wall.x + wall.w && eb.y > wall.y && eb.y < wall.y + wall.h) {
                        wall.hp -= 25;
                        enemyBullets.splice(i, 1);
                        if(wall.hp <= 0) builds.splice(wi, 1);
                    }
                });

                if (Math.hypot(eb.x - player.x, eb.y - player.y) < 20) {
                    player.hp -= 8;
                    enemyBullets.splice(i, 1);
                    updateUI();
                }
            });

            if (enemies.length < 4) {
                enemies.push({ x: Math.random()*canvas.width, y: Math.random()*canvas.height, hp: 60 + (player.lvl * 15), lastShot: 0 });
            }
            
            enemies.forEach(en => {
                let shootRate = player.lvl > 8 ? 1200 : 2000;
                if (Date.now() - en.lastShot > shootRate) {
                    const angle = Math.atan2(player.y - en.y, player.x - en.x);
                    enemyBullets.push({ x: en.x, y: en.y, vx: Math.cos(angle) * 6, vy: Math.sin(angle) * 6 });
                    en.lastShot = Date.now();
                }
            });

            draw();
            requestAnimationFrame(update);
        }

        function updateUI() {
            document.getElementById('lvl').innerText = player.lvl;
            document.getElementById('xp').innerText = player.xp;
            document.getElementById('hp').innerText = Math.max(0, Math.floor(player.hp));
            document.getElementById('wood').innerText = player.wood;
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#2e7d32';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Paredes
            ctx.fillStyle = '#5d4037';
            builds.forEach(b => {
                ctx.fillRect(b.x, b.y, b.w, b.h);
                ctx.strokeStyle = "rgba(255,255,255,0.3)";
                ctx.strokeRect(b.x, b.y, b.w, b.h);
            });

            // Player Neon
            ctx.shadowBlur = 15;
            ctx.shadowColor = "#00e5ff";
            ctx.fillStyle = player.lvl >= 9 ? '#00e5ff' : '#2196f3';
            ctx.fillRect(player.x - 15, player.y - 15, 30, 30);
            ctx.shadowBlur = 0;
            
            // Inimigos
            enemies.forEach(en => {
                ctx.fillStyle = '#d32f2f';
                ctx.fillRect(en.x - 15, en.y - 15, 30, 30);
                ctx.fillStyle = 'black'; ctx.fillRect(en.x-15, en.y-25, 30, 5);
                ctx.fillStyle = 'lime'; ctx.fillRect(en.x-15, en.y-25, (en.hp/(60+(player.lvl*15)))*30, 5);
            });

            // Balas
            bullets.forEach(b => { ctx.fillStyle = b.color; ctx.beginPath(); ctx.arc(b.x, b.y, 7, 0, Math.PI*2); ctx.fill(); });
            ctx.fillStyle = '#ff9800';
            enemyBullets.forEach(eb => { ctx.beginPath(); ctx.arc(eb.x, eb.y, 6, 0, Math.PI*2); ctx.fill(); });
        }

        update();
    </script>
</body>
</html>
