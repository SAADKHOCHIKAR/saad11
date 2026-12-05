<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="NovaMobiles - premium smartphone store">
  <title>NovaMobiles — Premium Phone Store</title>
  <style>
    :root {
      --primary: #6556ff;
      --primary-dark: #4d3fe4;
      --dark: #111827;
      --muted: #687184;
      --surface: #f5f7fb;
      --white: #fff;
      --border: #edf0f5;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: var(--dark);
      background: var(--white);
    }

    button,
    select {
      font: inherit;
    }

    .header {
      height: 72px;
      max-width: 1200px;
      margin: auto;
      padding: 0 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      color: var(--dark);
      text-decoration: none;
      font-size: 22px;
      font-weight: 800;
    }

    .logo span {
      color: var(--primary);
    }

    .nav {
      display: flex;
      gap: 28px;
    }

    .nav a {
      color: var(--dark);
      text-decoration: none;
      font-weight: 600;
    }

    .cart-button {
      border: 0;
      border-radius: 999px;
      background: var(--dark);
      color: white;
      padding: 11px 16px;
      cursor: pointer;
    }

    .cart-button span {
      margin-left: 6px;
      background: var(--primary);
      border-radius: 50%;
      padding: 2px 7px;
    }

    .hero {
      max-width: 1200px;
      min-height: 520px;
      margin: 16px auto 64px;
      padding: 64px;
      border-radius: 32px;
      background: linear-gradient(135deg, #eef0ff, #f7f8ff);
      display: grid;
      grid-template-columns: 1fr 0.8fr;
      align-items: center;
      overflow: hidden;
    }

    .hero h1 {
      max-width: 620px;
      font-size: clamp(42px, 6vw, 76px);
      line-height: 0.98;
      margin: 12px 0 24px;
    }

    .hero p {
      max-width: 520px;
      color: var(--muted);
      line-height: 1.7;
    }

    .eyebrow {
      color: var(--primary);
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 2px;
      font-size: 12px;
    }

    .primary-button,
    .checkout-button {
      display: inline-block;
      border: 0;
      border-radius: 12px;
      background: var(--primary);
      color: white;
      text-decoration: none;
      font-weight: 700;
      padding: 14px 20px;
      margin-top: 28px;
      cursor: pointer;
      transition: 0.2s;
    }

    .primary-button:hover,
    .checkout-button:hover,
    .add-button:hover {
      background: var(--primary-dark);
      transform: translateY(-1px);
    }

    .hero-card {
      width: 320px;
      height: 320px;
      justify-self: center;
      border-radius: 48px;
      background: white;
      box-shadow: 0 30px 80px rgba(70, 66, 140, 0.16);
      display: grid;
      place-items: center;
      font-size: 180px;
      transform: rotate(7deg);
    }

    .section {
      max-width: 1200px;
      margin: auto;
      padding: 20px 24px 80px;
    }

    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      margin-bottom: 30px;
    }

    .section-heading h2 {
      font-size: 38px;
      margin-top: 8px;
    }

    .section-heading select {
      border: 1px solid #dde1ea;
      border-radius: 10px;
      padding: 10px 12px;
      background: white;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .product-card {
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 18px;
      transition: 0.2s;
    }

    .product-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 18px 45px rgba(17, 24, 39, 0.09);
    }

    .product-image {
      height: 230px;
      border-radius: 14px;
      background: var(--surface);
      display: grid;
      place-items: center;
      font-size: 112px;
      margin-bottom: 18px;
    }

    .product-card h3 {
      margin-bottom: 6px;
    }

    .product-card p {
      color: var(--muted);
      font-size: 14px;
      margin-bottom: 16px;
    }

    .product-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .product-price {
      font-size: 20px;
      font-weight: 800;
    }

    .add-button {
      border: 0;
      border-radius: 10px;
      background: var(--dark);
      color: white;
      padding: 10px 12px;
      cursor: pointer;
      transition: 0.2s;
    }

    .features {
      max-width: 1200px;
      margin: 0 auto 80px;
      padding: 36px 24px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      text-align: center;
    }

    .features article {
      padding: 20px;
    }

    .features span {
      font-size: 32px;
    }

    .features h3 {
      margin: 10px 0 6px;
    }

    .features p {
      color: var(--muted);
    }

    .cart {
      position: fixed;
      z-index: 20;
      right: 0;
      top: 0;
      width: min(420px, 100%);
      height: 100%;
      background: white;
      transform: translateX(100%);
      transition: 0.3s;
      padding: 24px;
      display: flex;
      flex-direction: column;
    }

    .cart.open {
      transform: translateX(0);
    }

    .overlay {
      position: fixed;
      z-index: 10;
      inset: 0;
      background: rgba(17, 24, 39, 0.35);
      opacity: 0;
      visibility: hidden;
      transition: 0.3s;
    }

    .overlay.open {
      opacity: 1;
      visibility: visible;
    }

    .cart-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }

    .close-button {
      border: 0;
      background: none;
      font-size: 28px;
      cursor: pointer;
    }

    #cartItems {
      flex: 1;
      overflow: auto;
    }

    .cart-item {
      display: grid;
      grid-template-columns: 52px 1fr auto;
      gap: 12px;
      align-items: center;
      padding: 16px 0;
      border-bottom: 1px solid var(--border);
    }

    .cart-item-emoji {
      width: 52px;
      height: 52px;
      border-radius: 10px;
      background: var(--surface);
      display: grid;
      place-items: center;
      font-size: 28px;
    }

    .remove-button {
      border: 0;
      background: none;
      font-size: 20px;
      cursor: pointer;
    }

    .cart-footer {
      border-top: 1px solid var(--border);
      padding-top: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .cart-footer .checkout-button {
      margin: 0;
    }

    .empty-cart {
      padding: 24px 0;
      color: var(--muted);
    }

    @media (max-width: 900px) {
      .hero {
        margin-inline: 16px;
        padding: 48px 32px;
        grid-template-columns: 1fr;
      }

      .hero-card {
        display: none;
      }

      .product-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 600px) {
      .nav {
        display: none;
      }

      .hero {
        min-height: 480px;
      }

      .hero h1 {
        font-size: 44px;
      }

      .section-heading {
        align-items: start;
      }

      .section-heading h2 {
        font-size: 30px;
      }

      .product-grid,
      .features {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>
  <header class="header">
    <a class="logo" href="#">Nova<span>Mobiles</span></a>
    <nav class="nav" aria-label="Main navigation">
      <a href="#products">Phones</a>
      <a href="#features">Why us</a>
    </nav>
    <button class="cart-button" id="cartButton" aria-label="Open cart">
      Cart <span id="cartCount">0</span>
    </button>
  </header>

  <main>
    <section class="hero">
      <div>
        <p class="eyebrow">Flagship deals</p>
        <h1>Technology that moves with you.</h1>
        <p>Explore powerful smartphones at honest prices with fast delivery and warranty.</p>
        <a class="primary-button" href="#products">Shop phones</a>
      </div>
      <div class="hero-card" aria-hidden="true">📱</div>
    </section>

    <section class="section" id="products">
      <div class="section-heading">
        <div>
          <p class="eyebrow">Featured collection</p>
          <h2>Popular phones</h2>
        </div>
        <select id="sortProducts" aria-label="Sort products">
          <option value="featured">Featured</option>
          <option value="low">Price: Low to High</option>
          <option value="high">Price: High to Low</option>
        </select>
      </div>
      <div class="product-grid" id="productGrid"></div>
    </section>

    <section class="features" id="features">
      <article><span>🚚</span><h3>Fast delivery</h3><p>Free shipping on eligible orders.</p></article>
      <article><span>🛡️</span><h3>1-year warranty</h3><p>Every device is covered.</p></article>
      <article><span>↩️</span><h3>Easy returns</h3><p>30-day return guarantee.</p></article>
    </section>
  </main>

  <aside class="cart" id="cart" aria-hidden="true">
    <div class="cart-header">
      <h2>Your cart</h2>
      <button class="close-button" id="closeCart" aria-label="Close cart">×</button>
    </div>
    <div id="cartItems"></div>
    <div class="cart-footer">
      <strong>Total: $<span id="cartTotal">0</span></strong>
      <button class="checkout-button" id="checkoutButton">Checkout</button>
    </div>
  </aside>
  <div class="overlay" id="overlay"></div>

  <script>
    const products = [
      { id: 1, name: "Nova Pro X", description: "256GB · 6.7 inch OLED", price: 899, emoji: "📱" },
      { id: 2, name: "Nova Air", description: "128GB · 6.1 inch OLED", price: 649, emoji: "📲" },
      { id: 3, name: "Nova Lite", description: "128GB · 5G · Dual camera", price: 399, emoji: "☎️" },
      { id: 4, name: "Nova Fold", description: "512GB · Foldable display", price: 1299, emoji: "📱" },
      { id: 5, name: "Nova Mini", description: "64GB · Compact design", price: 299, emoji: "📲" },
      { id: 6, name: "Nova Ultra", description: "1TB · Triple camera", price: 1499, emoji: "📱" }
    ];

    let cart = [];
    const grid = document.getElementById("productGrid");
    const cartElement = document.getElementById("cart");
    const overlay = document.getElementById("overlay");

    function renderProducts(items) {
      grid.innerHTML = items.map(product => `
        <article class="product-card">
          <div class="product-image">${product.emoji}</div>
          <h3>${product.name}</h3>
          <p>${product.description}</p>
          <div class="product-footer">
            <span class="product-price">$${product.price}</span>
            <button class="add-button" data-id="${product.id}">Add to cart</button>
          </div>
        </article>
      `).join("");
    }

    function renderCart() {
      document.getElementById("cartCount").textContent = cart.length;
      document.getElementById("cartItems").innerHTML = cart.length
        ? cart.map((item, index) => `
            <div class="cart-item">
              <div class="cart-item-emoji">${item.emoji}</div>
              <div>
                <strong>${item.name}</strong>
                <div>$${item.price}</div>
              </div>
              <button class="remove-button" data-index="${index}" aria-label="Remove ${item.name}">×</button>
            </div>
          `).join("")
        : '<p class="empty-cart">Your cart is empty.</p>';

      document.getElementById("cartTotal").textContent =
        cart.reduce((total, item) => total + item.price, 0);
    }

    function openCart() {
      cartElement.classList.add("open");
      cartElement.setAttribute("aria-hidden", "false");
      overlay.classList.add("open");
    }

    function closeCart() {
      cartElement.classList.remove("open");
      cartElement.setAttribute("aria-hidden", "true");
      overlay.classList.remove("open");
    }

    grid.addEventListener("click", event => {
      if (!event.target.matches(".add-button")) return;
      const product = products.find(item => item.id === Number(event.target.dataset.id));
      cart.push(product);
      renderCart();
      openCart();
    });

    document.getElementById("cartItems").addEventListener("click", event => {
      if (!event.target.matches(".remove-button")) return;
      cart.splice(Number(event.target.dataset.index), 1);
      renderCart();
    });

    document.getElementById("sortProducts").addEventListener("change", event => {
      const sorted = [...products];

      if (event.target.value === "low") {
        sorted.sort((a, b) => a.price - b.price);
      }

      if (event.target.value === "high") {
        sorted.sort((a, b) => b.price - a.price);
      }

      renderProducts(sorted);
    });

    document.getElementById("cartButton").addEventListener("click", openCart);
    document.getElementById("closeCart").addEventListener("click", closeCart);
    overlay.addEventListener("click", closeCart);

    document.getElementById("checkoutButton").addEventListener("click", () => {
      alert(cart.length ? "Checkout demo complete!" : "Your cart is empty.");
    });

    renderProducts(products);
    renderCart();
  </script>
</body>
</html>
