<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For You ♡</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ffe4ec, #fcefff);
            font-family: Arial, sans-serif;
            overflow: hidden;
        }

        .card {
            width: 90%;
            max-width: 420px;
            padding: 40px 30px;
            text-align: center;
            background: rgba(255, 255, 255, 0.75);
            border-radius: 25px;
            box-shadow: 0 10px 30px rgba(180, 100, 130, 0.15);
            backdrop-filter: blur(10px);
            animation: muncul 1s ease;
        }

        .heart {
            font-size: 55px;
            animation: detak 1.5s infinite;
            margin-bottom: 15px;
        }

        h1 {
            color: #d85c82;
            margin-bottom: 15px;
            font-size: 28px;
        }

        #typing {
            color: #555;
            line-height: 1.7;
            min-height: 85px;
        }

        button {
            margin-top: 25px;
            border: none;
            padding: 12px 22px;
            border-radius: 30px;
            background: #e87598;
            color: white;
            font-size: 15px;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            transform: scale(1.05);
            background: #d85c82;
        }

        #secret {
            margin-top: 20px;
            color: #d85c82;
            font-weight: bold;
            opacity: 0;
            transition: 0.8s;
        }

        .floating-heart {
            position: absolute;
            bottom: -30px;
            font-size: 20px;
            animation: naik 5s linear forwards;
            opacity: 0.7;
        }

        @keyframes detak {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.15);
            }
        }

        @keyframes muncul {
            from {
                opacity: 0;
                transform: translateY(25px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes naik {
            from {
                transform: translateY(0) rotate(0deg);
                opacity: 0;
            }
            20% {
                opacity: 0.8;
            }
            to {
                transform: translateY(-110vh) rotate(360deg);
                opacity: 0;
            }
        }
    </style>
</head>

<body>

    <div class="card">

        <div class="heart">♡</div>

        <h1>For You</h1>

        <p id="typing"></p>

        <button onclick="showSecret()">
            klik ini ♡
        </button>

        <p id="secret">
            timaciyy yyaa sayangg sudaa datang dalam hidup akuu.
            semoga semesta selalu memberi kebahagiaan bagi kita selamanya.
        </p>

    </div>

    <script>

        // Teks yang muncul satu per satu
        const text =
        "akuu gapunyaa kata kata yang bisa aku ucapin ke kamu, aku cuma bilang aku bener bener sayang bangeyt sama kamu, iloveyou3000, iloveyouforever. ♡";

        let i = 0;

        function typingEffect() {
            if (i < text.length) {
                document.getElementById("typing").innerHTML += text.charAt(i);
                i++;
                setTimeout(typingEffect, 35);
            }
        }

        typingEffect();


        // Pesan rahasia
        function showSecret() {
            const secret = document.getElementById("secret");

            secret.style.opacity = "1";
        }


        // Hati yang terbang
        function createHeart() {

            const heart = document.createElement("div");

            heart.classList.add("floating-heart");
            heart.innerHTML = "♡";

            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration =
                (3 + Math.random() * 4) + "s";

            document.body.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 7000);
        }

        setInterval(createHeart, 700);

    </script>

</body>
</html>
