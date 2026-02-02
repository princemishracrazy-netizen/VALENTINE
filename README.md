<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Valentine?</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            font-family: 'Arial', sans-serif;
            background: linear-gradient(180deg, #ffdde1 0%, #ee9ca7 100%);
            overflow: hidden; /* Keeps hearts from creating scrollbars */
            text-align: center;
        }

        h1 { color: #d32f2f; font-size: 3rem; text-shadow: 2px 2px white; }

        /* Button Styling */
        .buttons { position: relative; width: 100%; height: 200px; margin-top: 20px; }
        button {
            padding: 15px 40px;
            font-size: 1.5rem;
            cursor: pointer;
            border: none;
            border-radius: 50px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
        }
        #yesBtn { background-color: #ff4081; color: white; }
        #yesBtn:hover { transform: scale(1.1); background-color: #f50057; }
        
        #noBtn {
            background-color: #ffffff;
            color: #d32f2f;
            position: absolute;
            left: 50%;
            transform: translateX(50px);
        }

        /* Heart Animation */
        .heart-particle {
            position: absolute;
            top: -10%;
            color: #ff4081;
            font-size: 20px;
            user-select: none;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }

        #celebration { display: none; }
        .big-heart { font-size: 6rem; animation: pulse 1s infinite; }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>

    <div id="main-content">
        <div class="big-heart">💝</div>
        <h1>Will you be my Valentine?</h1>
        <div class="buttons">
            <button id="yesBtn" onclick="showYay()">Yes!</button>
            <button id="noBtn" onmouseover="moveButton()">No</button>
        </div>
    </div>

    <div id="celebration">
        <div class="big-heart">🎉💖✨</div>
        <h1>YAY! You’re my Valentine!</h1>
        <p style="font-size: 1.5rem; color: #d32f2f;">Best decision ever!</p>
    </div>

    <script>
        // Create falling hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart-particle');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 3 + 2) + 's';
            heart.style.opacity = Math.random();
            document.body.appendChild(heart);

            setTimeout(() => { heart.remove(); }, 5000);
        }
        setInterval(createHeart, 300);

        // Move the No button
        function moveButton() {
            const btn = document.getElementById('noBtn');
            const x = Math.random() * (window.innerWidth - btn.offsetWidth);
            const y = Math.random() * (window.innerHeight - btn.offsetHeight);
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
            btn.style.transform = 'none'; // Reset the initial centering
        }

        // Show the success screen
        function showYay() {
            document.getElementById('main-content').style.display = 'none';
            document.getElementById('celebration').style.display = 'block';
            // Trigger extra hearts for the win
            for(let i=0; i<50; i++) {
                setTimeout(createHeart, i * 50);
            }
        }
    </script>
</body>
</html>
