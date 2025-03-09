<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive E-Learning Platform Footer</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" integrity="sha512-9usAa10IRO0HhonpyAIVpjrylPvoDwiPUiKdWk5t3PyolY1cOd4DSE0Ga+ri4AuTroPR5aQvXU9xC6qOPnzFeg==" crossorigin="anonymous" referrerpolicy="no-referrer" />
  <style>
    /* General Styles */
    body {
      margin: 0;
      font-family: sans-serif;
      min-height: 100vh; /* Ensure body is at least full height */
      display: flex;
      flex-direction: column; /* Stack content and footer */
    }

    main { /* Content section */
      flex: 1; /* Allow content to take up remaining space */
      padding: 20px;
    }

    /* Footer Styles */
    footer {
      background-color: #333;
      color: white;
      padding: 20px;
      text-align: center;
      font-size: 0.9em;
    }

    .footer-container {
      display: flex;
      flex-wrap: wrap; /* Allow sections to wrap on smaller screens */
      justify-content: space-around;
      max-width: 1200px; /* Limit width for larger screens */
      margin: 0 auto; /* Center the container */
    }

    .footer-section {
      margin-bottom: 20px;
      width: calc(30% - 20px); /* Three columns with spacing */
      text-align: left;
    }

    .footer-section h3 {
      margin-top: 0;
      margin-bottom: 10px;
      font-size: 1.1em;
    }

    .footer-section ul {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .footer-section li {
      margin-bottom: 5px;
    }

    .footer-section a {
      color: white;
      text-decoration: none;
      transition: color 0.3s ease;
    }

    .footer-section a:hover {
      color: #ddd;
    }

    .social-links a {
      display: inline-block;
      margin-right: 10px;
      font-size: 1.5em;
      transition: color 0.3s ease;
    }

    .social-links a:hover {
      color: #007bff; /* Example hover color */
    }

    .copyright {
      margin-top: 20px;
      text-align: center;
      width: 100%; /* Full width for copyright */
      font-size: 0.8em;
    }

    /* Responsive Design */
    @media (max-width: 768px) {
      .footer-section {
        width: calc(50% - 20px); /* Two columns on smaller screens */
      }
    }

    @media (max-width: 576px) {
      .footer-section {
        width: 100%; /* Single column on even smaller screens */
        text-align: center; /* Center text on smallest screens */
      }
    }
  </style>
</head>
<body>

  <main>
    <h1>Welcome to our E-Learning Platform</h1>
    <p>This is where the main content of your e-learning platform would go.</p>
  </main>

  <footer>
    <div class="footer-container">
      <div class="footer-section">
        <h3>About Us</h3>
        <p>Learn anything from your desktop. Access courses and lessons on demand from thousands of instructors with just a click of a button. </p>
      </div>

      <div class="footer-section">
        <h3>Quick Links</h3>
        <ul>
          <li><a href="#">Courses</a></li>
          <li><a href="#">Instructors</a></li>
          <li><a href="#">Pricing</a></li>
          <li><a href="#">Contact Us</a></li>
        </ul>
      </div>

      <div class="footer-section">
        <h3>Connect With Us</h3>
        <div class="social-links">
          <a href="#"><i class="fab fa-facebook"></i></a>
          <a href="#"><i class="fab fa-twitter"></i></a>
          <a href="#"><i class="fab fa-linkedin"></i></a>
          <a href="#"><i class="fab fa-instagram"></i></a>
        </div>
      </div>
    </div>
    <div class="copyright">
      © 2023 E-Learning Platform. All rights reserved.
    </div>
  </footer>

</body>
</html>