# Bootstrap Forms
Q2-SW2
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Index.html</title>
</head>

<!-- CSS -->
<link rel="stylesheet" href="style.css">

<!-- Latest compiled and minified CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Latest compiled JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>

<body>
    
<nav class="navbar navbar-expand-sm navbar-dark bg-dark">
  <div class="container-fluid">
    <a class="navbar-brand" href="ob.jpg">
      <img src="ob.jpg" style="width:40px;" class="rounded-pill"> 
    </a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mynavbar">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="mynavbar">
      <ul class="navbar-nav me-auto">
        <li class="nav-item">
          <a class="nav-link" href="index.html">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="about.html">About Us</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="enroll.html">Enroll</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="contact.html">Contact Us</a>
        </li>
      </ul>
      <form class="d-flex">
        <input class="form-control me-2" type="text" placeholder="Search">
        <button class="btn btn-primary" type="button">Search</button>
      </form>
    </div>
  </div>
</nav>

<!-- MAIN SECTION -->
<div >
<br>
<div class="main">
    <h2 style="text-align: center;">Get in Touch</h2>
        <p style="text-align: center;">
            We'd love to hear from you! Send us a message using the form below
        </p>

        
</div>  

<div class="container bg-dark rounded pt-3 p-3">
        <div class="form-group">
            <label for="form-name" class="form-label text-white">Name:</label> 
            <input type="text" name="username" id="form-name" class="textinput form-control text-muted" placeholder="First Name...">
            <br>
            <input type="text" name="username" id="form-name" class="textinput form-control text-muted" placeholder="Last Name...">
        </div><br>
        <div class="form-group">
            <label for="form-name" class="form-label text-white">Email:</label>
            <input type="text" name="username" id="form-name" class="textinput form-control text-muted" placeholder="Email Address...">
        </div><br>
        <label for="form-select" class="text-white">Topics or Subjects:</label>
        <select name="size" id="sizes" class="form-select">
            <option>Academic</option>
            <option>Personal</option>
            <option>Suggestions</option>
            <option>Reservations</option>
            <option>Requests</option>
        </select><br>
        <textarea name="story" maxlength="600" id="form-story" placeholder="Your message here..." class="form-control"></textarea><br>
        <button class="btn btn-primary container-fluid" type="button">Send Message</button>
</div>
<br>
<div class="container bg-dark text-white rounded pt-3 p-3 m-4 text-center">
    <div class="container fluid bg-primary">
        <h2>
            Contact Info
        </h2>
    </div><br>
    <b>Office Address:</b>
    <p>3 Eisenhower St., Bgy. Greenhills, San Juan City, Metro Manila, Philippines</p>
    <b>Phone:</b>
    <p>+63 2 8722 9720 to 26</p>
    <b>Email:</b>
    <p>info@obmontessori.edu.ph</p>
    <b>Working Hours:</b>
    <p>Mon - Fri: 8:00 AM - 4:00 PM</p>
</div>


<img src="Image bg.webp" width="container-fluid">
<br>
<div class="footer bg-dark text-white">
    <footer>
        <p>&copy 2026 OB Montessori Center. All rights reserved.</p>
    </footer>
</div> 
</div>
</body>
</html>
