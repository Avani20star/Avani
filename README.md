<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="About the Indian Armed Forces, their history, mission, and achievements.">
    <title>About Us | Indian Armed Forces</title>
    <!-- External Google Font for better typography -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --navy-blue: #0a1f44;
            --gold: #f1c40f;
            --text-light: #ffffff;
            --text-dark: #1a1a1a;
            --accent-red: #e74c3c;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #1b1b1b 0%, #2c2c2c 100%);
            color: var(--text-light);
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
        }

        /* Enhanced Header */
        header {
            background: linear-gradient(to right, rgba(10, 31, 68, 0.95), rgba(10, 31, 68, 0.8)),
                url('/api/placeholder/1200/300');
            padding: 40px 0;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        header h1 {
            margin: 0;
            font-size: 3em;
            font-weight: 700;
            color: var(--gold);
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            animation: titleFade 1s ease-in;
        }

        /* Enhanced Navigation */
        nav {
            background-color: rgba(10, 31, 68, 0.9);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            justify-content: center;
            gap: 2rem;
        }

        nav a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: bold;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: all 0.3s ease;
            position: relative;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--gold);
            transition: width 0.3s ease;
        }

        nav a:hover::after {
            width: 100%;
        }

        /* Enhanced About Section */
        .about-section {
            padding: 80px 20px;
            text-align: center;
            background: linear-gradient(rgba(27, 27, 27, 0.9), rgba(27, 27, 27, 0.9)),
                url('/api/placeholder/1200/800');
            background-attachment: fixed;
            background-size: cover;
        }

        .about-section h2 {
            font-size: 2.5em;
            margin-bottom: 30px;
            color: var(--gold);
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }

        .about-section p {
            font-size: 1.1em;
            color: #ddd;
            max-width: 800px;
            margin: 0 auto 30px;
            line-height: 1.8;
            padding: 0 20px;
        }

        /* Enhanced Highlights */
        .highlights {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin: 60px auto;
            padding: 0 40px;
            max-width: 1400px;
        }

        .highlight-box {
            background: linear-gradient(145deg, #2c2c2c, #232323);
            padding: 30px;
            border-radius: 15px;
            transition: all 0.4s ease;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
            position: relative;
            overflow: hidden;
        }

        .highlight-box::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--gold);
            transform: scaleX(0);
            transition: transform 0.4s ease;
        }

        .highlight-box:hover {
            transform: translateY(-15px);
        }

        .highlight-box:hover::before {
            transform: scaleX(1);
        }

        .highlight-box h3 {
            color: var(--accent-red);
            margin-bottom: 20px;
            font-size: 1.8em;
            position: relative;
        }

        .highlight-box p {
            color: #e0e0e0;
            font-size: 1.1em;
            line-height: 1.8;
        }

        /* Enhanced Footer */
        footer {
            background-color: var(--navy-blue);
            padding: 30px 0;
            text-align: center;
            color: #bbb;
            position: relative;
        }

        footer p {
            margin: 0;
            font-size: 1.1em;
        }

        /* Animations */
        @keyframes titleFade {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            header h1 {
                font-size: 2em;
            }

            nav ul {
                flex-direction: column;
                align-items: center;
                gap: 1rem;
            }

            .about-section {
                padding: 40px 10px;
            }

            .highlights {
                padding: 0 20px;
            }
        }
    </style>

</head>

<body>

    <!-- Header with title -->
    <header>
        <h1>Indian Armed Forces</h1>
    </header>
    <nav>
        <ul>
            <li><a href="http://127.0.0.1:5500/Home.html/home.html">Home</a></li>
            <li><a href="http://127.0.0.1:5500/Home.html/about%20us.html">About</a></li>
            <li><a href="http://127.0.0.1:5500/Home.html/donation.html">Donate</a></li>
            <li><a href="http://127.0.0.1:5500/Home.html/contact%20us.html">Contact</a></li>
            <li><a href="http://127.0.0.1:5500/Home.html/story.html"> Stories </a></li>
            <li><a href="http://127.0.0.1:5500/Home.html/new_updates.html#">New Updates</a></li>
        </ul>
    </nav>

    <!-- About section -->
    <section class="about-section">
        <h2>About Us</h2>
        <p>Our Mission
            At FRONTLINE FAMILIES FUND , our mission is to empower families and communities by providing financial
            support and resources to those in need. We believe that every family deserves the opportunity to thrive, and
            we are committed to making a meaningful impact through our initiatives.

            Our Vision
            We envision a world where families are not only supported in times of need but also inspired to build
            brighter futures. Through collaboration and compassion, we aim to create lasting change in our communities.

            Our Values

            Family First: We prioritize the well-being of families and strive to understand their unique challenges.
            Empowerment: We believe in empowering families to take control of their financial futures through education
            and resources.
            Community Impact: We are dedicated to making a positive impact within our communities, fostering a spirit of
            generosity and support.
            Transparency: We maintain an open and honest approach in our operations and communications, ensuring that
            our stakeholders are informed and engaged.
            Our Story
            Founded in 2024 by SEVASHAKTI, was born out of a desire to give back and support those facing financial
            hardships. After witnessing firsthand the challenges many families encounter, we established this fund to
            provide resources, guidance, and assistance where it is needed most.

            What We Do
            We offer a range of programs and services, including:

            Financial Assistance: Direct support for families facing financial crises.

            Get Involved
            Join us in our mission! Whether you’re a family in need, a donor, or a volunteer, there are many ways to get
            involved. Together, we can make a difference and help families achieve their dreams.</p>
        <p>From the Himalayas to the Indian Ocean, the Indian Army, Navy, and Air Force operate under a unified command
            to ensure that the citizens of India live in peace and security.</p>
    </section>

    <!-- Highlights of the Indian Armed Forces -->
    <section class="highlights">
        <div class="highlight-box">
            <h3>Mission</h3>
            <p>To safeguard India's sovereignty, territorial integrity, and national interests from external aggression
                and internal threats, while upholding the values of democracy and freedom.</p>
        </div>
        <div class="highlight-box">
            <h3>History</h3>
            <p>With a legacy that spans centuries, the Indian Armed Forces have evolved into one of the most formidable
                defense forces in the world, rich in tradition and valor.</p>
        </div>
        <div class="highlight-box">
            <h3>Achievements</h3>
            <p>From peacekeeping missions to humanitarian efforts, the Indian Armed Forces have earned accolades
                globally, contributing to both national and international security.</p>
        </div>
    </section>

    <!-- Footer with minimal details -->
    <footer>
        <p>&copy; 2024 Indian Armed Forces. All Rights Reserved.</p>
    </footer>

</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description"
    content="Contact the Indian Armed Forces. Reach out for inquiries, assistance, or further information.">
  <title>Contact Us | Indian Armed Forces</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary-color: #f1c40f;
      --secondary-color: #e67e22;
      --dark-bg: #1b1b1b;
      --darker-bg: #141414;
      --card-bg: #2c2c2c;
    }

    * {
      box-sizing: border-box;
      transition: all 0.3s ease;
    }

    body {
      margin: 0;
      padding: 0;
      background-color: var(--dark-bg);
      color: #f1f1f1;
      font-family: 'Roboto', sans-serif;
      line-height: 1.6;
    }

    /* Enhanced Header Styles */
    header {
      background: linear-gradient(135deg, var(--darker-bg), #1a237e);
      padding: 20px 0;
      text-align: center;
      border-bottom: 2px solid var(--primary-color);
      position: relative;
      overflow: hidden;
    }

    header::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: linear-gradient(45deg, transparent, rgba(241, 196, 15, 0.1));
      animation: shimmer 2s infinite;
    }

    @keyframes shimmer {
      0% {
        transform: translateX(-100%);
      }

      100% {
        transform: translateX(100%);
      }
    }

    header h1 {
      margin: 0;
      font-size: 2.5em;
      font-weight: 700;
      color: var(--primary-color);
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
    }

    /* Enhanced Navigation */
    nav {
      background-color: rgba(10, 31, 68, 0.9);
      padding: 1rem 0;
      backdrop-filter: blur(10px);
    }

    nav ul {
      list-style: none;
      padding: 0;
      margin: 0;
      display: flex;
      justify-content: center;
      gap: 2rem;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: bold;
      padding: 0.5rem 1rem;
      border-radius: 4px;
      position: relative;
    }

    nav a::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 0;
      height: 2px;
      background-color: var(--primary-color);
      transition: width 0.3s ease;
    }

    nav a:hover::after {
      width: 100%;
    }

    /* Enhanced Contact Section */
    .contact-section {
      padding: 60px 20px;
      text-align: center;
      position: relative;
    }

    .contact-section::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle at center, rgba(241, 196, 15, 0.05) 0%, transparent 70%);
      pointer-events: none;
    }

    .contact-details {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      max-width: 1000px;
      margin: 40px auto;
    }

    .contact-details div {
      background: linear-gradient(145deg, #2c2c2c, #252525);
      padding: 25px;
      border-radius: 15px;
      box-shadow: 5px 5px 15px rgba(0, 0, 0, 0.3);
      transform: translateY(0);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .contact-details div:hover {
      transform: translateY(-5px);
      box-shadow: 8px 8px 20px rgba(0, 0, 0, 0.4);
    }

    /* Enhanced Form Styles */
    .contact-form {
      max-width: 600px;
      margin: 40px auto;
      background: linear-gradient(145deg, #2c2c2c, #252525);
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    }

    .contact-form input,
    .contact-form textarea {
      width: 100%;
      padding: 12px;
      margin-bottom: 20px;
      border-radius: 8px;
      border: 2px solid transparent;
      background-color: #333;
      color: #f1f1f1;
      transition: all 0.3s ease;
    }

    .contact-form input:focus,
    .contact-form textarea:focus {
      border-color: var(--primary-color);
      outline: none;
      box-shadow: 0 0 10px rgba(241, 196, 15, 0.2);
    }

    .contact-form button {
      background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
      color: #1b1b1b;
      font-weight: bold;
      padding: 12px 30px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transform: scale(1);
      transition: transform 0.2s ease;
    }

    .contact-form button:hover {
      transform: scale(1.05);
    }

    /* Enhanced Footer */
    footer {
      background: linear-gradient(to top, var(--darker-bg), #1a237e);
      padding: 20px 0;
      text-align: center;
      color: #bbb;
      border-top: 2px solid var(--primary-color);
    }

    /* Loading Animation for Form Submission */
    @keyframes submitPulse {
      0% {
        transform: scale(1);
      }

      50% {
        transform: scale(0.95);
      }

      100% {
        transform: scale(1);
      }
    }

    .submitting {
      animation: submitPulse 1s infinite;
    }

    /* Responsive Improvements */
    @media (max-width: 768px) {
      nav ul {
        flex-direction: column;
        align-items: center;
        gap: 1rem;
      }

      .contact-details {
        grid-template-columns: 1fr;
      }

      header h1 {
        font-size: 2em;
      }
    }
  </style>
</head>

<body>
  <header>
    <h1>Contact the Indian Armed Forces</h1>
    <nav>
      <ul>
        <li><a href="http://127.0.0.1:5500/Home.html/home.html">Home</a></li>
        <li><a href="http://127.0.0.1:5500/Home.html/about%20us.html">About</a></li>
        <li><a href="http://127.0.0.1:5500/Home.html/donation.html">Donate</a></li>
        <li><a href="http://127.0.0.1:5500/Home.html/contact%20us.html">Contact</a></li>
        <li><a href="http://127.0.0.1:5500/Home.html/story.html">Stories</a></li>
        <li><a href="http://127.0.0.1:5500/Home.html/new_updates.html#">New Updates</a></li>
      </ul>
    </nav>
  </header>

  <section class="contact-section">
    <h2>Get in Touch</h2>
    <p>If you have any questions, inquiries, or need further information, feel free to contact us through the following
      channels. We are here to assist you.</p>

    <div class="contact-details">
      <div>
        <h3>Phone Number</h3>
        <p>+91 7014088492</p>
      </div>
      <div>
        <h3>Email Address</h3>
        <p>2024bcakushika18088@poornima.edu.in</p>
      </div>
      <div>
        <h3>Office Address</h3>
        <p>POORNIMA UNIVERSITY, <br> Jaipur, India</p>
      </div>
      <div>
        <h3>Support Hours</h3>
        <p>Monday to Friday: 9 AM - 5 PM <br> Saturday: 10 AM - 2 PM</p>
      </div>
    </div>

    <form class="contact-form" id="contactForm">
      <label for="name">Your Name</label>
      <input type="text" id="name" name="name" placeholder="Enter your full name" required>

      <label for="email">Your Email</label>
      <input type="email" id="email" name="email" placeholder="Enter your email" required>

      <label for="message">Your Message</label>
      <textarea id="message" name="message" rows="5" placeholder="Write your message here..." required></textarea>

      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2024 Indian Armed Forces. All Rights Reserved.</p>
  </footer>

  <script>
    document.getElementById('contactForm').addEventListener('submit', function (event) {
      event.preventDefault();
      const button = this.querySelector('button');
      button.classList.add('submitting');
      button.disabled = true;

      setTimeout(() => {
        alert('Thank you for contacting us. We will get back to you shortly.');
        button.classList.remove('submitting');
        button.disabled = false;
        this.reset();
      }, 1000);
    });

    // Add smooth scroll for navigation links
    document.querySelectorAll('nav a').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        const href = this.getAttribute('href');
        if (href.startsWith('#')) {
          e.preventDefault();
          document.querySelector(href).scrollIntoView({
            behavior: 'smooth'
          });
        }
      });
    });
  </script>
</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description"
        content="Donate to the Indian Armed Forces. Your contribution strengthens the defense and well-being of the nation.">
    <title>Donate | Indian Armed Forces</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --navy-blue: #0a1f44;
            --gold: #f1c40f;
            --text-light: #ffffff;
            --accent-orange: #e67e22;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #1b1b1b 0%, #2c2c2c 100%);
            color: var(--text-light);
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(to right, rgba(10, 31, 68, 0.95), rgba(10, 31, 68, 0.8)),
                url('/api/placeholder/1200/300');
            padding: 40px 0;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        header h1 {
            margin: 0;
            font-size: 2.5em;
            font-weight: 700;
            color: var(--gold);
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            animation: titleFade 1s ease-in;
        }

        nav {
            background-color: rgba(10, 31, 68, 0.9);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            justify-content: center;
            gap: 2rem;
        }

        nav a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: bold;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            background-color: var(--gold);
            color: var(--navy-blue);
            transform: translateY(-2px);
        }

        .donation-section {
            padding: 60px 20px;
            text-align: center;
            animation: fadeIn 1s ease-out;
        }

        .donation-section h2 {
            font-size: 2.2em;
            margin-bottom: 20px;
            color: var(--gold);
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .donation-section p {
            font-size: 1.2em;
            color: #ddd;
            max-width: 800px;
            margin: 0 auto 40px;
            line-height: 1.8;
        }

        .donation-form {
            max-width: 800px;
            margin: 40px auto;
            background: linear-gradient(145deg, #2c2c2c, #232323);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            transition: transform 0.3s ease;
        }

        .donation-form:hover {
            transform: translateY(-5px);
        }

        /* Enhanced amount selection */
        .amount-options {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .amount-option {
            position: relative;
            width: 120px;
        }

        .amount-option input[type="radio"] {
            display: none;
        }

        .amount-option label {
            display: block;
            padding: 15px 20px;
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid transparent;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
            color: var(--text-light);
        }

        .amount-option input[type="radio"]:checked+label {
            border-color: var(--gold);
            background: rgba(241, 196, 15, 0.2);
            transform: scale(1.05);
        }

        .amount-option label:hover {
            background: rgba(241, 196, 15, 0.1);
            transform: translateY(-2px);
        }

        #customAmount {
            display: none;
            width: 200px;
            margin: 20px auto;
            padding: 12px;
            border: none;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.1);
            color: var(--text-light);
            font-size: 1.1em;
            transition: all 0.3s ease;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            font-weight: 500;
            margin-bottom: 10px;
            color: var(--gold);
            text-align: left;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.1);
            color: var(--text-light);
            font-size: 1.1em;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus {
            outline: none;
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 0 0 2px var(--gold);
        }

        button[type="submit"] {
            background: var(--gold);
            color: var(--navy-blue);
            padding: 15px 40px;
            border: none;
            border-radius: 30px;
            font-size: 1.2em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(241, 196, 15, 0.3);
        }

        button[type="submit"]:hover {
            background: var(--accent-orange);
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(230, 126, 34, 0.4);
        }

        .thank-you-message {
            display: none;
            background: linear-gradient(145deg, #27ae60, #2ecc71);
            color: white;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            font-size: 1.4em;
            margin-top: 30px;
            animation: slideUp 0.5s ease-out;
        }

        footer {
            background: var(--navy-blue);
            padding: 20px 0;
            text-align: center;
            color: #bbb;
            margin-top: 60px;
        }

        /* Animations */
        @keyframes titleFade {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }

            to {
                opacity: 1;
            }
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @media (max-width: 768px) {
            .amount-options {
                flex-direction: column;
                align-items: center;
            }

            .amount-option {
                width: 80%;
            }

            .donation-form {
                padding: 20px;
            }
        }
    </style>
</head>

<body>
    <header>
        <h1>Donate to the Indian Armed Forces</h1>
        <nav>
            <ul>
                <li><a href="http://127.0.0.1:5500/Home.html/home.html">Home</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/about%20us.html">About</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/donation.html">Donate</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/contact%20us.html">Contact</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/story.html">Stories</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/new_updates.html#">New Updates</a></li>
            </ul>
        </nav>
    </header>

    <section class="donation-section">
        <h2>Your Contribution Makes a Difference</h2>
        <p>Support the Indian Armed Forces by donating to strengthen our defense and contribute to the well-being of our
            soldiers. Every contribution matters, no matter the size.</p>

        <form class="donation-form" id="donationForm">
            <div class="amount-options">
                <div class="amount-option">
                    <input type="radio" name="amount" value="500" id="amount500">
                    <label for="amount500">₹500</label>
                </div>
                <div class="amount-option">
                    <input type="radio" name="amount" value="1000" id="amount1000">
                    <label for="amount1000">₹1,000</label>
                </div>
                <div class="amount-option">
                    <input type="radio" name="amount" value="5000" id="amount5000">
                    <label for="amount5000">₹5,000</label>
                </div>
                <div class="amount-option">
                    <input type="radio" name="amount" value="other" id="amountOther">
                    <label for="amountOther">MORE</label>
                </div>
            </div>

            <input type="text" id="customAmount" placeholder="Enter custom amount">

            <div class="form-group">
                <label for="name">Full Name</label>
                <input type="text" id="name" name="name" placeholder="Enter your full name" required>
            </div>

            <div class="form-group">
                <label for="email">Email</label>
                <input type="email" id="email" name="email" placeholder="Enter your email" required>
            </div>

            <div class="form-group">
                <label for="paymentMethod">Payment Method</label>
                <select id="paymentMethod" required>
                    <option value="creditCard" style="color:black">Credit Card</option>
                    <option value="debitCard" style="color:black">Debit Card</option>
                    <option value="netBanking" style="color:black">Net Banking</option>
                    <option value="upi" style="color:black">UPI</option>
                </select>
            </div>

            <button type="submit">Donate Now</button>
        </form>

        <div class="thank-you-message" id="thankYouMessage">
            Thank you for your generous donation! Your support strengthens our nation's defense.
        </div>
    </section>

    <footer>
        <p>&copy; 2024 Indian Armed Forces. All Rights Reserved.</p>
    </footer>

    <script>
        document.getElementById('donationForm').addEventListener('submit', function (event) {
            event.preventDefault();
            document.getElementById('donationForm').style.display = 'none';
            document.getElementById('thankYouMessage').style.display = 'block';
        });

        document.getElementById('amountOther').addEventListener('change', function () {
            document.getElementById('customAmount').style.display = 'block';
        });

        const predefinedAmounts = document.querySelectorAll('input[name="amount"]:not(#amountOther)');
        predefinedAmounts.forEach(radio => {
            radio.addEventListener('change', function () {
                document.getElementById('customAmount').style.display = 'none';
            });
        });
    </script>
</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Updates | Indian Armed Forces</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #1a237e;
            --accent-color: #ffd700;
            --text-light: #ffffff;
            --text-dark: #333333;
            --bg-dark: #0a1f44;
            --card-bg: rgba(255, 255, 255, 0.05);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        nav {
            background-color: rgba(10, 31, 68, 0.9);
            padding: 1rem 0;
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            justify-content: center;
            gap: 2rem;
        }

        nav a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: bold;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            background-color: var(--gold);
            color: var(--navy-blue);
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, var(--bg-dark), #000000);
            color: var(--text-light);
            line-height: 1.6;
        }

        .header {
            background: linear-gradient(to right, #1a237e, #0a1f44);
            padding: 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            to {
                left: 100%;
            }
        }

        .header h1 {
            font-size: 2.5rem;
            color: var(--accent-color);
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .updates-container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .filter-section {
            margin-bottom: 2rem;
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            justify-content: center;
        }

        .filter-btn {
            padding: 0.5rem 1.5rem;
            background: var(--card-bg);
            border: 1px solid var(--accent-color);
            color: var(--text-light);
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .filter-btn:hover,
        .filter-btn.active {
            background: var(--accent-color);
            color: var(--bg-dark);
        }

        .updates-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            padding: 1rem;
        }

        .update-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 1.5rem;
            border: 1px solid rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .update-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        .update-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 100%;
            background: var(--accent-color);
        }

        .update-category {
            font-size: 0.8rem;
            color: var(--accent-color);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        .update-title {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 1rem;
            color: var(--text-light);
        }

        .update-date {
            font-size: 0.9rem;
            color: #888;
            margin-bottom: 1rem;
        }

        .update-content {
            color: #ccc;
            margin-bottom: 1rem;
        }

        .read-more {
            color: var(--accent-color);
            text-decoration: none;
            font-weight: 500;
            display: inline-flex;
            align-items: center;
            transition: transform 0.3s ease;
        }

        .read-more:hover {
            transform: translateX(5px);
        }

        .read-more::after {
            content: '→';
            margin-left: 5px;
        }

        .loading-spinner {
            display: none;
            justify-content: center;
            margin: 2rem 0;
        }

        .loading-spinner.active {
            display: flex;
        }

        @keyframes spin {
            to {
                transform: rotate(360deg);
            }
        }

        .spinner {
            width: 40px;
            height: 40px;
            border: 4px solid var(--accent-color);
            border-top-color: transparent;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }

            .updates-grid {
                grid-template-columns: 1fr;
            }

            .filter-section {
                flex-direction: column;
                align-items: stretch;
            }

            .filter-btn {
                text-align: center;
            }
        }
    </style>
</head>

<body>
    <header class="header">
        <h1>Latest Updates</h1>
        <p>Stay informed with the latest news and announcements from the Indian Armed Forces</p>
        <nav>
            <ul>
                <li><a href="http://127.0.0.1:5500/Home.html/home.html">Home</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/about%20us.html">About</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/donation.html">Donate</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/contact%20us.html">Contact</a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/story.html"> Stories </a></li>
                <li><a href="http://127.0.0.1:5500/Home.html/new_updates.html#">New Updates</a></li>
            </ul>
        </nav>
    </header>

    <main class="updates-container">
        <div class="filter-section">
            <button class="filter-btn active" data-category="all">All Updates</button>
            <button class="filter-btn" data-category="announcements">Announcements</button>
            <button class="filter-btn" data-category="recruitment">Recruitment</button>
            <button class="filter-btn" data-category="operations">Operations</button>
            <button class="filter-btn" data-category="events">Events</button>
        </div>

        <div class="updates-grid">
            <article class="update-card" data-category="announcements">
                <div class="update-category">Announcement</div>
                <h2 class="update-title">New Defense Acquisition Policy Announced</h2>
                <div class="update-date">October 15, 2024</div>
                <p class="update-content">The Ministry of Defence has announced a new defense acquisition policy
                    focusing on indigenous production and modernization of the armed forces...</p>
                <a href="#" class="read-more">Read More</a>
            </article>

            <article class="update-card" data-category="recruitment">
                <div class="update-category">Recruitment</div>
                <h2 class="update-title">Army Recruitment Rally 2024</h2>
                <div class="update-date">October 18, 2024</div>
                <p class="update-content">The Indian Army announces recruitment rally for various positions across
                    multiple states. Check eligibility criteria and application process...</p>
                <a href="#" class="read-more">Read More</a>
            </article>

            <article class="update-card" data-category="operations">
                <div class="update-category">Operations</div>
                <h2 class="update-title">Joint Military Exercise with France</h2>
                <div class="update-date">October 20, 2024</div>
                <p class="update-content">Indian Armed Forces successfully complete joint military exercise with French
                    Armed Forces, enhancing bilateral defense cooperation...</p>
                <a href="#" class="read-more">Read More</a>
            </article>

            <article class="update-card" data-category="events">
                <div class="update-category">Event</div>
                <h2 class="update-title">Armed Forces Veterans' Day Celebration</h2>
                <div class="update-date">October 22, 2024</div>
                <p class="update-content">Special ceremony organized to honor veterans and their contributions to the
                    nation. Various programs and events planned across the country...</p>
                <a href="#" class="read-more">Read More</a>
            </article>
        </div>

        <div class="loading-spinner">
            <div class="spinner"></div>
        </div>
    </main>

    <script>
        // Filter functionality
        const filterButtons = document.querySelectorAll('.filter-btn');
        const updateCards = document.querySelectorAll('.update-card');

        filterButtons.forEach(button => {
            button.addEventListener('click', () => {
                // Remove active class from all buttons
                filterButtons.forEach(btn => btn.classList.remove('active'));
                // Add active class to clicked button
                button.classList.add('active');

                const category = button.getAttribute('data-category');

                // Show loading spinner
                const spinner = document.querySelector('.loading-spinner');
                spinner.classList.add('active');

                // Simulate loading delay
                setTimeout(() => {
                    updateCards.forEach(card => {
                        if (category === 'all' || card.getAttribute('data-category') === category) {
                            card.style.display = 'block';
                        } else {
                            card.style.display = 'none';
                        }
                    });

                    // Hide loading spinner
                    spinner.classList.remove('active');
                }, 500);
            });
        });

        // Animate cards on scroll
        function animateOnScroll() {
            const cards = document.querySelectorAll('.update-card');
            cards.forEach(card => {
                const cardTop = card.getBoundingClientRect().top;
                const windowHeight = window.innerHeight;
                if (cardTop < windowHeight * 0.9) {
                    card.style.opacity = '1';
                    card.style.transform = 'translateY(0)';
                }
            });
        }

        // Initial animation setup
        document.querySelectorAll('.update-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(20px)';
            card.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
        });

        // Listen for scroll events
        window.addEventListener('scroll', animateOnScroll);
        // Initial check for visible cards
        animateOnScroll();
    </script>
</body>

</html>
