# Ex.06 Restuarant Website
## Date:18/03/2026

## AIM:
To develop a static Resturant website to display the menu and services provided by the resturant.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lala Kitchen</title>
  <link rel="stylesheet" href="style.css">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
</head>

<body>

<header>
  <h1>Lala Kitchen 🍴</h1>
  <p class="tagline">Fresh Taste • Happy Moments</p>
</header>

<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Our Menu</a></li>
    <li><a href="admin.html">Dashboard</a></li>
    <li><a href="contact.html">Reach Us</a></li>
  </ul>
</nav>

<section class="hero">
  <div class="hero-content">
    <h2>Weekend Special: Flat 25% Off</h2>
    <p>
      Experience a new level of taste with our chef-crafted dishes.
      From spicy delights to sweet indulgence, every bite is made with passion.
      Visit us this weekend and enjoy exclusive offers with your loved ones.
    </p>
  </div>
</section>

<main class="container">

  <div class="card">
    <h3>🍝 Signature Dishes</h3>
    <p>
      Explore our chef’s special recipes made with premium ingredients.
      Each dish is designed to give you a memorable dining experience.
    </p>
    <a href="menu.html" class="link">Explore Menu</a>
  </div>

  <div class="card">
    <h3>🎉 Reserve Your Spot</h3>
    <p>
      Avoid waiting! Book your table in advance and enjoy a smooth
      and relaxing dining experience with your family or friends.
    </p>
    <a href="#" class="link">Book Now</a>
  </div>

  <div class="card">
    <h3>⏰ Timings</h3>
    <ul class="hours">
      <li>Mon - Fri: 10 AM – 10 PM</li>
      <li>Sat - Sun: 9 AM – 11 PM</li>
    </ul>
  </div>

</main>

<footer>
  <hr>
  <p class="credits">Created by <span>ASHOK KUMAR PREETHAM KUMAR</span></p>
</footer>

</body>
</html>
```
### menu.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Menu | Lala Kitchen</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>Lala Kitchen Menu 🍽️</h1>
</header>

<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Our Menu</a></li>
    <li><a href="admin.html">Dashboard</a></li>
    <li><a href="contact.html">Reach Us</a></li>
  </ul>
</nav>

<section class="hero">
  <div class="hero-content">
    <h2>Delicious Choices Await You</h2>
    <p>Pick your favorite dishes from our wide variety of meals.</p>
  </div>
</section>

<main class="menu-container">

  <div class="menu-card">
    <h3>Cheese Pasta</h3>
    <p>Creamy pasta topped with rich cheese and herbs.</p>
  </div>

  <div class="menu-card">
    <h3>Veg Salad</h3>
    <p>Fresh vegetables with a light dressing.</p>
  </div>

  <div class="menu-card">
    <h3>Hakka Noodles</h3>
    <p>Stir-fried noodles with vegetables and sauces.</p>
  </div>

  <div class="menu-card">
    <h3>Fruit Smoothie</h3>
    <p>Healthy blend of seasonal fruits.</p>
  </div>

  <div class="menu-card">
    <h3>Chocolate Cake</h3>
    <p>Soft and rich chocolate layered cake.</p>
  </div>

  <div class="menu-card">
    <h3>Fried Rice</h3>
    <p>Classic rice tossed with spices and veggies.</p>
  </div>

</main>

<footer>
  <hr>
  <p class="credits">Created by ASHOK KUMAR PREETHAM KUMAR</p>
</footer>

</body>
</html>
```
### admin.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Dashboard | Lala Kitchen</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>Admin Dashboard ⚙️</h1>
</header>

<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Our Menu</a></li>
    <li><a href="admin.html">Dashboard</a></li>
    <li><a href="contact.html">Reach Us</a></li>
  </ul>
</nav>

<section class="hero">
  <div class="hero-content">
    <h2>Control Panel</h2>
    <p>Manage all restaurant activities from here.</p>
  </div>
</section>

<main class="container">

  <div class="card">
    <h3>👤 Customers</h3>
    <p>Manage users and customer data efficiently.</p>
  </div>

  <div class="card">
    <h3>🍴 Menu Updates</h3>
    <p>Add or update dishes in your restaurant menu.</p>
  </div>

  <div class="card">
    <h3>📊 Analytics</h3>
    <p>Track performance, sales, and customer trends.</p>
  </div>

</main>

<footer>
  <hr>
  <p class="credits">Created by ASHOK KUMAR PREETHAM KUMAR</p>
</footer>

</body>
</html>
```
### contact.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Contact | Lala Kitchen</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>Contact Us 📞</h1>
</header>

<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Our Menu</a></li>
    <li><a href="admin.html">Dashboard</a></li>
    <li><a href="contact.html">Reach Us</a></li>
  </ul>
</nav>

<section class="hero">
  <div class="hero-content">
    <h2>We’d Love to Hear From You</h2>
    <p>Reach out for bookings, feedback, or inquiries.</p>
  </div>
</section>

<main class="container">

  <div class="card">
    <h3>📞 Phone</h3>
    <p>+91 98765 43210</p>
  </div>

  <div class="card">
    <h3>📧 Email</h3>
    <p>contact@lalakitchen.com</p>
  </div>

  <div class="card">
    <h3>📍 Location</h3>
    <p>Chennai, Tamil Nadu, India</p>
  </div>

</main>

<footer>
  <hr>
  <p class="credits">Created by ASHOK KUMAR PREETHAM KUMAR</p>
</footer>

</body>
</html>
```
### style.css
```css
body {
  font-family: "Poppins", sans-serif;
  margin: 0;
  padding: 0;
  background: linear-gradient(to right, #f8f9fa, #e9ecef);
  color: #2c2c2c;
}

header {
  text-align: center;
  padding: 25px 0;
}

h1 {
  color: #1b4332;
  letter-spacing: 2px;
}

nav {
  background: linear-gradient(to right, #1b4332, #2d6a4f);
  margin: 0 30px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

nav ul {
  list-style: none;
  display: flex;
  justify-content: space-evenly;
  padding: 15px 0;
  margin: 0;
}

nav a {
  text-decoration: none;
  color: #fff;
  font-weight: 600;
  transition: 0.3s;
}

nav a:hover {
  color: #ffd166;
}

.hero {
  margin: 30px;
  height: 260px;
  background:
    linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
    url("./salad.jpg");
  background-size: cover;
  border-radius: 20px;
  display: flex;
  align-items: center;
  padding: 0 40px;
  box-shadow: 0 6px 20px rgba(0,0,0,0.2);
}

.hero-content {
  color: #fff;
  max-width: 600px;
}

.hero-content h2 {
  font-size: 2.2rem;
}

.container {
  display: flex;
  gap: 20px;
  padding: 0 30px;
}

.card {
  background: #ffffff;
  padding: 20px;
  border-radius: 20px;
  flex: 1;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-8px);
}

.card h3 {
  color: #1b4332;
}

.card p {
  font-size: 0.95rem;
  line-height: 1.6;
}

.link {
  display: inline-block;
  margin-top: 10px;
  padding: 8px 12px;
  background: #2d6a4f;
  color: white;
  border-radius: 6px;
  text-decoration: none;
  font-size: 0.85rem;
}

.link:hover {
  background: #1b4332;
}

.hours {
  list-style: none;
  padding: 0;
}

/* MENU GRID */
.menu-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  padding: 0 30px;
  gap: 20px;
}

.menu-card {
  background: #ffffff;
  padding: 15px;
  border-radius: 20px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  transition: 0.3s;
}

.menu-card:hover {
  transform: scale(1.05);
}

.menu-card h3 {
  color: #2d6a4f;
}

.menu-card img {
  width: 100%;
  border-radius: 10px;
  aspect-ratio: 4/3;
}

/* FOOTER */
footer {
  margin-top: 50px;
  padding: 20px;
}

.footer-line {
  border-top: 1px solid #999;
}

.credits {
  text-align: center;
  font-size: 0.85rem;
}

.author {
  color: #e63946;
}
```


## OUTPUT:
### index.html
![alt text](<Screenshot 2026-03-18 104328.png>)

### menu.html
![alt text](<Screenshot 2026-03-18 104359.png>)

### admin.html
![alt text](<Screenshot 2026-03-18 104412.png>)

### contact.html
![alt text](<Screenshot 2026-03-18 104421.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

### Name:Ashok Kumar Preetham Kumar
### Roll No:212224040032