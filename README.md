<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Daisy 🌼</title>
    <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;700&family=Quicksand:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Quicksand', sans-serif;
            min-height: 100vh;
            overflow: hidden;
            background: linear-gradient(135deg, #FFE5E5 0%, #FFF0F5 25%, #E6F3FF 50%, #F0E6FF 75%, #FFE5F0 100%);
            background-size: 400% 400%;
            animation: gradientShift 15s ease infinite;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .container {
            text-align: center;
            z-index: 10;
            padding: 20px;
            max-width: 800px;
        }

        .notification-bell {
            font-size: 3rem;
            margin-bottom: 20px;
            animation: pulse 2s ease-in-out infinite;
            display: inline-block;
            filter: drop-shadow(0 0 20px rgba(255, 105, 180, 0.6));
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.2);
            }
        }

        .message {
            font-family: 'Caveat', cursive;
            font-size: 3.5rem;
            font-weight: 700;
            color: #FF69B4;
            text-shadow: 
                0 0 10px rgba(255, 182, 193, 0.8),
                0 0 20px rgba(255, 182, 193, 0.6),
                0 0 30px rgba(255, 182, 193, 0.4),
                2px 2px 4px rgba(255, 105, 180, 0.3);
            margin-bottom: 30px;
            animation: gentleGlow 3s ease-in-out infinite;
            line-height: 1.4;
        }

        @keyframes gentleGlow {
            0%, 100% {
                text-shadow: 
                    0 0 10px rgba(255, 182, 193, 0.8),
                    0 0 20px rgba(255, 182, 193, 0.6),
                    0 0 30px rgba(255, 182, 193, 0.4),
                    2px 2px 4px rgba(255, 105, 180, 0.3);
            }
            50% {
                text-shadow: 
                    0 0 15px rgba(255, 182, 193, 1),
                    0 0 30px rgba(255, 182, 193, 0.8),
                    0 0 45px rgba(255, 182, 193, 0.6),
                    2px 2px 4px rgba(255, 105, 180, 0.4);
            }
        }

        .subtitle {
            font-size: 1.2rem;
            color: #9370DB;
            font-weight: 300;
            margin-top: -10px;
            opacity: 0.8;
        }

        .hearts {
            margin-top: 30px;
            font-size: 2rem;
            animation: heartBeat 1.5s ease-in-out infinite;
        }

        @keyframes heartBeat {
            0%, 100% {
                transform: scale(1);
            }
            25% {
                transform: scale(1.1);
            }
            50% {
                transform: scale(1);
            }
            75% {
                transform: scale(1.05);
            }
        }

        .petal {
            position: absolute;
            width: 15px;
            height: 15px;
            background: radial-gradient(circle, #FFB6C1, #FFC0CB);
            border-radius: 50% 0 50% 0;
            opacity: 0.7;
            animation: fall linear infinite;
            pointer-events: none;
        }

        @keyframes fall {
            0% {
                transform: translateY(-10vh) rotate(0deg);
                opacity: 0.7;
            }
            50% {
                opacity: 0.9;
            }
            100% {
                transform: translateY(110vh) rotate(360deg);
                opacity: 0;
            }
        }

        .sparkle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: white;
            border-radius: 50%;
            opacity: 0;
            animation: sparkleAnim 3s ease-in-out infinite;
            pointer-events: none;
            box-shadow: 0 0 10px rgba(255, 255, 255, 0.8);
        }

        @keyframes sparkleAnim {
            0%, 100% {
                opacity: 0;
                transform: scale(0);
            }
            50% {
                opacity: 1;
                transform: scale(1.5);
            }
        }

        .floating-emoji {
            position: absolute;
            font-size: 2rem;
            opacity: 0.6;
            animation: float 4s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0px) rotate(0deg);
            }
            50% {
                transform: translateY(-20px) rotate(10deg);
            }
        }

        @media (max-width: 768px) {
            .message {
                font-size: 2.5rem;
            }
            .notification-bell {
                font-size: 2rem;
            }
            .subtitle {
                font-size: 1rem;
            }
        }

        @media (max-width: 480px) {
            .message {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="notification-bell">🔔</div>
        <div class="message">
            Daisy, please reply to me, ma'am 🌼✨
        </div>
        <div class="subtitle">
            *waiting patiently with hopeful eyes* 🥺
        </div>
        <div class="hearts">
            💕 💗 💕
        </div>
    </div>

    <script>
        // Create floating petals
        function createPetal() {
            const petal = document.createElement('div');
            petal.className = 'petal';
            petal.style.left = Math.random() * 100 + 'vw';
            petal.style.animationDuration = (Math.random() * 3 + 5) + 's';
            petal.style.animationDelay = Math.random() * 5 + 's';
            document.body.appendChild(petal);

            setTimeout(() => {
                petal.remove();
            }, 10000);
        }

        // Create sparkles
        function createSparkle() {
            const sparkle = document.createElement('div');
            sparkle.className = 'sparkle';
            sparkle.style.left = Math.random() * 100 + 'vw';
            sparkle.style.top = Math.random() * 100 + 'vh';
            sparkle.style.animationDelay = Math.random() * 3 + 's';
            document.body.appendChild(sparkle);

            setTimeout(() => {
                sparkle.remove();
            }, 6000);
        }

        // Create floating emojis
        function createFloatingEmoji() {
            const emojis = ['🌸', '🌺', '💐', '🌻', '🦋', '✨', '💫', '⭐'];
            const emoji = document.createElement('div');
            emoji.className = 'floating-emoji';
            emoji.textContent = emojis[Math.floor(Math.random() * emojis.length)];
            emoji.style.left = Math.random() * 90 + 'vw';
            emoji.style.top = Math.random() * 90 + 'vh';
            emoji.style.animationDuration = (Math.random() * 2 + 3) + 's';
            emoji.style.animationDelay = Math.random() * 2 + 's';
            document.body.appendChild(emoji);
        }

        // Initialize animations
        setInterval(createPetal, 800);
        setInterval(createSparkle, 500);

        // Create initial floating emojis
        for (let i = 0; i < 8; i++) {
            createFloatingEmoji();
        }

        // Create initial petals
        for (let i = 0; i < 15; i++) {
            setTimeout(createPetal, i * 300);
        }

        // Create initial sparkles
        for (let i = 0; i < 20; i++) {
            setTimeout(createSparkle, i * 200);
        }
    </script>
</body>
</html>