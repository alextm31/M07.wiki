<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inazuma Eleven</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>⚡ Inazuma Eleven ⚡</h1>
        <p>Benvingut al món del futbol més espectacular!</p>
    </header>
    <main>
        <section id="info">
            <h2>Sobre Inazuma Eleven</h2>
            <p>Inazuma Eleven és una sèrie d'anime i videojocs sobre futbol amb tècniques especials increïbles.</p>
            <button onclick="mostrarMissatge()">Descobreix més</button>
            <p id="missatge" style="display:none;">El capità de l'equip és Endou Mamoru! ⚽</p>
        </section>
    </main>
    <script src="script.js"></script>
</body>
</html>

body {
    font-family: Arial, sans-serif;
    text-align: center;
    background-color: #f0f0f0;
    color: #333;
    margin: 0;
    padding: 0;
}

header {
    background-color: #ffcc00;
    padding: 20px;
    font-size: 24px;
    font-weight: bold;
}

button {
    background-color: #008cff;
    color: white;
    border: none;
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
    margin-top: 20px;
    border-radius: 5px;
}

button:hover {
    background-color: #005bb5;
}