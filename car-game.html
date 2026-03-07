<?php
// LANGUAGE 1: PHP (Server-side Logic)
// This could handle a high-score database connection.
$gameTitle = "Polyglot Ultra Racer 2026";
$initialScore = 0;
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title><?php echo $gameTitle; ?></title>
    
    <style>
        body { margin: 0; background: #111; overflow: hidden; font-family: sans-serif; }
        #game-wrap { position: relative; width: 400px; height: 600px; margin: 20px auto; border: 5px solid #444; overflow: hidden; }
        #road { 
            width: 100%; height: 100%; 
            background: url('https://img.freepik.com/free-photo/asphalt-road-texture_23-2148886054.jpg'); 
            background-size: cover;
            position: absolute; animation: moveRoad 2s linear infinite;
        }
        @keyframes moveRoad { from { background-position: 0 0; } to { background-position: 0 600px; } }
        
        #player {
            width: 50px; height: 90px;
            position: absolute; bottom: 20px; left: 175px;
            background: url('https://cdn-icons-png.flaticon.com/512/741/741407.png') no-repeat center;
            background-size: contain; transition: left 0.1s;
        }
        .ui { position: absolute; color: white; padding: 10px; z-index: 10; background: rgba(0,0,0,0.7); width: 100%; }
        py-script { display: none; } /* Hide Python output unless needed */
    </style>

    <link rel="stylesheet" href="https://pyscript.net/releases/2024.1.1/core.css" />
    <script type="module" src="https://pyscript.net/releases/2024.1.1/core.js"></script>
</head>
<body>

    <div id="game-wrap">
        <div class="ui">
            <b><?php echo $gameTitle; ?></b><br>
            Score: <span id="score"><?php echo $initialScore; ?></span> | 
            Speed: <span id="py-speed">Loading...</span>
        </div>
        <div id="road"></div>
        <div id="player"></div>
    </div>

    <script>
        const player = document.getElementById('player');
        let pos = 175;
        let score = 0;

        document.addEventListener('keydown', (e) => {
            if (e.key === "ArrowLeft" && pos > 50) pos -= 20;
            if (e.key === "ArrowRight" && pos < 300) pos += 20;
            player.style.left = pos + "px";
            
            // Increment score on move
            score++;
            document.getElementById('score').innerText = score;
        });
    </script>

    <section class="pyscript">
        <script type="py">
            from pyscript import display
            import js

            # Python logic to calculate a "virtual speed" based on JS score
            def update_speed():
                try:
                    current_score = int(js.document.getElementById('score').innerText)
                    speed = 60 + (current_score * 0.5)
                    js.document.getElementById('py-speed').innerText = f"{speed} KM/H"
                except:
                    pass

            # Update the speed display every half second
            import asyncio
            async def main():
                while True:
                    update_speed()
                    await asyncio.sleep(0.5)

            asyncio.ensure_future(main())
        </script>
    </section>

    </body>
</html>