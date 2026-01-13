<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Choudhary Business</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            background-color: #f4f7f8;
            color: #333;
        }
        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }

        /* --- Header & Hero --- */
        header {
            position: relative;
            text-align: center;
            color: white;
        }

        .hero {
            background: url('https://via.placeholder.com/1500x500') no-repeat center center/cover;
            height: 500px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        .hero-overlay {
            position: absolute;
            top:0; left:0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
        }

        .hero-content {
            position: relative;
            z-index: 1;
            text-align: center;
        }

        .hero-content h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        .hero-content p {
            font-size: 1.2rem;
        }

        /* --- Logo --- */
        .logo {
            position: absolute;
            top: 20px;
            left: 20px;
            width: 120px;
            height: auto;
        }

        /* --- Navigation --- */
        nav {
            background-color: #34495e;
            display: flex;
            justify-content: center;
            padding: 10px 0;
        }
        nav a {
            color: white;
            padding: 12px 25px;
            font-weight: bold;
            transition: 0.3s;
        }
        nav a:hover {
            background-color: #1abc9c;
            border-radius: 5px;
        }

        /* --- Container --- */
        .container {
            max-width: 1000px;
            margin: 30px auto;
            background-color: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        .container:hover { transform: translateY(-5px); }
        h2 { color: #1abc9c; margin-bottom: 20px; font-size: 2rem; }
        p { margin-bottom: 15px; font-size: 1.1rem; }
        ul li { padding: 8px 0; }

        /* --- Contact Form --- */
        form { display: flex; flex-direction: column; }
        input, textarea {
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            border: 1px solid #ccc;
            font-size: 1rem;
            transition: border 0.3s;
        }
        input:focus, textarea:focus { border: 1px solid #1abc9c; outline: none; }
        button {
            padding: 15px;
            margin-top: 10px;
            border: none;
            background-color: #1abc9c;
            color: white;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.2s;
        }
        button:hover { background-color: #16a085; transform: scale(1.05); }

        /* --- Footer --- */
        footer {
            text-align: center;
            padding: 20px 0;
            background-color: #2c3e50;
            color: white;
            margin-top: 30px;
            font-size: 0.9rem;
        }

        /* --- Responsive --- */
        @media (max-width: 768px) {
            .hero-content h1 { font-size: 2rem; }
            .hero-content p { font-size: 1rem; }
            .container { padding: 30px 20px; }
            nav { flex-direction: column; }
            nav a { margin: 5px 0; }
            .logo { width: 80px; }
        }
    </style>
</head>
<body>

    <!-- Header & Hero -->
    <header>
        <img src="https://via.placeholder.com/150x50?text=Logo" alt="Choudhary Logo" class="logo">
        <div class="hero">
            <div class="hero-overlay"></div>
            <div class="hero-content">
                <h1>Choudhary Business</h1>
                <p>Your Trusted Partner in Business Growth</p>
            </div>
        </div>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <!-- Services Section -->
    <div class="container" id="services">
        <h2>Our Services</h2>
        <p>We offer high-quality business solutions designed to help your company succeed. Our team focuses on delivering tailored strategies that drive results.</p>
        <ul>
            <li>Business Consulting</li>
            <li>Strategy Planning</li>
            <li>Market Analysis</li>
            <li>Project Management</li>
        </ul>
    </div>

    <!-- Contact Section -->
    <div class="container" id="contact">
        <h2>Contact Us</h2>
        <p>Fill out the form below and we will get back to you as soon as possible.</p>
        <form>
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea placeholder="Your Message" rows="5" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </div>

    <!-- Footer -->
    <footer>
        &copy; 2026 Choudhary Business. All rights reserved.
    </footer>

</body>
</html>
