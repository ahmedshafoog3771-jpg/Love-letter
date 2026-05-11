# Love-letter
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Message For You</title>
    <style>
        :root {
            --primary-color: #ff4d6d;
            --bg-color: #fff0f3;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: var(--bg-color);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }

        .container {
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .container:hover {
            transform: scale(1.05);
        }

        /* Envelope Styling */
        .envelope {
            position: relative;
            width: 300px;
            height: 200px;
            background: #ff758f;
            border-radius: 0 0 5px 5px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .envelope::before {
            content: "";
            position: absolute;
            top: 0;
            z-index: 2;
            border-left: 150px solid transparent;
            border-right: 150px solid transparent;
            border-top: 100px solid #ff8fa3;
            transform-origin: top;
            transition: transform 0.4s ease-in-out;
        }

        /* Opened State */
        .container.open .envelope::before {
            transform: rotateX(180deg);
            z-index: 0;
        }

        /* The Card */
        .card {
            position: absolute;
            bottom: 10px;
            left: 10px;
            width: 280px;
            height: 180px;
            background: white;
            border-radius: 5px;
            padding: 20px;
            box-sizing: border-box;
            text-align: center;
            transition: transform 0.6s ease;
            z-index: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }

        .container.open .card {
            transform: translateY(-120px);
        }

        .card h2 {
            color: var(--primary-color);
            margin: 0 0 10px 0;
            font-size: 1.5rem;
        }

        .card p {
            font-size: 0.9rem;
            color: #555;
            line-height: 1.4;
            margin: 0;
        }

        .prompt {
            position: absolute;
            bottom: -50px;
            width: 100%;
            text-align: center;
            color: var(--primary-color);
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 2px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}
            40% {transform: translateY(-10px);}
            60% {transform: translateY(-5px);}
        }

        .heart {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            font-size: 2rem;
            z-index: 3;
        }
    </style>
</head>
<body>

    <div class="container" onclick="openLetter(this)">
        <div class="envelope">
            <div class="heart">❤️</div>
        </div>
        <div class="card">
            <h2>I love you</h2>
            <p>I just want to say that when life gets hard and exhausting, I want to be the reason you smile at the end of the day and the first hand you reach for when you need a reminder that you're loved beyond measure. I will always be there for you.</p>
        </div>
        <div class="prompt" id="instruction">Press Me</div>
    </div>

    <script>
        function openLetter(element) {
            element.classList.toggle('open');
            const prompt = document.getElementById('instruction');
            if(element.classList.contains('open')) {
                prompt.style.display = 'none';
            } else {
                prompt.style.display = 'block';
            }
        }
    </script>
</body>
</html>
