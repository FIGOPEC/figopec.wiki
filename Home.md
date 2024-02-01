<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FIGOPEC OFFICIAL WEBSITE</title>
    <link rel="stylesheet" href="styles.css"> <!-- Link to an external CSS file -->
    <style>
        /* Additional styles specific to this page can be added here */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f4f4;
            color: #333;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #333;
            color: #fff;
            text-align: center;
            padding: 20px;
        }

        header img {
            max-width: 100px; /* Adjust the size as needed */
            margin-bottom: 10px;
        }

        nav {
            background-color: #555;
            padding: 10px;
            text-align: center;
        }

        nav ul {
            list-style: none;
            padding: 0;
        }

        nav li {
            display: inline;
            margin-right: 20px;
        }

        section {
            margin: 20px;
            padding: 20px;
            background-color: #fff;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }

        form {
            max-width: 400px;
            margin: 0 auto;
        }

        label {
            display: block;
            margin-bottom: 5px;
            color: #333;
        }

        input,
        textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            box-sizing: border-box;
        }

        input[type="submit"] {
            background-color: #333;
            color: #fff;
            cursor: pointer;
        }

        input[type="submit"]:hover {
            background-color: #555;
        }

        footer {
            background-color: #333;
            color: #fff;
            padding: 10px;
            text-align: center;
            position: fixed;
            bottom: 0;
            width: 100%;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <!-- Header Section with Logo -->
    <header>
        <img src= "images/InShot_20220826_103550749.png" style="width: 100px; text-align: center;">
        <h1>Figopec International Official Website</h1>
    </header>

    <!-- Navigation Bar -->
    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About Us</a></li>
            <li><a href="#services">Our Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
    <section id="home">
      <h2 style="text-align: center;">HOME</h2>
      <h4 style="text-align: center;">Figopec of God Prevarsity Citadel International offers online teaching services for International Learners</h4>
      <h4 style="text-align: center;">TIME DIFFERENCE IS NEVER A BARRIER</h4>
  </section>


    <section id="about">
      <h2 style="text-align: center;">About Us</h2>
      <h3 style="text-align: center;line-height: 30px;">Welcome to Figopec Int'l website</h3>
      <p style="text-align: center;line-height: 20px; font-size: larger;">Finger of God revarsity Citadel International (FIGOPEC INT'L) Nigeria <br>is an extra-mural citadel of learning which is online based for international students <br>in of any Year or Grade</p>
      <p style="text-align: center; font-size: large;">WE TEACH THE FOLLOWING SUBJECT <BR>Mathematics <br>English Language <br>Sciences <br>Physics <br>Chemistry <br>Biology </p>
      <h2 style="font-size: x-large; text-align: center;">Our Language department teaches international students these languages</h2>
      <p style="text-align: center; font-size: xx-large;">Yoruba <br> French</p>
      <p style="text-align: center; font-size: xx-large;">Our Services is 24-hour and we teach learners from all countries. Our learners are from<br>USA<br>Wales <br>Scotland<br>England<br>Northern Ireland <br>Canada <br>Australia </p>
  
      <h3 style="text-align: center;">WE ARE COMMITED TO HELPING INTERNATIONAL LEARNERS TO HAVING EXCELLENT LEARNING CLASSES</h3> 
</section>

<section id="services">
    <h2 style="text-align: center;">OUR SERVICES</h2>

    <p style="size: 60px; text-align: center; font-size: large;" >After school classes for international pupils and students </p>
    <p style="text-align: center; font-size: large; ">We prepare international students for any international examinations such as <br>GSCE <br> International Baccalaureate &#40;IB EXAMS &#41; <BR>Year 11+ examination for Grammer School Entry into UK and other equivalents in other countries </p>
        <h4 style="text-align: center; font-size: larger; font-size:bold;">OUR SERVICES ARE TO ALL COUNTRIES OF WORLD <br> UK <BR> USA <BR>AUSTRALIA <BR> WALES <BR> ETC</h4>
</section>
    <!-- Contact Form Section -->
    <section id="contact">
        <h2 style="text-align: center;">Contact Us</h2>
        <form action="https://formspree.io/f/mrgnpzdp" method="post">
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>

            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
            <label for="phone number">Phone Number:</label>
            <input type="phone number" id="phone number" name="phone number" >
            <label for="message">Message:</label>
            <textarea id="message" name="message" rows="4" required></textarea>

            <input type="submit" value="Submit">
        </form>
    </section>

    <!-- Footer Section -->
    <footer>
        <p>&copy; 2024 Figopec International Website. All rights reserved.</p>
    </footer>

</body>
</html>
