# EV-Charging-Stations-Website
<!DOCTYPE html> 
<html lang="en"> 
<head> 
<meta charset="UTF-8" /> 
<meta name="viewport" content="width=device-width, initial-scale=1.0" /> <title>EV Charging Stations in Maharashtra</title> 
<style> 
/* GENERAL RESET */ 
* {margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif;} body {background: #f0f4f8; color: #333;} 
/* NAVIGATION */ 
nav { 
background: rgba(30,30,47,0.85); 
backdrop-filter: blur(10px); 
display: flex; 
justify-content: space-between; 
padding: 1rem 2rem; 
position: sticky; 
top: 0; 
z-index: 1000; 
box-shadow: 0 3px 10px rgba(0,0,0,0.25); 
} 
nav h1 { 
color: #00e676; 
font-size: 1.7rem; 
letter-spacing: 1px; 
} 
nav ul {display: flex; list-style: none;} 
nav ul li {margin-left: 25px;} 
nav ul li a { 
color: white; 
text-decoration: none; 
font-weight: 500; 
transition: 0.3s; 
} 
nav ul li a:hover {color: #00e676;} 
/* HERO SECTION */ 
.hero { 
background: linear-gradient(120deg, #00e676, #00b0ff); 
color: white; 
text-align: center; 
padding: 120px 20px; 
position: relative; 
overflow: hidden;
} 
/* Floating Animated Circles */ 
.circle { 
position: absolute; 
border-radius: 50%; 
background: rgba(255,255,255,0.22); 
animation: float 8s infinite ease-in-out; 
} 
@keyframes float { 
0% {transform: translateY(0);} 
50% {transform: translateY(-30px);} 
100% {transform: translateY(0);} 
} 
.circle:nth-child(1){width:150px; height:150px; top:10%; left:15%; animation-duration:9s;} .circle:nth-child(2){width:100px; height:100px; bottom:20%; right:25%; animation-duration:7s;} 
.circle:nth-child(3){width:130px; height:130px; top:60%; right:10%; 
animation-duration:11s;} 
.hero h2 {font-size: 3rem; font-weight: 600; margin-bottom: 15px;} 
.hero p {font-size: 1.2rem; opacity: 0.9;} 
.btn { 
display: inline-block; 
background: white; 
color: #1e1e2f; 
padding: 12px 30px; 
margin-top: 25px; 
font-weight: 600; 
border-radius: 30px; 
text-decoration: none; 
transition: 0.3s ease; 
box-shadow: 0 4px 10px rgba(0,0,0,0.25); 
} 
.btn:hover { 
background: #1e1e2f; 
color: #00e676; 
transform: scale(1.05); 
} 
/* STATIONS SECTION */ 
.stations {padding: 60px 20px; text-align: center;} 
.stations h2 {font-size: 2rem; color: #00b0ff; margin-bottom: 25px;} 
/* SEARCH BAR */ 
.search-bar input { 
width: 100%; max-width: 500px;
padding: 12px; 
border-radius: 30px; 
border: 2px solid #00b0ff; 
font-size: 1rem; 
outline: none; 
box-shadow: 0px 4px 12px rgba(0,0,0,0.1); 
transition: 0.3s; 
} 
.search-bar input:focus { 
border-color: #00e676; 
box-shadow: 0 4px 18px rgba(0,230,118,0.4); 
} 
/* STATION CARDS */ 
.station-list { 
margin-top: 40px; 
display: flex; 
flex-wrap: wrap; 
justify-content: center; 
gap: 20px; 
} 
.station { 
background: white; 
width: 250px; 
padding: 18px; 
border-radius: 12px; 
box-shadow: 0 4px 12px rgba(0,0,0,0.1); 
transition: transform 0.3s, box-shadow 0.3s; 
cursor: pointer; 
} 
.station:hover { 
transform: translateY(-10px); 
box-shadow: 0 8px 20px rgba(0,0,0,0.25); 
} 
.station h3 {color: #00b0ff; margin-bottom: 8px; font-size: 1.3rem; font-weight: 600;} .station p {color: #555; font-size: 0.95rem;} 
.station a {text-decoration: none; color: inherit;} 
footer { 
background: #1e1e2f; 
color: #ccc; 
text-align: center; 
padding: 15px; 
margin-top: 40px; 
} 
</style> 
</head>
<body> 
<nav> 
<h1>⚡ EV Charge Hub Maharashtra</h1> 
<ul> 
<li><a href="#home">Home</a></li> 
<li><a href="#stations">Stations</a></li> 
</ul> 
</nav> 
<section class="hero" id="home"> 
<div class="circle"></div> 
<div class="circle"></div> 
<div class="circle"></div> 
<h2>Find EV Charging Stations Across Maharashtra</h2> 
<p>Search and open EV charging stations directly on Google Maps.</p> <a href="#stations" class="btn">Find Stations</a> 
</section> 
<section class="stations" id="stations"> 
<h2>Charging Stations by District</h2> 
<div class="search-bar"> 
<input id="search" onkeyup="filterStations()" placeholder="Search by district name..." /> </div> 
<div class="station-list" id="stationList"> 
<!-- FULL STATION LIST ADDED HERE --> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Ahmednagar" target="_blank"><h3>Ahmednagar</h3><p>EV charging hubs across Ahmednagar district</p></a></div> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Akola" target="_blank"><h3>Akola</h3><p>EV charging stations throughout Akola district</p></a></div> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Amravati" target="_blank"><h3>Amravati</h3><p>EV charging points in Amravati district</p></a></div> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Aurangabad" target="_blank"><h3>Aurangabad</h3><p>EV stations across Aurangabad district</p></a></div>
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Beed" target="_blank"><h3>Beed</h3><p>EV chargers in Beed district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Bhandara" target="_blank"><h3>Bhandara</h3><p>EV charging points in Bhandara</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Buldhana" target="_blank"><h3>Buldhana</h3><p>EV stations across Buldhana</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Chandrapur" target="_blank"><h3>Chandrapur</h3><p>Charging hubs in Chandrapur district</p></a></div> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Dhule" target="_blank"><h3>Dhule</h3><p>EV stations in Dhule district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Gadchiroli" target="_blank"><h3>Gadchiroli</h3><p>EV charging points in Gadchiroli</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Gondia" target="_blank"><h3>Gondia</h3><p>EV stations in Gondia district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Hingoli" target="_blank"><h3>Hingoli</h3><p>EV chargers across Hingoli district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Jalgaon" target="_blank"><h3>Jalgaon</h3><p>EV stations in Jalgaon district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Jalna" target="_blank"><h3>Jalna</h3><p>Charging points across Jalna district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Kolhapur" target="_blank"><h3>Kolhapur</h3><p>EV charging hubs in Kolhapur</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Latur" target="_blank"><h3>Latur</h3><p>EV chargers in Latur district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Mumbai+City" target="_blank"><h3>Mumbai City</h3><p>EV charging stations in Mumbai City</p></a></div> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Mumbai+Suburban" target="_blank"><h3>Mumbai Suburban</h3><p>EV chargers in Mumbai suburbs</p></a></div> 
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Nagpur" target="_blank"><h3>Nagpur</h3><p>EV stations across Nagpur district</p></a></div>
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Nanded" target="_blank"><h3>Nanded</h3><p>Charging points in Nanded district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Nandurbar" target="_blank"><h3>Nandurbar</h3><p>EV chargers across Nandurbar</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Nashik" target="_blank"><h3>Nashik</h3><p>EV charging points in Nashik district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Osmanabad" target="_blank"><h3>Osmanabad</h3><p>EV stations across Osmanabad</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Palghar" target="_blank"><h3>Palghar</h3><p>Charging hubs in Palghar district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Parbhani" target="_blank"><h3>Parbhani</h3><p>EV charging stations in Parbhani</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Pune" target="_blank"><h3>Pune</h3><p>EV stations in Pune district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Raigad" target="_blank"><h3>Raigad</h3><p>EV charging points in Raigad</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Ratnagiri" target="_blank"><h3>Ratnagiri</h3><p>EV chargers in Ratnagiri district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Sangli" target="_blank"><h3>Sangli</h3><p>EV stations across Sangli district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Satara" target="_blank"><h3>Satara</h3><p>EV chargers in Satara district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Sindhudurg" target="_blank"><h3>Sindhudurg</h3><p>EV charging points in Sindhudurg</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Solapur" target="_blank"><h3>Solapur</h3><p>EV stations across Solapur district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Thane" target="_blank"><h3>Thane</h3><p>EV chargers across Thane district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Wardha" target="_blank"><h3>Wardha</h3><p>EV stations in Wardha district</p></a></div> <div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Washim" target="_blank"><h3>Washim</h3><p>EV charging points in Washim</p></a></div>
<div class="station"><a 
href="https://www.google.com/maps/search/EV+Charging+Station+Yavatmal" target="_blank"><h3>Yavatmal</h3><p>EV chargers across Yavatmal district</p></a></div> <!-- Pune Stations --> 
<div class="station"> 
<a 
href="https://www.google.com/maps/search/Wurth+E-Motion+EV+Charging+Station+Pune" target="_blank"> 
<h3>Wurth E-Motion</h3> 
<p>463/A, Opposite Golden Bakery, Gultekadi, Salisbury Park, Pune 411037 | 3.3kW EV Charger</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/ChargeGrid+EV+Charging+Station+Pune" target="_blank"> 
<h3>Hadapsar,Pune</h3> 
<p>Amanora Park Town, Magarpatta Road, Hadapsar, Pune 411028 | CCS DC Connector, 50kW, 1 Connector</p> 
</a> 
</div> 
<div class="station"> 
<a 
href="https://www.google.com/maps/search/Oxy+Ultima+1+EV+Charging+Station+Pune" target="_blank"> 
<h3>Wagholi,Pune</h3> 
<p>Oxy Ultima Club House, Siddhant Divine, Kesnand Road, Wagholi, Pune 412207 | 16 Amp Socket, 3.3kWh</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/Indira+EV+Charging+Station+Pune" target="_blank"> 
<h3>Indapur Taluka</h3> 
<p>Anthurne, Baramati Road, Indapur Taluka, Pune 413114</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/Power+Bank+EV+Charging+Station+Pune" target="_blank"> 
<h3>Viman Nagar,Pune EV</h3> 
<p>Nagar Road, No. 8, Viman Nagar, Clover Park, Pune 411014</p> 
</a> 
</div>
<div class="station"> 
<a 
href="https://www.google.com/maps/search/Tata+Power+Charging+Station+Wagholi+Pune" target="_blank"> 
<h3>Wagholi 2, Pune</h3> 
<p>Wable Wasti, Sai Satyam Park, Wagholi, Pune 412207 | 3.3kW EV Charger</p> </a> 
</div> 
<div class="station"> 
<a 
href="https://www.google.com/maps/search/Tata+Power+EZ+Charge+EV+Station+Pune" target="_blank"> 
<h3>Vadhi,Pune</h3> 
<p>Agarkar Nagar, Vadhi, Pune, 411001 | Type 2 AC Connector</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/Tata+EV+Charging+Station+Khadki+Pune" target="_blank"> 
<h3>Khadki,Pune</h3> 
<p>15, Maulodina Marg, Chikhalwadi, Khadki, Pune 411003 | Type 2 AC Connector</p> </a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/Tata+EV+Charging+Station+Aundh+Pune" target="_blank"> 
<h3>Aundh,Pune</h3> 
<p>Nanasaheb Gaikwad IT Park, Sarjaa Road, Sahil Park, Aundh, Pune 411007 | Type 2 AC Connector</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/BP+Pulse+Charging+Station+Aundh+Pune" target="_blank"> 
<h3>Parihar Chowk,Aundh,Pune</h3> 
<p>Westend Mall, 1st Floor, Parihar Chowk, Aundh, Pune 411007 | CCS DC Connector, 60kW, 2 Connectors</p> 
</a> 
</div> 
<div class="station">
<a 
href="https://www.google.com/maps/search/GoEGO+EV+Charging+Station+Aundh+Pune" target="_blank"> 
<h3>Wireless Colony,Aundh,Pune</h3> 
<p>Harmony Society, Westend Mall, Ward No. 8, Wireless Colony, Aundh, Pune 411007 | Type 2 AC Connector, 3.3kW, 2 Connectors</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/Evigo+Charging+Station+Vadgaon+Pune" target="_blank"> 
<h3>Vadagaon,Pune</h3> 
<p>Siddhivinayak EVRS, Meenakshipuram, Budruk, Vadgaon, Pune 411041 | Type 2 AC Connector, 9.9kW, 3 Connectors</p> 
</a> 
</div> 
<div class="station"> 
<a 
href="https://www.google.com/maps/search/EV+Charging+Station+Shukrawar+Peth+Pune" target="_blank"> 
<h3>Shukrawar Peth,Pune</h3> 
<p>Subhash Nagar, Shukrawar Peth, Pune 411002 | Wall Socket, 18kW, 2 Connectors</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/Kazam+Charging+Station+Baner+Pune" target="_blank"> 
<h3>Baner Road,Aundh,Pune</h3> 
<p>Shop D, Sai Heritage Society, Near Medi Point Hospital, Baner Link Road 4, Aundh, Pune 411007 | Type 2 AC Connector</p> 
</a> 
</div> 
<div class="station"> 
<a 
href="https://www.google.com/maps/search/SafeCharge+EV+Charging+Station+Viman+Nag ar+Pune" target="_blank"> 
<h3>Viman Nagar 2,Pune</h3> 
<p>Rudra Motors, Nagar Road, Sakore Nagar, Viman Nagar, Pune 411014 | Type 2 AC Connector</p> 
</a> 
</div> 
<div class="station">
<a href="https://www.google.com/maps/search/Bolt+EV+Charging+Point+Wagholi+Pune" target="_blank"> 
<h3>Avhalwadi-Wagholi Road,Pune</h3> 
<p>R1 Moto, Near Hotel Garwa, Avhalwadi-Wagholi Road, Pune 412207 | Type 2 AC Connector, 3.3kWh</p> 
</a> 
</div> 
<div class="station"> 
<a href="https://www.google.com/maps/search/EV+Charging+Station+Wanawadi+Pune" target="_blank"> 
<h3>Wanwadi,Pune</h3> 
<p>Abhijit Savarkar Office, Vitthal Rao Shivarkar Road, Wanawadi Gaon, Wanwadi, Pune 411040 | CCS DC Connector, 3 Connectors</p> 
</a> 
</div> 
</div> 
</section> 
<footer> 
<p>© 2025 EV Charge Hub Maharashtra | All rights reserved.</p> 
</footer> 
<script> 
function filterStations() { 
const input = document.getElementById('search').value.toLowerCase(); const stations = document.querySelectorAll('.station'); 
stations.forEach(station => { 
const text = station.innerText.toLowerCase(); 
station.style.display = text.includes(input) ? 'block' : 'none'; 
}); 
} 
</script> 
</body> 
</html>
