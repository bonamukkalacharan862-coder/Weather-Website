<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Weather App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="card">

  <h1>🌦 Weather App</h1>

  <input type="text" id="city" placeholder="Enter city name">

  <button onclick="getWeather()">Search</button>

  <div id="weather"></div>

</div>

<script src="script.js"></script>

</body>
</html>body{
    margin:0;
    padding:0;
    font-family:Arial;
    background:linear-gradient(135deg,#00c6ff,#0072ff);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.card{
    background:white;
    padding:30px;
    border-radius:20px;
    text-align:center;
    width:320px;
    box-shadow:0 0 20px rgba(0,0,0,0.2);
}

input{
    width:90%;
    padding:12px;
    border-radius:10px;
    border:1px solid gray;
    margin-top:10px;
}

button{
    margin-top:15px;
    padding:12px 25px;
    border:none;
    border-radius:10px;
    background:#0072ff;
    color:white;
    cursor:pointer;
    font-size:16px;
}

#weather{
    margin-top:20px;
    font-size:18px;
}async function getWeather(){

    const city = document.getElementById("city").value;

    const apiKey = "YOUR_API_KEY";

    const url =
    `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`;

    const response = await fetch(url);

    const data = await response.json();

    document.getElementById("weather").innerHTML = `
        <h2>${data.name}</h2>
        <p>🌡 Temperature: ${data.main.temp}°C</p>
        <p>☁ Weather: ${data.weather[0].main}</p>
        <p>💧 Humidity: ${data.main.humidity}%</p>
        <p>🌬 Wind Speed: ${data.wind.speed} km/h</p>
    `;
}
