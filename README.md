# Flowers-for-Babicas
<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>For Babicas ♡</title>

<style>

body {

  margin: 0;

  min-height: 100vh;

  display: flex;

  align-items: center;

  justify-content: center;

  text-align: center;

  background: #fff0f3;

  font-family: Georgia, serif;

  color: #793b50;

}

.card {

  padding: 30px 20px;

  max-width: 400px;

}

h1 { font-size: 30px; }

p { line-height: 1.8; }

button {

  background: #c94f70;

  color: white;

  border: 0;

  padding: 14px 25px;

  border-radius: 30px;

  font-size: 16px;

  cursor: pointer;

}

.flowers {

  font-size: 65px;

  margin: 35px 0;

  opacity: 0;

  transform: scale(.5);

  transition: 1.5s;

}

.flowers.show {

  opacity: 1;

  transform: scale(1);

}

.message {

  display: none;

  animation: appear 2s;

}

@keyframes appear {

  from {opacity:0; transform:translateY(15px);}

  to {opacity:1; transform:translateY(0);}

}

</style>

</head>

<body>

<div class="card">

  <h1>A bouquet for my Babicas ♡</h1>

  <p>A little surprise, made just for you.</p>

  <button onclick="openFlowers()">Open your flowers ♡</button>

  <div class="flowers" id="flowers">🌹🌹🌹</div>

  <div class="message" id="message">

    <p>

      I wish I could be there to give you these in person.

      Until that day comes, here's a little bouquet to remind

      you how special you are to me.

    </p>

    <p>

      I can't wait for the day I get to bring you real flowers

      in Portugal.

    </p>

    <p>Happy New Year, my Babicas ♡</p>

    <h3>With love, Your Walidzinho ♡</h3>

  </div>

</div>

<script>

function openFlowers() {

  document.getElementById("flowers").classList.add("show");

  document.getElementById("message").style.display = "block";

}

</script>

</body>

</html>
