# Tihon
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Бегущий кот</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background-color: #f5f5f5;
            padding: 20px;
            color: #333;
        }
        
        .container {
            width: 100%;
            max-width: 800px;
            text-align: center;
        }
        
        h1 {
            color: #ff6b6b;
            margin-bottom: 10px;
            font-size: 2.5rem;
        }
        
        .subtitle {
            color: #666;
            margin-bottom: 30px;
            font-size: 1.2rem;
        }
        
        .game-container {
            position: relative;
            width: 100%;
            height: 300px;
            background-color: #fff;
            border: 3px solid #ddd;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            margin-bottom: 20px;
        }
        
        #gameCanvas {
            width: 100%;
            height: 100%;
        }
        
        .score-container {
            font-size: 1.5rem;
            margin-bottom: 20px;
            color: #333;
            font-weight: bold;
        }
        
        .controls {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin-bottom: 25px;
        }
        
        button {
            padding: 12px 25px;
            background-color: #4ecdc4;
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        button:hover {
            background-color: #3dbcb4;
            transform: translateY(-3px);
        }
        
        button:active {
            transform: translateY(1px);
        }
        
        #startBtn {
            background-color: #ff9f43;
        }
        
        #startBtn:hover {
            background-color: #ff8c2a;
        }
        
        #jumpBtn {
            background-color: #54a0ff;
        }
        
        #jumpBtn:hover {
            background-color: #2e86de;
        }
        
        .instructions {
            background-color: #fff;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            margin-top: 20px;
            max-width: 600px;
        }
        
        .instructions h2 {
            color: #ff6b6b;
            margin-bottom: 10px;
        }
        
        .instructions p {
            margin-bottom: 10px;
            line-height: 1.5;
        }
        
        .key {
            display: inline-block;
            padding: 2px 8px;
            background-color: #eee;
            border-radius: 5px;
            font-family: monospace;
            font-weight: bold;
        }
        
        .game-over {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            z-index: 10;
            border-radius: 10px;
            display: none;
        }
        
        .game-over h2 {
            font-size: 3rem;
            color: #ff6b6b;
            margin-bottom: 10px;
        }
        
        .game-over p {
            font-size: 1.5rem;
            margin-bottom: 20px;
        }
        
        @media (max-width: 600px) {
            h1 {
                font-size: 2rem;
            }
            
            .game-container {
                height: 250px;
            }
            
            button {
                padding: 10px 20px;
                font-size: 0.9rem;
            }
        }
        
        .cat-emoji {
            font-size: 2rem;
            margin: 0 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Бегущий кот <span class="cat-emoji">🐱</span></h1>
        <p class="subtitle">Помоги коту избегать препятствия!</p>
        
        <div class="score-container">
            Счёт: <span id="score">0</span>
        </div>
        
        <div class="game-container">
            <canvas id="gameCanvas"></canvas>
            <div class="game-over" id="gameOverScreen">
                <h2>Игра окончена!</h2>
                <p>Ваш счёт: <span id="finalScore">0</span></p>
                <button id="restartBtn">Играть снова</button>
            </div>
        </div>
        
        <div class="controls">
            <button id="startBtn">Начать игру</button>
            <button id="jumpBtn">Прыжок</button>
            <button id="pauseBtn">Пауза</button>
        </div>
        
        <div class="instructions">
            <h2>Как играть</h2>
            <p>Цель игры — помочь коту избегать препятствия как можно дольше.</p>
            <p>• Нажмите <span class="key">ПРОБЕЛ</span>, <span class="key">ВВЕРХ</span> или кликните "Прыжок" для прыжка</p>
            <p>• Нажмите <span class="key">ВНИЗ</span> для приседания</p>
            <p>• Избегайте кактусов и птиц</p>
            <p>• Каждое препятствие приносит 1 очко</p>
        </div>
    </div>

    <script>
        // Получаем элементы DOM
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreElement = document.getElementById('score');
        const finalScoreElement = document.getElementById('finalScore');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const startBtn = document.getElementById('startBtn');
        const jumpBtn = document.getElementById('jumpBtn');
        const pauseBtn = document.getElementById('pauseBtn');
        const restartBtn = document.getElementById('restartBtn');
        
        // Устанавливаем размеры холста
        canvas.width = canvas.offsetWidth;
        canvas.height = canvas.offsetHeight;
        
        // Переменные игры
        let gameSpeed = 5;
        let score = 0;
        let gameActive = false;
        let gamePaused = false;
        let frames = 0;
        let gravity = 0.5;
        
        // Кот
        const cat = {
            x: 50,
            y: canvas.height - 100,
            width: 60,
            height: 60,
            velocity: 0,
            jumpPower: -12,
            grounded: true,
            color: '#ff9f43',
            
            draw() {
                // Тело кота
                ctx.fillStyle = this.color;
                ctx.fillRect(this.x, this.y, this.width, this.height);
                
                // Уши кота
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.moveTo(this.x + 10, this.y);
                ctx.lineTo(this.x + 20, this.y - 15);
                ctx.lineTo(this.x + 30, this.y);
                ctx.closePath();
                ctx.fill();
                
                ctx.beginPath();
                ctx.moveTo(this.x + this.width - 30, this.y);
                ctx.lineTo(this.x + this.width - 20, this.y - 15);
                ctx.lineTo(this.x + this.width - 10, this.y);
                ctx.closePath();
                ctx.fill();
                
                // Глаза кота
                ctx.fillStyle = '#333';
                ctx.fillRect(this.x + 15, this.y + 15, 8, 8);
                ctx.fillRect(this.x + this.width - 23, this.y + 15, 8, 8);
                
                // Нос кота
                ctx.fillStyle = '#ff6b6b';
                ctx.beginPath();
                ctx.arc(this.x + this.width/2, this.y + 25, 5, 0, Math.PI * 2);
                ctx.fill();
                
                // Усы
                ctx.strokeStyle = '#333';
                ctx.lineWidth = 1;
                ctx.beginPath();
                ctx.moveTo(this.x + this.width/2, this.y + 25);
                ctx.lineTo(this.x + this.width/2 - 20, this.y + 20);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(this.x + this.width/2, this.y + 25);
                ctx.lineTo(this.x + this.width/2 - 20, this.y + 30);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(this.x + this.width/2, this.y + 25);
                ctx.lineTo(this.x + this.width/2 + 20, this.y + 20);
                ctx.stroke();
                
                ctx.beginPath();
                ctx.moveTo(this.x + this.width/2, this.y + 25);
                ctx.lineTo(this.x + this.width/2 + 20, this.y + 30);
                ctx.stroke();
                
                // Хвост
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.ellipse(this.x + this.width, this.y + this.height/2, 20, 10, 0, 0, Math.PI * 2);
                ctx.fill();
            },
            
            jump() {
                if (this.grounded && gameActive && !gamePaused) {
                    this.velocity = this.jumpPower;
                    this.grounded = false;
                }
            },
            
            update() {
                // Применяем гравитацию
                this.velocity += gravity;
                this.y += this.velocity;
                
                // Проверяем, касается ли кот земли
                if (this.y >= canvas.height - 100) {
                    this.y = canvas.height - 100;
                    this.velocity = 0;
                    this.grounded = true;
                }
                
                // Ограничиваем высоту прыжка
                if (this.y < 50) {
                    this.y = 50;
                    this.velocity = 0;
                }
            },
            
            reset() {
                this.y = canvas.height - 100;
                this.velocity = 0;
                this.grounded = true;
            }
        };
        
        // Препятствия
        const obstacles = [];
        
        class Obstacle {
            constructor(type) {
                this.type = type; // 'cactus' или 'bird'
                this.width = type === 'cactus' ? 30 : 50;
                this.height = type === 'cactus' ? 60 : 30;
                this.x = canvas.width;
                this.y = type === 'cactus' ? canvas.height - 100 : canvas.height - 150;
                this.color = type === 'cactus' ? '#2ecc71' : '#9b59b6';
            }
            
            draw() {
                ctx.fillStyle = this.color;
                
                if (this.type === 'cactus') {
                    // Рисуем кактус
                    ctx.fillRect(this.x, this.y, this.width, this.height);
                    
                    // Колючки кактуса
                    ctx.fillStyle = '#27ae60';
                    for (let i = 0; i < 3; i++) {
                        ctx.fillRect(this.x - 5, this.y + i * 15, 5, 5);
                        ctx.fillRect(this.x + this.width, this.y + i * 15, 5, 5);
                    }
                } else {
                    // Рисуем птицу
                    ctx.beginPath();
                    ctx.ellipse(this.x + this.width/2, this.y + this.height/2, this.width/2, this.height/2, 0, 0, Math.PI * 2);
                    ctx.fill();
                    
                    // Клюв птицы
                    ctx.fillStyle = '#ff9f43';
                    ctx.beginPath();
                    ctx.moveTo(this.x + this.width, this.y + this.height/2);
                    ctx.lineTo(this.x + this.width + 10, this.y + this.height/2);
                    ctx.lineTo(this.x + this.width, this.y + this.height/2 + 5);
                    ctx.closePath();
                    ctx.fill();
                    
                    // Глаз птицы
                    ctx.fillStyle = '#333';
                    ctx.beginPath();
                    ctx.arc(this.x + this.width - 15, this.y + this.height/2 - 5, 3, 0, Math.PI * 2);
                    ctx.fill();
                }
            }
            
            update() {
                this.x -= gameSpeed;
            }
            
            collide() {
                return (
                    cat.x < this.x + this.width &&
                    cat.x + cat.width > this.x &&
                    cat.y < this.y + this.height &&
                    cat.y + cat.height > this.y
                );
            }
        }
        
        // Облака для фона
        const clouds = [];
        
        class Cloud {
            constructor() {
                this.x = canvas.width + Math.random() * 100;
                this.y = Math.random() * 150;
                this.width = 60 + Math.random() * 40;
                this.height = 30;
                this.speed = 0.5 + Math.random() * 1;
            }
            
            draw() {
                ctx.fillStyle = 'rgba(255, 255, 255, 0.8)';
                ctx.beginPath();
                ctx.ellipse(this.x, this.y, this.width/2, this.height/2, 0, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.beginPath();
                ctx.ellipse(this.x - 20, this.y, this.width/3, this.height/1.5, 0, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.beginPath();
                ctx.ellipse(this.x + 20, this.y, this.width/3, this.height/1.5, 0, 0, Math.PI * 2);
                ctx.fill();
            }
            
            update() {
                this.x -= this.speed;
                if (this.x < -this.width) {
                    this.x = canvas.width + Math.random() * 100;
                    this.y = Math.random() * 150;
                }
            }
        }
        
        // Создаем несколько облаков
        for (let i = 0; i < 5; i++) {
            clouds.push(new Cloud());
        }
        
        // Рисуем землю
        function drawGround() {
            ctx.fillStyle = '#ddd';
            ctx.fillRect(0, canvas.height - 40, canvas.width, 40);
            
            // Трава
            ctx.fillStyle = '#2ecc71';
            ctx.fillRect(0, canvas.height - 40, canvas.width, 5);
            
            // Детали на земле
            ctx.fillStyle = '#bbb';
            for (let i = 0; i < canvas.width; i += 30) {
                ctx.fillRect(i, canvas.height - 40, 2, 40);
            }
        }
        
        // Обновление игры
        function updateGame() {
            if (!gameActive || gamePaused) return;
            
            frames++;
            
            // Обновляем кота
            cat.update();
            
            // Обновляем облака
            clouds.forEach(cloud => cloud.update());
            
            // Создаем препятствия
            if (frames % 100 === 0) {
                const type = Math.random() > 0.5 ? 'cactus' : 'bird';
                obstacles.push(new Obstacle(type));
            }
            
            // Обновляем препятствия
            for (let i = obstacles.length - 1; i >= 0; i--) {
                obstacles[i].update();
                
                // Удаляем препятствия, которые вышли за экран
                if (obstacles[i].x < -obstacles[i].width) {
                    obstacles.splice(i, 1);
                    score++;
                    scoreElement.textContent = score;
                    
                    // Увеличиваем скорость каждые 10 очков
                    if (score % 10 === 0) {
                        gameSpeed += 0.5;
                    }
                }
                
                // Проверяем столкновения
                if (obstacles[i].collide()) {
                    endGame();
                }
            }
        }
        
        // Рисуем игру
        function drawGame() {
            // Очищаем холст
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Рисуем небо
            const gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
            gradient.addColorStop(0, '#87CEEB');
            gradient.addColorStop(1, '#E0F7FF');
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Рисуем облака
            clouds.forEach(cloud => cloud.draw());
            
            // Рисуем землю
            drawGround();
            
            // Рисуем препятствия
            obstacles.forEach(obstacle => obstacle.draw());
            
            // Рисуем кота
            cat.draw();
            
            // Рисуем паузу, если игра на паузе
            if (gamePaused) {
                ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);
                
                ctx.fillStyle = 'white';
                ctx.font = 'bold 40px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('ПАУЗА', canvas.width / 2, canvas.height / 2);
            }
        }
        
        // Игровой цикл
        function gameLoop() {
            updateGame();
            drawGame();
            requestAnimationFrame(gameLoop);
        }
        
        // Начинаем игровой цикл
        gameLoop();
        
        // Функции управления игрой
        function startGame() {
            if (!gameActive) {
                gameActive = true;
                gamePaused = false;
                score = 0;
                scoreElement.textContent = score;
                gameSpeed = 5;
                obstacles.length = 0;
                cat.reset();
                gameOverScreen.style.display = 'none';
                startBtn.textContent = 'Перезапуск';
            }
        }
        
        function pauseGame() {
            if (gameActive) {
                gamePaused = !gamePaused;
                pauseBtn.textContent = gamePaused ? 'Продолжить' : 'Пауза';
            }
        }
        
        function endGame() {
            gameActive = false;
            finalScoreElement.textContent = score;
            gameOverScreen.style.display = 'flex';
        }
        
        // Обработчики событий
        startBtn.addEventListener('click', startGame);
        
        jumpBtn.addEventListener('click', () => {
            cat.jump();
        });
        
        pauseBtn.addEventListener('click', pauseGame);
        
        restartBtn.addEventListener('click', startGame);
        
        // Управление с клавиатуры
        document.addEventListener('keydown', (e) => {
            if (e.code === 'Space' || e.key === ' ' || e.code === 'ArrowUp') {
                cat.jump();
                e.preventDefault();
            }
            
            if (e.code === 'ArrowDown') {
                // Приседание (уменьшаем высоту кота)
                if (gameActive && !gamePaused) {
                    cat.height = 40;
                    cat.y = canvas.height - 80;
                }
            }
            
            if (e.code === 'Escape') {
                pauseGame();
            }
        });
        
        document.addEventListener('keyup', (e) => {
            if (e.code === 'ArrowDown') {
                // Возвращаем нормальную высоту кота
                if (gameActive && !gamePaused) {
                    cat.height = 60;
                    cat.y = canvas.height - 100;
                }
            }
        });
        
        // Обработка изменения размера окна
        window.addEventListener('resize', () => {
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
            cat.y = canvas.height - 100;
        });
        
        // Начальное состояние
        drawGame();
    </script>
</body>
</html>
