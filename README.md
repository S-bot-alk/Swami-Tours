# Swami-Tours


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Swami Tours & Travels | Bus Services</title>
<meta name="description" content="Book bus travel with Swami Tours & Travels. Chennai, Hyderabad, Vijayawada and Nellore routes.">
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f6fa;color:#222}
header{background:#092b55;color:white;padding:22px 15px;text-align:center}
header h1{margin:0;font-size:27px}
header p{margin:8px 0 0}
nav{background:#061d39;padding:13px;text-align:center}
nav a{color:white;text-decoration:none;margin:0 12px;font-weight:bold}
.hero{background:linear-gradient(120deg,#07376b,#0878b9);color:white;text-align:center;padding:65px 15px}
.hero h2{font-size:32px;margin:0 0 15px}
.hero p{font-size:17px}
.btn{display:inline-block;background:#ffb900;color:#172238;padding:12px 20px;border-radius:6px;text-decoration:none;font-weight:bold;margin:7px;border:0;cursor:pointer}
.container{max-width:1000px;margin:auto;padding:25px 16px}
h2.section{text-align:center;color:#092b55}
.routes{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:18px}
.card{background:white;padding:22px;border-radius:10px;box-shadow:0 3px 12px #0001;text-align:center}
.card h3{color:#07518a}
.card p{line-height:1.6}
form{background:white;padding:22px;border-radius:10px;max-width:600px;margin:auto;box-shadow:0 3px 12px #0001}
input,select,textarea{width:100%;padding:12px;margin:8px 0 15px;border:1px solid #ccc;border-radius:5px;font-size:15px}
button{width:100%;background:#087b45;color:white;padding:14px;border:0;border-radius:6px;font-size:16px;font-weight:bold;cursor:pointer}
.contact{text-align:center;background:#e3effb;padding:28px;border-radius:10px}
footer{background:#061d39;color:white;text-align:center;padding:20px}
</style>
</head>
<body>

<header>
<h1>SWAMI TOURS & TRAVELS</h1>
<p>Safe Journey • Comfortable Travel • Reliable Bus Services</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#routes">Bus Routes</a>
<a href="#booking">Booking</a>
<a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
<h2>Welcome to Swami Tours & Travels</h2>
<p>Your trusted bus travel service across South India.</p>
<a class="btn" href="#booking">Book Your Bus</a>
<a class="btn" href="https://wa.me/918008135671">WhatsApp Us</a>
</section>

<section class="container" id="routes">
<h2 class="section">Our Bus Services</h2>
<div class="routes">
<div class="card">
<h3>Chennai → Hyderabad</h3>
<p>Bus booking enquiries available.</p>
</div>
<div class="card">
<h3>Vijayawada → Chennai</h3>
<p>Bus booking enquiries available.</p>
</div>
<div class="card">
<h3>Vijayawada → Hyderabad</h3>
<p>Bus booking enquiries available.</p>
</div>
<div class="card">
<h3>Nellore → Hyderabad</h3>
<p>Bus booking enquiries available.</p>
</div>
</div>
</section>

<section class="container" id="booking">
<h2 class="section">Bus Booking Enquiry</h2>
<form onsubmit="sendBooking(event)">
<label>Passenger Name</label>
<input id="name" type="text" placeholder="Enter your name" required>

<label>Mobile Number</label>
<input id="mobile" type="tel" placeholder="Enter mobile number" required>

<label>From</label>
<select id="from" required>
<option value="">Select starting city</option>
<option>Chennai</option>
<option>Vijayawada</option>
<option>Nellore</option>
<option>Hyderabad</option>
</select>

<label>To</label>
<select id="to" required>
<option value="">Select destination</option>
<option>Chennai</option>
<option>Vijayawada</option>
<option>Nellore</option>
<option>Hyderabad</option>
</select>

<label>Journey Date</label>
<input id="date" type="date" required>

<label>Number of Passengers</label>
<input id="passengers" type="number" min="1" max="20" value="1" required>

<label>Additional Message</label>
<textarea id="message" placeholder="Any special requirements"></textarea>

<button type="submit">Send Booking Enquiry on WhatsApp</button>
</form>
</section>

<section class="container" id="contact">
<div class="contact">
<h2>Contact Swami Tours & Travels</h2>
<p>Call or WhatsApp us for bus booking enquiries.</p>
<h2>8008135671</h2>
<a class="btn" href="tel:+918008135671">Call Now</a>
<a class="btn" href="https://wa.me/918008135671">WhatsApp Now</a>
</div>
</section>

<footer>
<p>© 2026 Swami Tours & Travels. All Rights Reserved.</p>
<p>South India Bus Services</p>
</footer>

<script>
function sendBooking(event){
event.preventDefault();

const name=document.getElementById("name").value.trim();
const mobile=document.getElementById("mobile").value.trim();
const from=document.getElementById("from").value;
const to=document.getElementById("to").value;
const date=document.getElementById("date").value;
const passengers=document.getElementById("passengers").value;
const message=document.getElementById("message").value.trim();

if(from===to){
alert("Starting city and destination cannot be the same.");
return;
}

const text =
"BUS BOOKING ENQUIRY - SWAMI TOURS & TRAVELS\n\n"+
"Name: "+name+"\n"+
"Mobile: "+mobile+"\n"+
"From: "+from+"\n"+
"To: "+to+"\n"+
"Journey Date: "+date+"\n"+
"Passengers: "+passengers+"\n"+
"Message: "+message;

const url="https://wa.me/918008135671?text="+encodeURIComponent(text);
window.open(url,"_blank");
}
</script>

</body>
</html>
