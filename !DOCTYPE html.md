#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Prabhleen (nonu), Will You Be My Valentine? 💕</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 0;  
            height: 100vh;  
            display: flex;  
            flex-direction: column;  
            justify-content: center;  
            align-items: center;  
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);  
            font-family: 'Arial', sans-serif;  
            overflow: hidden;  
            color: #721b1b;  
        }  
        h1 {  
            font-size: 2.5em;  
            text-align: center;  
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);  
            margin-bottom: 2em;  
            animation: pulse 2s infinite;  
            line-height: 1.2;  
        }  
        @keyframes pulse {  
            0%, 100% { transform: scale(1); }  
            50% { transform: scale(1.05); }  
        }  
        .buttons {  
            display: flex;  
            gap: 2em;  
        }  
        button {  
            padding: 1em 2em;  
            font-size: 1.5em;  
            border: none;  
            border-radius: 50px;  
            cursor: pointer;  
            transition: all 0.3s ease;  
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);  
        }  
        #yes {  
            background: linear-gradient(45deg, #ff6b6b, #ee5a52);  
            color: white;  
        }  
        #no {  
            background: linear-gradient(45deg, #bdc3c7, #95a5a6);  
            color: #2c3e50;  
            position: relative;  
        }  
        #success {  
            display: none;  
            flex-direction: column;  
            align-items: center;  
            text-align: center;  
        }  
        #phone {  
            font-size: 3em;  
            font-weight: bold;  
            color: #e74c3c;  
            margin: 1em 0;  
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);  
        }  
        #message {  
            font-size: 2em;  
            font-weight: bold;  
            color: #8e44ad;  
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);  
        }  
        .flower {  
            position: absolute;  
            pointer-events: none;  
            animation: fall linear infinite;  
            font-size: 1.5em;  
        }  
        @keyframes fall {  
            0% {  
                transform: translateY(-100vh) rotate(0deg);  
                opacity: 1;  
            }  
            100% {  
                transform: translateY(100vh) rotate(360deg);  
                opacity: 0;  
            }  
        }  
        @media (max-width: 600px) {  
            h1 { font-size: 2em; }  
            button { font-size: 1.2em; padding: 0.8em 1.5em; }  
            #phone { font-size: 2em; }  
            #message { font-size: 1.5em; }  
        }  
    </style>  
</head>  
<body>  
    <h1>Prabhleen (nonu),<br>Will you be my Valentine? 💖</h1>  
    <div class="buttons">  
        <button id="yes">Yes 😍</button>  
        <button id="no">No</button>  
    </div>  
  
    <div id="success">  
        <div id="phone">9315750008</div>  
        <div id="message">Call on this number and say I love you 💕</div>  
    </div>  
  
    <script>  
        const noBtn = document.getElementById('no');  
        const yesBtn = document.getElementById('yes');  
        const buttons = document.querySelector('.buttons');  
        const success = document.getElementById('success');  
  
        noBtn.addEventListener('click', (e) => {  
            const rect = noBtn.getBoundingClientRect();  
            const x = e.clientX - rect.left;  
            const y = e.clientY - rect.top;  
  
            const moveX = (Math.random() - 0.5) * 200;  
            const moveY = (Math.random() - 0.5) * 200;  
  
            noBtn.style.transform = `translate(${moveX}px, ${moveY}px)`;  
            noBtn.style.transition = 'transform 0.1s ease-out';  
  
            setTimeout(() => {  
                noBtn.style.transform = '';  
            }, 100);  
        });  
  
        yesBtn.addEventListener('click', () => {  
            buttons.style.display = 'none';  
            success.style.display = 'flex';  
            startFlowers();  
        });  
  
        function startFlowers() {  
            setInterval(() => {  
                const flower = document.createElement('div');  
                flower.className = 'flower';  
                flower.innerHTML = ['🌹', '🌺', '🌸', '💐', '🌷'][Math.floor(Math.random() * 5)];  
                flower.style.left = Math.random() * 100 + 'vw';  
                flower.style.animationDuration = (Math.random() * 3 + 2) + 's';  
                flower.style.animationDelay = Math.random() * 2 + 's';  
                document.body.appendChild(flower);  
  
                setTimeout(() => {  
                    flower.remove();  
                }, 5000);  
            }, 200);  
        }  
    </script>  
</body>  
</html>  
