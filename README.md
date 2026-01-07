<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>CYBER — SYSTEM ERROR</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            background: black;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Courier New', monospace;
        }

        .text {
            color: #b00000;
            font-size: clamp(20px, 4vw, 48px);
            letter-spacing: 4px;
            text-align: center;
            animation: glitch 1.5s infinite;
        }

        @keyframes glitch {
            0% { opacity: 1; }
            20% { opacity: 0.8; }
            40% { opacity: 1; }
            60% { opacity: 0.6; }
            80% { opacity: 1; }
            100% { opacity: 0.9; }
        }
    </style>
</head>
<body>
    <div class="text">CYBER — SYSTEM ERROR</div>
</body>
</html>
