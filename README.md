<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neon Drive 2026</title>
    <style>
        body { margin: 0; overflow: hidden; background: #050505; color: #fff; font-family: 'Segoe UI', sans-serif; }
        #game-container { position: relative; width: 100vw; height: 100vh; display: flex; justify-content: center; align-items: center; }
        canvas { border-bottom: 5px solid #0ff; box-shadow: 0 0 20px #0ff; background: #111; }
        #ui { position: absolute; top: 20px; left: 20px; font-size: 24px; text-shadow: 0 0 10px #0ff; }
        #instructions { position: absolute; bottom: 20px; color: #555; }
    </style>
</head>
<body>
    <div id="game-container">
        <div id="ui">Score: <span id="score">0</span> | Speed: <span id="speed">0</span> km/h</div>
        <canvas id="gameCanvas"></canvas>
        <div id="instructions">Use ARROW KEYS to accelerate and steer</div>
    </div>

<script>
/** 
 * 2026 GAME ENGINE CORE 
 * Implements Delta-Time for consistent speed across all refresh rates
 */
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scoreEl = document.getElementById('score');
const speedEl = document.getElementById('speed');

// Settings
canvas.width = 800;
canvas.height = 400;
let score = 0;
let lastTime = 0;

// Car Object
const car = {
    x: 100, y: 300,
    w: 60, h: 30,
    speed: 0,
    maxSpeed: 15,
    accel: 0.2,
    friction: 0.98,
    steer: 3,
    color: '#0ff'
};

const keys = {};
window.addEventListener('keydown', e => keys[e.code] = true);
window.addEventListener('keyup', e => keys[e.code] = false);

// Game Loop with Delta Time
function gameLoop(timeStamp) {
    const deltaTime = timeStamp - lastTime;
    lastTime = timeStamp;

    update(deltaTime);
    draw();

    requestAnimationFrame(gameLoop);
}

function update(dt) {
    if (!dt) return;

    // 1. Physics: Handling & Acceleration
    if (keys['ArrowRight']) car.speed += car.accel;
    if (keys['ArrowLeft']) car.speed -= car.accel * 1.5; // Braking
    
    car.speed *= car.friction; // Natural deceleration
    car.speed = Math.max(0, Math.min(car.speed, car.maxSpeed));

    // 2. Steering logic
    if (keys['ArrowUp'] && car.speed > 1) car.y -= car.steer;
    if (keys['ArrowDown'] && car.speed > 1) car.y += car.steer;

    // 3. Boundaries
    car.y = Math.max(220, Math.min(car.y, 350));

    // 4. Update Score & UI
    score += Math.floor(car.speed);
    scoreEl.innerText = score;
    speedEl.innerText = Math.floor(car.speed * 10);
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Draw Road & Lines (Parallax Effect)
    ctx.fillStyle = '#222';
    ctx.fillRect(0, 200, canvas.width, 200);
    
    ctx.strokeStyle = '#fff';
    ctx.setLineDash([40, 40]);
    ctx.lineDashOffset = -(score % 1000); // Moves road based on score
    ctx.beginPath();
    ctx.moveTo(0, 300);
    ctx.lineTo(canvas.width, 300);
    ctx.stroke();

    // Draw Car
    ctx.fillStyle = car.color;
    ctx.shadowBlur = 15;
    ctx.shadowColor = car.color;
    ctx.fillRect(car.x, car.y, car.w, car.h);
    
    // Reset shadow for performance
    ctx.shadowBlur = 0;
}

requestAnimationFrame(gameLoop);
</script>
</body>
</html>
