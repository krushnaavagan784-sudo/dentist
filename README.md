# dentist
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SmileCare Dental Clinic</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
}

body{
line-height:1.6;
}

/* NAVBAR */

nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 8%;
background:#0a4f8a;
color:white;
}

nav h2{
font-size:24px;
}

nav ul{
display:flex;
list-style:none;
}

nav ul li{
margin-left:25px;
}

nav ul li a{
color:white;
text-decoration:none;
font-size:16px;
}

/* HERO */

.hero{
height:90vh;
background:url("https://images.unsplash.com/photo-1588776814546-ec7e23a0f6a6") center/cover;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
color:white;
}

.hero h1{
font-size:48px;
margin-bottom:20px;
}

.hero p{
font-size:20px;
margin-bottom:30px;
}

.hero button{
padding:15px 30px;
font-size:18px;
background:#00b4d8;
border:none;
color:white;
border-radius:6px;
cursor:pointer;
}

/* ABOUT */

.about{
padding:80px 10%;
text-align:center;
}

.about h2{
font-size:32px;
margin-bottom:20px;
}

/* SERVICES */

.services{
background:#f4f9ff;
padding:80px 10%;
text-align:center;
}

.services h2{
font-size:32px;
margin-bottom:40px;
}

.service-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:25px;
}

.service{
background:white;
padding:25px;
border-radius:10px;
box-shadow:0 0 10px rgba(0,0,0,0.1);
}

/* REVIEWS */

.reviews{
padding:80px 10%;
text-align:center;
}

.review-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
margin-top:30px;
}

.review{
background:#f4f4f4;
padding:25px;
border-radius:10px;
}

/* BOOKING */

.booking{
background:#f4f9ff;
padding:80px 10%;
text-align:center;
}

form{
max-width:500px;
margin:auto;
}

input,textarea{
width:100%;
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:5px;
}

button.submit{
width:100%;
padding:12px;
background:#0a4f8a;
color:white;
border:none;
font-size:16px;
border-radius:5px;
cursor:pointer;
}

/* MAP */

.map{
padding:80px 10%;
text-align:center;
}

iframe{
width:100%;
height:350px;
border:0;
}

/* FOOTER */

footer{
background:#0a4f8a;
color:white;
text-align:center;
padding:20px;
margin-top:40px;
}

/* WHATSAPP BUTTON */

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:15px;
border-radius:50%;
font-size:22px;
text-decoration:none;
}

/* MOBILE */

@media(max-width:768px){

.hero h1{
font-size:34px;
}

}

</style>
</head>

<body>

<!-- NAVBAR -->

<nav>

<h2>SmileCare Clinic</h2>

<ul>
<li><a href="#">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#booking">Book Now</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>

<!-- HERO -->

<section class="hero">

<div>
<h1>Professional Dental Care</h1>
<p>Healthy smiles for you and your family</p>

<a href="#booking">
<button>Book Appointment</button>
</a>

</div>

</section>

<!-- ABOUT -->

<section class="about" id="about">

<h2>About Our Clinic</h2>

<p>
SmileCare Dental Clinic provides modern dental treatments with
experienced dentists and advanced equipment. Our goal is to
give every patient a healthy and confident smile.
</p>

</section>

<!-- SERVICES -->

<section class="services" id="services">

<h2>Our Services</h2>

<div class="service-grid">

<div class="service">
<h3>Teeth Cleaning</h3>
<p>Professional dental cleaning for healthy teeth.</p>
</div>

<div class="service">
<h3>Teeth Whitening</h3>
<p>Brighten your smile with safe whitening.</p>
</div>

<div class="service">
<h3>Dental Implants</h3>
<p>Permanent replacement for missing teeth.</p>
</div>

<div class="service">
<h3>Braces</h3>
<p>Straighten teeth and improve your smile.</p>
</div>

</div>

</section>

<!-- REVIEWS -->

<section class="reviews">

<h2>Patient Reviews</h2>

<div class="review-grid">

<div class="review">
⭐ ⭐ ⭐ ⭐ ⭐  
<p>Excellent dentist and very friendly staff!</p>
</div>

<div class="review">
⭐ ⭐ ⭐ ⭐ ⭐  
<p>The clinic is very clean and professional.</p>
</div>

<div class="review">
⭐ ⭐ ⭐ ⭐ ⭐  
<p>Best dental treatment I ever had.</p>
</div>

</div>

</section>

<!-- BOOKING -->

<section class="booking" id="booking">

<h2>Book an Appointment</h2>

<form>

<input type="text" placeholder="Your Name" required>

<input type="tel" placeholder="Phone Number" required>

<input type="date" required>

<textarea placeholder="Your dental problem"></textarea>

<button class="submit">Book Appointment</button>

</form>

</section>

<!-- MAP -->

<section class="map" id="contact">

<h2>Find Our Clinic</h2>

<iframe
src="https://maps.google.com/maps?q=dental%20clinic&t=&z=13&ie=UTF8&iwloc=&output=embed">
</iframe>

</section>

<!-- FOOTER -->

<footer>

<p>© 2026 SmileCare Dental Clinic | All Rights Reserved</p>

</footer>

<!-- WHATSAPP BUTTON -->

<a class="whatsapp" href="https://wa.me/919999999999">💬</a>

</body>
</html>
