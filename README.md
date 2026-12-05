<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>MobileMart</title>
  <style>
    :root {
      --primary: #2563eb;
      --dark: #111827;
      --light: #f3f4f6;
      --white: #ffffff;
      --danger: #dc2626;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      color: var(--dark);
      background: var(--light);
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 15px;
      padding: 16px 5%;
      color: var(--white);
      background: var(--dark);
    }

    header h1 {
      margin: 0;
      font-size: 24px;
    }

    #search {
      width: min(420px, 45%);
      padding: 10px 12px;
      border: 0;
      border-radius: 6px;
    }

    .cart-button {
      border: 0;
      border-radius: 6px;
      padding: 10px 14px;
      cursor: pointer;
      color: var(--white);
      background: var(--primary);
    }

    main {
      max-width: 1200px;
      margin: auto;
      padding: 25px 20px 50px;
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }

    .filter {
      border: 1px solid #d1d5db;
      border-radius: 20px;
      padding: 8px 14px;
      cursor: pointer;
      background: var(--white);
    }

    .filter.active {
      color: var(--white);
      border-color: var(--primary);
      background: var(--primary);
    }

    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .product {
      border-radius: 10px;
      padding: 15px;
      background: var(--white);
      box-shadow: 0 3px 12px rgba(0, 0, 0, 0.08);
    }

    .product img {
      width: 100%;
      height: 210px;
      object-fit: contain;
    }

    .product h3 {
      margin: 12px 0 6px;
      font-size: 18px;
    }

    .price {
      color: var(--primary);
      font-weight: bold;
      font-size: 20px;
    }

    .add-button {
      width: 100%;
      margin-top: 12px;
      border: 0;
      border-radius: 6px;
      padding: 10px;
      cursor: pointer;
      color: var(--white);
      background: var(--primary);
    }

    .cart {
      position: fixed;
      top: 0;
      right: -380px;
      z-index: 20;
      width: min(380px, 100%);
      height: 100%;
      padding: 20px;
      background: var(--white);
      box-shadow: -5px 0 20px rgba(0, 0, 0, 0.2);
      transition: right 0.25s;
      overflow-y: auto;
    }

    .cart.open { right: 0; }

    .cart-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .close-cart {
      border: 0;
      font-size: 24px;
      cursor: pointer;
      background: none;
    }

    .cart-item {
      display: grid;
      grid-template-columns: 55px 1fr auto;
      align-items: center;
      gap: 10px;
      border-bottom: 1px solid #e5e7eb;
      padding: 12px 0;
    }

    .cart-item img {
      width: 55px;
      height: 55px;
      object-fit: contain;
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .qty-controls button {
      width: 28px;
      height: 28px;
      border: 1px solid #d1d5db;
      cursor: pointer;
      background: var(--white);
    }

    .remove {
      border: 0;
      cursor: pointer;
      color: var(--danger);
      background: none;
    }

    .checkout {
      display: none;
      margin-top: 18px;
    }

    .checkout input,
    .checkout textarea {
      width: 100%;
      margin: 6px 0;
      border: 1px solid #d1d5db;
      border-radius: 5px;
      padding: 10px;
    }

    .checkout-button {
      width: 100%;
      border: 0;
      border-radius: 6px;
      margin-top: 12px;
      padding: 12px;
      cursor: pointer;
      color: var(--white);
      background: #16a34a;
    }

    .overlay {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 15;
      background: rgba(0, 0, 0, 0.45);
    }

    .overlay.show { display: block; }

    @media (max-width: 600px) {
      header { flex-wrap: wrap; }
      #search { order: 3; width: 100%; }
    }
  </style>
</head>
<body>
  <header>
    <h1>📱 MobileMart</h1>
    <input id="search" type="search" placeholder="Search phones...">
    <button class="cart-button" onclick="toggleCart()">
      Cart (<span id="cart-count">0</span>)
    </button>
  </header>

  <main>
    <div class="filters" id="filters"></div>
    <div class="products" id="products"></div>
  </main>

  <div class="overlay" id="overlay" onclick="toggleCart()"></div>

  <aside class="cart" id="cart">
    <div class="cart-header">
      <h2>Your Cart</h2>
      <button class="close-cart" onclick="toggleCart()">×</button>
    </div>

    <div id="cart-items"></div>
    <h3 id="cart-total">Total: $0.00</h3>

    <form id="checkout-form" class="checkout" onsubmit="placeOrder(event)">
      <h3>Checkout</h3>
      <input name="name" placeholder="Full name" required>
      <input name="email" type="email" placeholder="Email" required>
      <input name="phone" type="tel" placeholder="Phone number" required>
      <textarea name="address" placeholder="Delivery address" required></textarea>
      <button class="checkout-button" type="submit">Place Order</button>
    </form>
  </aside>

  <script>
    const products = [
      {
        id: 1,
        name: "iPhone 15 Pro",
        brand: "Apple",
        price: 999,
        image: "https://images.unsplash.com/photo-1697552170434-ea8a3be0e6d9?auto=format&fit=crop&w=500&q=80"
      },
      {
        id: 2,
        name: "Samsung Galaxy S24",
        brand: "Samsung",
        price: 849,
        image: "https://images.unsplash.com/photo-1610945265064-0e34e5519bbf?auto=format&fit=crop&w=500&q=80"
      },
      {
        id: 3,
        name: "Google Pixel 8",
        brand: "Google",
        price: 699,
        image: "https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=500&q=80"
      },
      {
        id: 4,
        name: "OnePlus 12",
        brand: "OnePlus",
        price: 799,
        image: "https://images.unsplash.com/photo-1567581935884-3349723552ca?auto=format&fit=crop&w=500&q=80"
      },
      {
        id: 5,
        name: "Samsung Galaxy A54",
        brand: "Samsung",
        price: 449,
        image: "https://images.unsplash.com/photo-1592899677977-9c10ca588bbd?auto=format&fit=crop&w=500&q=80"
      },
      {
        id: 6,
        name: "Nothing Phone 2",
        brand: "Nothing",
        price: 599,
        image: "https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=500&q=80"
      }
    ];

    let cart = JSON.parse(localStorage.getItem("phone-cart")) || [];
    let activeBrand = "All";

    const productContainer = document.getElementById("products");
    const searchInput = document.getElementById("search");
    const filterContainer = document.getElementById("filters");

    function setupFilters() {
      const brands = ["All", ...new Set(products.map(product => product.brand))];

      filterContainer.innerHTML = brands.map(brand =>
        `<button class="filter ${brand === "All" ? "active" : ""}"
          onclick="filterProducts('${brand}', this)">${brand}</button>`
      ).join("");
    }

    function filterProducts(brand, button) {
      activeBrand = brand;
      document.querySelectorAll(".filter").forEach(item => item.classList.remove("active"));
      button.classList.add("active");
      renderProducts();
    }

    function renderProducts() {
      const query = searchInput.value.trim().toLowerBy();
      const filtered = products.filter(product => {
        const matchesBrand = activeBrand === "All" || product.brand === activeBrand;
        const matchesSearch = product.name.toLowerCase().includes(query);
        return matchesBrand && matchesSearch;
      });

      productContainer.innerHTML = filtered.length
        ? filtered.map(product => `
          <article class="product">
            <img src="${product.image}" alt="${product.name}">
            <h3>${product.name}</h3>
            <div class="price">$${product.price.toFixed(2)}</div>
            <button class="add-button" onclick="addToCart(${product.id})">
              Add to Cart
            </button>
          </article>
        `).join("")
        : "<p>No phones found.</p>";
    }

    function addToCart(id) {
      const existing = cart.find(item => item.id === id);

      if (existing) {
        existing.quantity++;
      } else {
        cart.push({ id, quantity: 1 });
      }

      saveCart();
    }

    function changeQuantity(id, amount) {
      const item = cart.find(product => product.id === id);
      if (!item) return;

      item.quantity += amount;
      if (item.quantity <= 0) {
        cart = cart.filter(product => product.id !== id);
      }

      saveCart();
    }

    function removeFromCart(id) {
      cart = cart.filter(item => item.id !== id);
      saveCart();
    }

    function saveCart() {
      localStorage.setItem("phone-cart", JSON.stringify(cart));
      renderCart();
    }

    function renderCart() {
      const items = cart.map(cartItem => {
        const product = products.find(item => item.id === cartItem.id);
        return { ...product, quantity: cartItem.quantity };
      });

      document.getElementById("cart-items").innerHTML = items.length
        ? items.map(item => `
          <div class="cart-item">
            <img src="${item.image}" alt="${item.name}">
            <div>
              <strong>${item.name}</strong>
              <div>$${item.price.toFixed(2)}</div>
              <div class="qty-controls">
                <button onclick="changeQuantity(${item.id}, -1)">−</button>
                <span>${item.quantity}</span>
                <button onclick="changeQuantity(${item.id}, 1)">+</button>
              </div>
            </div>
            <button class="remove" onclick="removeFromCart(${item.id})">Remove</button>
          </div>
        `).join("")
        : "<p>Your cart is empty.</p>";

      const count = cart.reduce((sum, item) => sum + item.quantity, 0);
      const total = items.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0
      );

      document.getElementById("cart-count").textContent = count;
      document.getElementById("cart-total").textContent =
        `Total: $${total.toFixed(2)}`;

      document.getElementById("checkout-form").style.display =
        cart.length ? "block" : "none";
    }

    function toggleCart() {
      document.getElementById("cart").classList.toggle("open");
      document.getElementById("overlay").classList.toggle("show");
    }

    function placeOrder(event) {
      event.preventEvent();
      alert("Thank you! Your order has been placed.");
      cart = [];
      saveCart();
      event.target.reset();
      toggleCart();
    }

    searchInput.addEventListener("input", renderProducts);

    setupFilters();
    renderProducts();
    renderCart();
  </script>
</body>
</html>
