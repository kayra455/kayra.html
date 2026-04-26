<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>GitHub Araba Oyunu</title>
    <style>
        body { margin: 0; overflow: hidden; background: #333; font-family: sans-serif; }
        canvas { display: block; background: #555; margin: 0 auto; border-left: 5px dashed #fff; border-right: 5px dashed #fff; }
        #ui { position: absolute; top: 10px; left: 10px; color: white; font-size: 20px; }
    </style>
</head>
<body>
    <div id="ui">Skor: <span id="score">0</span></div>
    <canvas id="gameCanvas"></canvas>

<script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");
    const scoreElement = document.getElementById("score");

    canvas.width = 400;
    canvas.height = window.innerHeight;

    let score = 0;
    let gameActive = true;

    // Araba Özellikleri
    const car = {
        x: 175,
        y: canvas.height - 120,
        w: 50,
        h: 90,
        speed: 5,
        color: "#f00"
    };

    // Engeller
    const obstacles = [];
    const obsSpeed = 4;

    function createObstacle() {
        const x = Math.random() * (canvas.width - 50);
        obstacles.push({ x: x, y: -100, w: 50, h: 80, color: "#0f0" });
    }

    // Kontroller
    const keys = {};
    window.addEventListener("keydown", (e) => keys[e.code] = true);
    window.addEventListener("keyup", (e) => keys[e.code] = false);

    function update() {
        if (!gameActive) return;

        // Hareket
        if (keys["ArrowLeft"] && car.x > 0) car.x -= car.speed;
        if (keys["ArrowRight"] && car.x < canvas.width - car.w) car.x += car.speed;

        // Engel yönetimi
        if (Math.random() < 0.02) createObstacle();

        obstacles.forEach((obs, index) => {
            obs.y += obsSpeed;

            // Çarpışma Kontrolü
            if (car.x < obs.x + obs.w && car.x + car.w > obs.x &&
                car.y < obs.y + obs.h && car.y + car.h > obs.y) {
                gameActive = false;
                alert("Oyun Bitti! Skorunuz: " + score);
                location.reload(); 
            }

            // Skoru artır ve temizle
            if (obs.y > canvas.height) {
                obstacles.splice(index, 1);
                score++;
                scoreElement.innerText = score;
            }
        });
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Yol çizgileri
        ctx.strokeStyle = "#fff";
        ctx.setLineDash([20, 20]);
        ctx.beginPath();
        ctx.moveTo(canvas.width/2, 0);
        ctx.lineTo(canvas.width/2, canvas.height);
        ctx.stroke();

        // Oyuncunun Arabası
        ctx.fillStyle = car.color;
        ctx.fillRect(car.x, car.y, car.w, car.h);

        // Engelleri Çiz
        obstacles.forEach(obs => {
            ctx.fillStyle = obs.color;
            ctx.fillRect(obs.x, obs.y, obs.w, obs.h);
        });

        requestAnimationFrame(() => {
            update();
            draw();
        });
    }

    draw();
</script>
</body>
</html># kayra.html
