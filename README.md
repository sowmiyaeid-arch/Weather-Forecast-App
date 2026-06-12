Intern Id:CITS3203
[Forecast.html](https://github.com/user-attachments/files/28866809/Forecast.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Weather Forecast App</title>
<style>
body{
    font-family: Arial, sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    background:#f4f4f4;
}
.container{
    background:white;
    padding:20px;
    border-radius:12px;
    box-shadow:0 4px 10px rgba(0,0,0,0.15);
    width:350px;
    text-align:center;
}
input{
    width:70%;
    padding:10px;
}
button{
    padding:10px 15px;
    cursor:pointer;
}
.weather{
    margin-top:20px;
}
</style>
</head>
<body>
<div class="container">
    <h2>Weather Forecast App</h2>
    <input type="text" id="city" placeholder="Enter city name">
    <button onclick="getWeather()">Search</button>
    <div class="weather" id="weather"></div>
</div>

<script>
async function getWeather(){
    const city = document.getElementById("city").value;
    const weatherDiv = document.getElementById("weather");

    if(!city){
        weatherDiv.innerHTML = "Please enter a city name.";
        return;
    }

    const url = `https://wttr.in/${city}?format=j1`;

    try{
        const response = await fetch(url);
        const data = await response.json();

        const current = data.current_condition[0];

        weatherDiv.innerHTML = `
            <h3>${city}</h3>
            <p><strong>Temperature:</strong> ${current.temp_C} °C</p>
            <p><strong>Humidity:</strong> ${current.humidity}%</p>
            <p><strong>Wind Speed:</strong> ${current.windspeedKmph} km/h</p>
            <p><strong>Condition:</strong> ${current.weatherDesc[0].value}</p>
        `;
    }catch(error){
        weatherDiv.innerHTML = "Unable to fetch weather data.";
    }
}
</script>
</body>
</html>                            
<img width="1920" height="1080" alt="Screenshot (48)" src="https://github.com/user-attachments/assets/d4d643f4-285f-4c45-b3f9-084802249dbb" />
<img width="1920" height="1080" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/ab8c275d-12ea-4822-b8a1-993d4c1afdc4" />
