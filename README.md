# Ex09 Event Registration Web Application
## Date:13/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
page one html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EventHub - Event Registration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <h2>▣ Event<span>Hub</span></h2>
        <div class="menu">☰</div>
    </header>

    <!-- Hero Section -->
    <section class="hero">

        <h1>Event<br><span>Registration</span></h1>

        <p class="description">
            Be a part of an amazing event<br>
            filled with knowledge,<br>
            innovation and inspiration!
        </p>

        <a href="register.html" class="button">
            Register Now →
        </a>

        <!-- Event Information -->
        <div class="event-info">

            <div>
                <h2>▦</h2>
                <p>Event Date</p>
                <strong>Dec 20, 2026</strong>
            </div>

            <div>
                <h2>📍</h2>
                <p>Venue</p>
                <strong>Tech Conference Hall</strong>
            </div>

            <div>
                <h2>♟</h2>
                <p>Expected Attendees</p>
                <strong>1,000+</strong>
            </div>

        </div>
    </section>

    <!-- About Event -->
    <section class="about">

        <div class="about-content">

            <div class="about-text">
                <h2>About the <span>Event</span></h2>

                <p>
                    An exciting event bringing together
                    industry experts, creative minds and
                    passionate learners. Join us for inspiring
                    speakers, hands-on sessions and
                    networking opportunities.
                </p>
            </div>

            <img
                src="https://images.unsplash.com/photo-1497366754035-f200968a6e72"
                alt="Conference Building">
        </div>

        <!-- Features -->
        <div class="features">

            <div>
                <h1>🛡</h1>
                <h3>Secure<br>Registration</h3>
            </div>

            <div>
                <h1>👥</h1>
                <h3>Expert<br>Speakers</h3>
            </div>

            <div>
                <h1>🏆</h1>
                <h3>Exciting<br>Prizes</h3>
            </div>

        </div>

    </section>

    <!-- Footer -->
    <footer>
        <h1>Let's Learn & Grow Together!</h1>
        <p>✦ ✦ ✦ ✦ ✦ ✦ ✦ ✦ ✦</p>
    </footer>

</body>
</html>

css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f7f5ff;
    color: #080d50;
    max-width: 450px;
    margin: auto;
}

/* Header */

header {
    height: 75px;
    background: #050b49;
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 22px;
}

header h2 {
    font-size: 27px;
}

header span {
    color: #d52be9;
}

.menu {
    font-size: 32px;
}

/* Hero Section */

.hero {
    padding: 65px 22px 30px;
    color: white;

    background:
    linear-gradient(90deg, #050b49 5%, transparent),
    url("https://images.unsplash.com/photo-1501386761578-eac5c94b800a")
    center/cover;
}

.hero h1 {
    font-size: 48px;
    line-height: 1.05;
    margin-bottom: 25px;
}

.hero h1 span {
    color: #df2bea;
}

.description {
    border-left: 5px solid #df2bea;
    padding-left: 15px;
    font-size: 17px;
    font-style: italic;
    line-height: 1.6;
    margin-bottom: 35px;
}

.button {
    display: inline-block;
    padding: 17px 32px;
    border-radius: 40px;
    background: linear-gradient(90deg, #e52be9, #5010ed);
    color: white;
    text-decoration: none;
    font-size: 18px;
    font-weight: bold;
}

/* Event Information */

.event-info {
    display: flex;
    justify-content: space-between;
    background: #29257dbd;
    border: 1px solid #6254bc;
    border-radius: 18px;
    padding: 18px 8px;
    margin-top: 55px;
    text-align: center;
    gap: 5px;
}

.event-info div {
    flex: 1;
    border-right: 1px solid white;
    padding: 5px;
}

.event-info div:last-child {
    border: none;
}

.event-info h2 {
    color: #df20ed;
    font-size: 27px;
}

.event-info p {
    font-size: 12px;
    margin: 8px 0;
}

.event-info strong {
    font-size: 12px;
}

/* About Section */

.about {
    background: #f7f5ff;
    padding: 35px 22px;
}

.about-content {
    display: flex;
    align-items: center;
    gap: 15px;
}

.about-text {
    flex: 1;
}

.about-text h2 {
    font-size: 25px;
    margin-bottom: 22px;
}

.about-text h2 span {
    color: #b51be6;
}

.about-text p {
    font-size: 14px;
    line-height: 1.6;
}

.about-content img {
    width: 48%;
    height: 165px;
    object-fit: cover;
    border: 2px solid #c52be9;
    border-radius: 15px;
}

/* Features */

.features {
    display: flex;
    justify-content: space-around;
    text-align: center;
    margin-top: 45px;
}

.features div {
    flex: 1;
    border-right: 2px solid #c02be8;
}

.features div:last-child {
    border: none;
}

.features h1 {
    font-size: 37px;
    margin-bottom: 12px;
}

.features h3 {
    font-size: 15px;
    line-height: 1.5;
}

/* Footer */

footer {
    background:
    linear-gradient(180deg, #4a00c8aa, #05004a),
    url("https://images.unsplash.com/photo-1501386761578-eac5c94b800a")
    center/cover;

    color: white;
    text-align: center;
    padding: 65px 15px;
    border-radius: 40% 40% 0 0;
}

footer h1 {
    font-family: cursive;
    font-size: 27px;
    font-weight: normal;
    font-style: italic;
}

footer p {
    margin-top: 45px;
    letter-spacing: 8px;
}

/* Responsive Design */

@media (max-width: 380px) {

    .hero h1 {
        font-size: 40px;
    }

    .about-text h2 {
        font-size: 21px;
    }

    .about-content img {
        height: 140px;
    }

    .event-info p,
    .event-info strong {
        font-size: 10px;
    }
}

page 2 html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EventHub - Registration</title>
    <link rel="stylesheet" href="register.css">
</head>
<body>

    <!-- Header -->
    <header>
        <a href="index.html" class="back">←</a>
        <h2>▣ Event<span>Hub</span></h2>
        <div class="menu">☰</div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Register for<br><span>Event</span></h1>

        <p>Be a part of something amazing!</p>
    </section>

    <!-- Registration Form -->
    <section class="form-section">

        <div class="user-icon">●<span>+</span></div>

        <h2>Registration Form</h2>
        <div class="underline"></div>

        <form action="success.html">

            <div class="input-box">
                <span>👤</span>
                <input type="text" placeholder="Full Name" required>
            </div>

            <div class="input-box">
                <span>✉</span>
                <input type="email" placeholder="Email Address" required>
            </div>

            <div class="input-box">
                <span>☎</span>
                <input type="tel" placeholder="Phone Number" required>
            </div>

            <div class="input-box">
                <span>▦</span>
                <select required>
                    <option value="">Select Event</option>
                    <option>Technology Conference</option>
                    <option>Web Development Workshop</option>
                    <option>AI and Machine Learning</option>
                </select>
            </div>

            <div class="input-box">
                <span>▦</span>
                <input type="date" aria-label="Date of Participation" required>
            </div>

            <div class="input-box">
                <span>👥</span>
                <select required>
                    <option value="">Number of Attendees</option>
                    <option>1 Person</option>
                    <option>2 Persons</option>
                    <option>3 Persons</option>
                    <option>4 Persons</option>
                    <option>5 Persons</option>
                </select>
            </div>

            <div class="input-box notes">
                <span>▤</span>
                <textarea placeholder="Additional Notes (Optional)"></textarea>
            </div>

            <button type="submit">
                ➤ &nbsp; Register Now →
            </button>

        </form>
    </section>

    <!-- Footer -->
    <footer>
        <h2>Together We Grow!</h2>
        <p>✦ ✦ ✦ ✦ ✦ ✦ ✦ ✦</p>
    </footer>

</body>
</html>
css


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f7f5ff;
    max-width: 450px;
    margin: auto;
    color: #080b55;
}

/* Header */

header {
    height: 75px;
    background: #050b49;
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 10px 15px;
}

header h2 {
    font-size: 27px;
}

header h2 span {
    color: #d82bea;
}

.back {
    color: white;
    text-decoration: none;
    font-size: 38px;
}

.menu {
    font-size: 30px;
}

/* Hero Section */

.hero {
    height: 195px;
    padding: 48px 32px;
    color: white;

    background:
    linear-gradient(90deg, #050b49 5%, #050b4970),
    url("https://images.unsplash.com/photo-1501386761578-eac5c94b800a")
    center/cover;
    position: relative;
    border-bottom: 8px solid #8d19e9;
    clip-path: polygon(0 0, 100% 0, 100% 90%, 70% 96%, 40% 100%, 0 91%);
}

.hero h1 {
    font-size: 43px;
    line-height: 1.05;
}

.hero h1 span {
    color: #e12be9;
    font-size: 52px;
}

.hero p {
    margin-top: 18px;
    padding-left: 15px;
    border-left: 5px solid #d82bea;
    font-size: 17px;
    font-style: italic;
}

/* Form Section */

.form-section {
    background: #faf9ff;
    margin: 18px 12px 25px;
    padding: 35px 22px 28px;
    border-radius: 25px;
    box-shadow: 0 5px 20px #aaa5d855;
    position: relative;
    text-align: center;
}

/* User Icon */

.user-icon {
    width: 85px;
    height: 85px;
    margin: -65px auto 15px;
    border-radius: 50%;
    background: #d9cafa;
    color: #160b9a;
    font-size: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    box-shadow: 0 4px 12px #aaa5d855;
}

.user-icon span {
    position: absolute;
    right: 8px;
    bottom: 8px;
    background: #160b9a;
    color: white;
    border: 3px solid #d9cafa;
    border-radius: 50%;
    font-size: 22px;
    width: 32px;
    height: 32px;
}

/* Form Heading */

.form-section h2 {
    font-size: 27px;
    margin-bottom: 10px;
}

.underline {
    width: 100px;
    height: 3px;
    background: #cf24e9;
    margin: 0 auto 22px;
}

/* Input Fields */

.input-box {
    height: 53px;
    border: 1.5px solid #c8c0e8;
    border-radius: 12px;
    display: flex;
    align-items: center;
    padding: 0 13px;
    margin-bottom: 12px;
    background: #faf9ff;
    gap: 15px;
}

.input-box span {
    font-size: 23px;
    color: #100c91;
    width: 27px;
}

.input-box input,
.input-box select,
.input-box textarea {
    width: 100%;
    border: none;
    outline: none;
    background: transparent;
    color: #555477;
    font-size: 16px;
    font-family: Arial, sans-serif;
}

.input-box input::placeholder,
.input-box textarea::placeholder {
    color: #686582;
}

/* Notes */

.notes {
    height: 90px;
    align-items: flex-start;
    padding-top: 15px;
}

.notes textarea {
    height: 65px;
    resize: vertical;
}

/* Register Button */

form button {
    width: 85%;
    height: 57px;
    margin-top: 12px;
    border: none;
    border-radius: 40px;
    background: linear-gradient(90deg, #e52bea, #4310e9);
    color: white;
    font-size: 19px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 5px 12px #a48ae8;
}

/* Footer */

footer {
    min-height: 175px;
    background:
    linear-gradient(180deg, #5300c9aa, #05004b),
    url("https://images.unsplash.com/photo-1501386761578-eac5c94b800a")
    center/cover;

    color: white;
    text-align: center;
    padding: 55px 10px 30px;
    border-radius: 45% 45% 0 0;
}

footer h2 {
    font-family: cursive;
    font-size: 32px;
    font-weight: normal;
    font-style: italic;
}

footer p {
    margin-top: 35px;
    letter-spacing: 7px;
}

/* Responsive Design */

@media (max-width: 380px) {

    .hero h1 {
        font-size: 37px;
    }

    .hero h1 span {
        font-size: 45px;
    }

    .form-section h2 {
        font-size: 23px;
    }

    .input-box input,
    .input-box select,
    .input-box textarea {
        font-size: 14px;
    }

}

page 3 html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EventHub - Registration Successful</title>
    <link rel="stylesheet" href="style3.css">
</head>
<body>

    <!-- Header -->
    <header>
        <div class="logo">▣ <span>Event</span><b>Hub</b></div>
        <div class="menu">☰</div>
    </header>

    <!-- Success Section -->
    <section class="success">
        <div class="check">✓</div>

        <h1>Registration</h1>
        <h2>Successful!</h2>

        <p>Thank you for registering for the event!<br>
        We look forward to seeing you!</p>
    </section>

    <!-- Booking Details -->
    <main class="details">

        <div class="booking">
            <h3>🎟 Booking ID</h3>
            <div class="booking-id">
                EH20260057 <span>▢</span>
            </div>
        </div>

        <h3 class="event-heading">📅 Event Details</h3>

        <div class="event-info">

            <div class="info-row">
                <span>📅</span>
                <p>Event Date</p>
                <strong>Dec 20, 2026</strong>
            </div>

            <div class="info-row">
                <span>📍</span>
                <p>Venue</p>
                <strong>Tech Conference Hall</strong>
            </div>

            <div class="info-row">
                <span>👥</span>
                <p>Registered For</p>
                <strong>1 Person(s)</strong>
            </div>

        </div>

        <button class="home-btn">⌂ Go to Home →</button>

    </main>

    <!-- Footer -->
    <footer>
        <h2>See You at the Event!</h2>
        <div class="crowd">🙌 🕺 🙌 🎉 🙌 🕺 🙌</div>
    </footer>

</body>
</html>


css


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f7f4ff;
    color: #090d64;
}

/* Header */
header {
    height: 120px;
    background: #030b48;
    color: white;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 45px;
}

.logo {
    font-size: 35px;
    font-weight: bold;
}

.logo b {
    color: #d51bff;
}

.menu {
    font-size: 40px;
}

/* Success Section */
.success {
    text-align: center;
    color: white;
    padding: 80px 15px 100px;
    background:
        radial-gradient(circle at top right, #1838ba, transparent 45%),
        linear-gradient(135deg, #030b48, #111080, #08053c);
}

.check {
    width: 230px;
    height: 230px;
    border-radius: 50%;
    background: #00c878;
    border: 10px solid #aaffdc;
    color: white;
    font-size: 160px;
    line-height: 205px;
    margin: 0 auto 30px;
    box-shadow: 0 0 35px #00ffbb;
}

.success h1 {
    font-size: 65px;
}

.success h2 {
    font-size: 70px;
    color: #e020ed;
}

.success p {
    font-size: 28px;
    font-style: italic;
    line-height: 1.7;
    margin-top: 25px;
}

/* Details Section */
.details {
    background: white;
    border-radius: 60px 60px 0 0;
    margin-top: -35px;
    padding: 50px 45px 70px;
    position: relative;
}

.booking {
    background: #faf8ff;
    border-radius: 30px;
    padding: 30px;
    text-align: center;
    box-shadow: 0 5px 20px #dcd5ff;
}

.booking h3 {
    font-size: 35px;
    margin-bottom: 20px;
}

.booking-id {
    background: #e9ddff;
    border-radius: 50px;
    padding: 20px;
    font-size: 48px;
    font-weight: bold;
}

.booking-id span {
    margin-left: 30px;
}

/* Event Information */
.event-heading {
    font-size: 35px;
    margin: 45px 20px 20px;
}

.event-info {
    border: 2px solid #ded5fa;
    border-radius: 25px;
    padding: 30px;
    background: #f7f3ff;
}

.info-row {
    display: flex;
    align-items: center;
    gap: 25px;
    margin: 20px 0;
    font-size: 25px;
}

.info-row span {
    font-size: 35px;
}

.info-row p {
    flex: 1;
}

.info-row strong {
    flex: 1.5;
    font-weight: normal;
}

/* Home Button */
.home-btn {
    display: block;
    width: 75%;
    margin: 45px auto 0;
    padding: 25px;
    border: none;
    border-radius: 50px;
    background: linear-gradient(90deg, #e000ee, #3200e9);
    color: white;
    font-size: 35px;
    font-weight: bold;
    cursor: pointer;
}

/* Footer */
footer {
    text-align: center;
    padding: 90px 15px;
    color: white;
    background: linear-gradient(135deg, #b000ff, #08006a, #13004d);
    border-radius: 50% 50% 0 0 / 10% 10% 0 0;
}

footer h2 {
    font-size: 45px;
    font-style: italic;
    font-weight: normal;
}

.crowd {
    font-size: 35px;
    margin-top: 50px;
}




```



## OUTPUT:

<img width="1912" height="1078" alt="Screenshot 2026-12-13 091622" src="https://github.com/user-attachments/assets/d7c09f2c-fbd5-41bc-a318-61917bf0c21c" />

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
