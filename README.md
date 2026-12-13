
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KORVA | Discover More</title>

<style>
:root {
  --navy: #101e2d;
  --ivory: #f7f5ed;
  --teal: #739c96;
  --white: #ffffff;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: var(--ivory);
  color: var(--navy);
}

header {
  background: var(--navy);
  color: white;
  padding: 22px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 27px;
  font-weight: bold;
  letter-spacing: 4px;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 22px;
  font-size: 14px;
}

.hero {
  padding: 85px 8%;
  background: var(--navy);
  color: white;
  text-align: center;
}

.hero h1 {
  font-size: clamp(35px, 6vw, 60px);
  margin-bottom: 18px;
}

.hero p {
  color: #d1d8d8;
  font-size: 17px;
  margin-bottom: 30px;
}

.search {
  display: flex;
  max-width: 600px;
  margin: auto;
  background: white;
  border-radius: 8px;
  overflow: hidden;
}

.search input {
  flex: 1;
  padding: 17px;
  border: none;
  outline: none;
  min-width: 0;
}

.search button {
  background: var(--teal);
  color: white;
  border: none;
  padding: 15px 25px;
  cursor: pointer;
}

section {
  padding: 55px 8%;
}

h2 {
  margin-bottom: 25px;
  font-size: 28px;
}

.categories {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
  gap: 15px;
}

.category {
  background: white;
  padding: 25px 12px;
  text-align: center;
  border-radius: 10px;
  cursor: pointer;
  border: 1px solid #e8e7df;
  transition: 0.2s;
}

.category:hover {
  background: var(--teal);
  color: white;
}

.businesses {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.business-card {
  background: white;
  padding: 25px;
  border-radius: 12px;
  border: 1px solid #e8e7df;
}

.business-card h3 {
  margin-bottom: 12px;
}

.business-card p {
  color: #647078;
  margin-bottom: 15px;
  font-size: 14px;
}

.business-card button {
  padding: 10px 18px;
  background: var(--navy);
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.map-section {
  background: #e8eeeb;
  text-align: center;
}

.map-placeholder {
  background: var(--navy);
  color: white;
  padding: 65px 20px;
  border-radius: 12px;
}

.map-placeholder p {
  margin-top: 12px;
  color: #d1d8d8;
}

footer {
  background: var(--navy);
  color: white;
  text-align: center;
  padding: 35px 15px;
}

footer p {
  color: #c4cecc;
  margin-top: 10px;
}

@media(max-width: 600px) {
  header {
    flex-direction: column;
    gap: 18px;
  }

  nav a {
    margin: 0 7px;
    font-size: 12px;
  }

  .hero {
    padding: 65px 6%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">KORVA.</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#categories">Explore</a>
    <a href="#businesses">Businesses</a>
    <a href="#delivery">Delivery</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>Discover More. Connect Better.</h1>

  <p>
    Discover businesses, explore products and connect
    with opportunities across Nigeria.
  </p>

  <div class="search">
    <input
      type="text"
      id="searchInput"
      placeholder="Search businesses or services..."
    >

    <button onclick="searchBusinesses()">Search</button>
  </div>
</div>

<section id="categories">
  <h2>Explore Categories</h2>

  <div class="categories">
    <div class="category" onclick="filterCategory('Fashion')">👗<br><br>Fashion</div>
    <div class="category" onclick="filterCategory('Food')">🍔<br><br>Food</div>
    <div class="category" onclick="filterCategory('Beauty')">💄<br><br>Beauty</div>
    <div class="category" onclick="filterCategory('Electronics')">📱<br><br>Electronics</div>
    <div class="category" onclick="filterCategory('Services')">💼<br><br>Services</div>
    <div class="category" onclick="filterCategory('All')">🌍<br><br>All</div>
  </div>
</section>

<section id="businesses">
  <h2>Discover Businesses</h2>

  <div class="businesses" id="businessList">

    <div class="business-card" data-category="Fashion">
      <h3>Fashion Store</h3>
      <p>Discover clothing, shoes and accessories.</p>
      <button onclick="viewBusiness('Fashion Store')">Explore</button>
    </div>

    <div class="business-card" data-category="Food">
      <h3>Food Vendors</h3>
      <p>Find restaurants and food vendors near you.</p>
      <button onclick="viewBusiness('Food Vendors')">Explore</button>
    </div>

    <div class="business-card" data-category="Beauty">
      <h3>Beauty Hub</h3>
      <p>Discover beauty products and services.</p>
      <button onclick="viewBusiness('Beauty Hub')">Explore</button>
    </div>

    <div class="business-card" data-category="Electronics">
      <h3>Tech Market</h3>
      <p>Explore gadgets and electronic products.</p>
      <button onclick="viewBusiness('Tech Market')">Explore</button>
    </div>

    <div class="business-card" data-category="Services">
      <h3>Professional Services</h3>
      <p>Find people offering useful services.</p>
      <button onclick="viewBusiness('Professional Services')">Explore</button>
    </div>

  </div>
</section>

<section class="map-section" id="delivery">
  <h2>Delivery & Location</h2>

  <div class="map-placeholder">
    <h3>YOUR DELIVERY MAP</h3>
    <p>
      Find business locations and track deliveries
      through an integrated map.
    </p>
    <p>Map integration coming in the next development stage.</p>
  </div>
</section>

<footer>
  <h2>KORVA.</h2>
  <p>Knowledge. Discovery. Connection.</p>
  <p>© 2026 KORVA. All rights reserved.</p>
</footer>

<script>
function searchBusinesses() {
  const query = document
    .getElementById("searchInput")
    .value.toLowerCase();

  const cards = document.querySelectorAll(".business-card");

  cards.forEach(card => {
    card.style.display =
      card.innerText.toLowerCase().includes(query)
      ? "block"
      : "none";
  });
}

function filterCategory(category) {
  const cards = document.querySelectorAll(".business-card");

  cards.forEach(card => {
    card.style.display =
      category === "All" ||
      card.dataset.category === category
      ? "block"
      : "none";
  });
}

function viewBusiness(name) {
  alert("You selected " + name +
    ". Business profiles will be added in the next stage!");
}
</script>

</body>
</html>

