<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EduPulse - E-Learning Platform</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" integrity="sha512-9usAa10IRO0HhonpyAIVpjrylPvoDwiPUiKdWk5t3PyolY1cOd4DSE0Ga+ri4AuTroPR5aQvXU9xC6qOPnzFeg==" crossorigin="anonymous" referrerpolicy="no-referrer" />
    <style>
        /* Global Styles */
        :root {
            --primary-color: #29ABE2; /* Light Blue */
            --secondary-color: #4A148C; /* Deep Purple */
            --accent-color: #F9A825; /* Gold */
            --text-color: #333;
            --background-color: #121212; /* Dark Background */
            --card-background: #1E1E1E; /* Dark Card */
            --shadow-color: rgba(0, 0, 0, 0.3);
            --gradient: linear-gradient(to right, var(--primary-color), var(--secondary-color));
            --glow-color: rgba(41, 171, 226, 0.5);
        }

        body {
            font-family: 'Montserrat', sans-serif; /* Modern Font */
            margin: 0;
            padding: 0;
            background-color: var(--background-color);
            color: white;
            line-height: 1.8;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        /* Loading Animation */
        #loading {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: var(--background-color);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .loader {
            border: 8px solid #f3f3f3;
            border-top: 8px solid var(--accent-color);
            border-radius: 50%;
            width: 60px;
            height: 60px;
            animation: spin 2s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Header Styles */
        header {
            background: var(--gradient);
            color: white;
            padding: 80px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
            box-shadow: 0 10px 20px var(--shadow-color);
            animation: fadeIn 1s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        header h1 {
            margin: 0;
            font-size: 4em;
            font-weight: 700;
            letter-spacing: 2px;
            text-shadow: 3px 3px 6px var(--shadow-color);
        }

        header p {
            font-size: 1.6em;
            margin-top: 30px;
            font-weight: 500;
        }

        .cta-button {
            display: inline-block;
            padding: 20px 50px;
            background-color: var(--accent-color);
            color: var(--secondary-color);
            text-decoration: none;
            border-radius: 40px;
            font-weight: 700;
            font-size: 1.2em;
            transition: transform 0.3s, box-shadow 0.3s, color 0.3s;
            box-shadow: 0 6px 12px var(--shadow-color);
            margin-top: 40px;
        }

        .cta-button:hover {
            transform: translateY(-8px);
            box-shadow: 0 10px 20px var(--shadow-color);
            color: white;
        }

        /* Parallax Background */
        #parallax-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            pointer-events: none; /* Allow click-through */
        }

        .parallax-layer {
            position: absolute;
            width: 150%;
            height: 150%;
            background-image: url('data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"%3E%3Cdefs%3E%3ClinearGradient id="gradient" x1="0%25" y1="0%25" x2="100%25" y2="100%25"%3E%3Cstop offset="0%25" stop-color="%2329ABE2"/%3E%3Cstop offset="100%25" stop-color="%234A148C"/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width="100" height="100" fill="url(%23gradient)"/%3E%3C/svg%3E');
            background-size: cover;
            opacity: 0.3;
            animation: moveGradient 10s linear infinite;
            transform-origin: center;
        }

        @keyframes moveGradient {
            0% { transform: rotate(0deg) scale(1.1); }
            100% { transform: rotate(360deg) scale(1.1); }
        }

        /* Navigation Styles */
        nav {
            background-color: var(--card-background);
            padding: 25px 20px;
            text-align: center;
            box-shadow: 0 6px 12px var(--shadow-color);
            position: sticky;
            top: 0;
            z-index: 100;
            transition: background-color 0.3s;
        }

        nav:hover {
            background-color: #252525;
        }

        nav a {
            display: inline-block;
            padding: 15px 35px;
            text-decoration: none;
            color: white;
            font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s, color 0.3s;
            border-radius: 40px;
            margin: 0 15px;
            box-shadow: 0 3px 6px var(--shadow-color);
        }

        nav a:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 12px var(--shadow-color);
            color: var(--accent-color);
        }

        /* Main Content Styles */
        main {
            padding: 60px 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        /* Courses Section */
        .courses {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 50px;
            margin-bottom: 80px;
        }

        .course-card {
            position: relative;
            background-color: var(--card-background);
            border-radius: 20px;
            box-shadow: 0 8px 16px var(--shadow-color);
            overflow: hidden;
            transition: transform 0.4s, box-shadow 0.4s;
            perspective: 1000px; /* For 3D flip */
        }

        .course-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 12px 24px var(--shadow-color);
        }

        .course-card .front, .course-card .back {
            position: relative;
            padding: 40px;
            backface-visibility: hidden;
            transition: transform 0.6s;
            text-align: center;
        }

        .course-card .front {
            transform: rotateY(0deg);
        }

        .course-card:hover .front {
            transform: rotateY(180deg);
        }

        .course-card .back {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            transform: rotateY(-180deg);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .course-card:hover .back {
            transform: rotateY(0deg);
        }

        .course-card img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            border-radius: 15px;
            margin-bottom: 30px;
            transition: transform 0.5s ease;
        }

        .course-card:hover img {
            transform: scale(1.1);
        }

        .course-card h3 {
            font-size: 2em;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .course-card p {
            color: #bbb;
            font-size: 1.1em;
            margin-bottom: 30px;
        }

        .learn-more-button {
            padding: 15px 30px;
            background-color: var(--accent-color);
            color: var(--secondary-color);
            text-decoration: none;
            border-radius: 30px;
            font-weight: 600;
            transition: background-color 0.3s, color 0.3s;
        }

        .learn-more-button:hover {
            background-color: white;
            color: var(--secondary-color);
        }

        /* Progress Bar */
        .progress-section {
            text-align: center;
            margin-bottom: 80px;
            animation: slideInUp 1s ease-out;
        }

        @keyframes slideInUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .progress-bar-container {
            width: 80%;
            max-width: 600px;
            margin: 0 auto;
            background-color: #252525;
            border-radius: 50px;
            box-shadow: inset 0 4px 8px var(--shadow-color);
            overflow: hidden;
        }

        .progress-bar {
            background: var(--gradient);
            height: 30px;
            border-radius: 50px;
            width: 0%;
            transition: width 1s ease-out;
            position: relative;
            overflow: hidden;
        }

        .progress-bar::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to right, rgba(255, 255, 255, 0.3), rgba(255, 255, 255, 0));
            animation: shimmer 3s linear infinite;
        }

        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        .progress-text {
            font-size: 1.4em;
            font-weight: 600;
            margin-top: 20px;
        }

        /* Testimonials Section */
        .testimonials {
            padding: 80px 20px;
            text-align: center;
            background-color: #181818;
        }

        .testimonial-container {
            display: flex;
            overflow-x: auto;
            scroll-snap-type: x mandatory;
            padding-bottom: 30px;
        }

        .testimonial-card {
            flex: 0 0 80%;
            padding: 50px;
            margin: 0 30px;
            background-color: var(--card-background);
            border-radius: 20px;
            box-shadow: 0 8px 16px var(--shadow-color);
            scroll-snap-align: start;
            transition: transform 0.4s;
        }

        .testimonial-card:hover {
            transform: translateY(-5px);
        }

        .testimonial-card p {
            font-style: italic;
            margin-bottom: 30px;
            font-size: 1.2em;
            color: #ddd;
        }

        .testimonial-author {
            font-weight: bold;
            color: var(--primary-color);
            font-size: 1.1em;
        }

          /* Contact Section */
          #contact {
            text-align: center;
        }

        #contact h2 {
            font-size: 2.5em;
            margin-bottom: 20px;
        }

        #contact p {
            font-size: 1.2em;
            margin-bottom: 15px;
        }

        /* Footer Styles */
        footer {
            background-color: var(--text-color);
            color: white;
            text-align: center;
            padding: 40px 20px;
            font-size: 1.2em;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            header h1 {
                font-size: 3em;
            }

            header p {
                font-size: 1.4em;
            }

            nav a {
                padding: 12px 25px;
                margin: 0 10px;
            }

            .courses {
                grid-template-columns: 1fr;
            }

            .course-card img {
                height: 200px;
            }

            .testimonial-card {
                padding: 30px;
            }

            .newsletter h2 {
                font-size: 2.5em;
            }

            .newsletter p {
                font-size: 1.2em;
            }
        }
    </style>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;700&display=swap" rel="stylesheet">
</head>
<body>

    <!-- Loading Animation -->
    <div id="loading">
        <div class="loader"></div>
    </div>

    <!-- Header Section -->
    <header>
        <div id="parallax-container">
            <div class="parallax-layer"></div>
        </div>
        <h1>EduVSDom</h1>
        <p>Ignite Your Learning Journey</p>
        <a href="#courses" class="cta-button">Explore Courses</a>
    </header>

    <!-- Navigation Section -->
    <nav>
        <a href="index.html">Home</a>
        <a href="Courses.html">Courses</a>
        <a href="#testimonials">Testimonials</a>
        <a href="Blog.html">Blogs</a>
        <a href="#contact">Contact</a>
    </nav>

    <!-- Main Content Section -->
    <main>

        <!-- Courses Section -->
        <section id="courses" class="courses">
            <div class="course-card">
                <div class="front">
                    <img src="/My Images/Web-Dev.jpg" alt="Web Development Course">
                    <h3>Web Development Bootcamp</h3>
                </div>
                <div class="back">
                    <p>Master the fundamentals of HTML,<br>CSS, and JavaScript.</p>
                    <a href="/daya41251/LearnoHub/web-development-bootcamp.html" class="learn-more-button">Learn More</a>
                </div>
            </div>

            <div class="course-card">
                <div class="front">
                    <img src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" alt="Data Science Course">
                    <h3>Data Science Fundamentals</h3>
                </div>
                <div class="back">
                    <p>Learn data analysis, machine <br>learning, and data visualization.</p>
                    <a href="data-science-fundamentals.html" class="learn-more-button">Learn More</a>
                </div>
            </div>

            <div class="course-card">
                <div class="front">
                    <img src="My Images/Mobile_App-Dev.jpg" alt="Mobile App Development">
                    <h3>Mobile App Development</h3>
                </div>
                <div class="back">
                    <p>Build cross-platform mobile apps<br> using React Native.</p>
                    <a href="mobile-app-development.html" class="learn-more-button">Learn More</a>
                </div>
            </div>
        </section>

        <!-- Testimonials Section -->
        <section id="testimonials" class="testimonials">
            <h2>What Our Students Are Saying</h2>
            <div class="testimonial-container">
                <div class="testimonial-card">
                    <p>"EduPulse is amazing! The courses are top-notch, and the instructors are so helpful."</p>
                    <p class="testimonial-author">- Sarah J.</p>
                </div>
                <div class="testimonial-card">
                    <p>"I've learned so much with EduPulse. It's the best e-learning platform I've ever used."</p>
                    <p class="testimonial-author">- Michael K.</p>
                </div>
                <div class="testimonial-card">
                    <p>"EduPulse has helped me advance my career and achieve my goals. I highly recommend it!"</p>
                    <p class="testimonial-author">- Emily L.</p>
                </div>
            </div>
        </section>


    </main>
    
       <!-- Contact Section -->
       <section id="contact">
        <h2> Contact Us</h2>
        <p>If you have any questions or inquiries, please don't hesitate to reach out to us.</p>
        <p>Email: support@learnsphere.com</p>
        <p>Phone: (555) 123-4567</p>
    </section>

    <!-- Footer Section -->
    <footer>
        © 2024 EduPulse. All rights reserved.
    </footer>

    <!-- JavaScript -->
    <script>
        // Loading Animation
        window.addEventListener('load', function() {
            document.getElementById('loading').style.display = 'none';
        });

    </script>
</body>
</html>







