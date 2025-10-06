# Hunter<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Southern Water Rods</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: Arial, sans-serif; margin:0; background:#eef; }
    header { background: #004466; color: #fff; padding: 20px 0; text-align: center; }
    .container { max-width: 900px; margin: 40px auto; background: #fff; padding: 30px 40px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.08);}
    h2 { color: #004466; }
    .products { display: flex; flex-wrap: wrap; gap: 30px; }
    .product { background: #f8f8f8; border-radius: 6px; box-shadow: 0 1px 4px rgba(0,0,0,0.07); width: 250px; padding: 18px; text-align: center;}
    .product img { width: 100%; height: 160px; object-fit: cover; border-radius: 4px; }
    .product h3 { margin: 12px 0 8px; }
    .price { color: #008060; font-weight: bold; font-size: 18px; margin-bottom: 12px;}
    button { background: #004466; color: #fff; border: none; padding: 10px 18px; border-radius: 5px; cursor: pointer; font-size: 16px;}
    button:hover { background: #0077aa;}
    .cart { margin-top: 30px; padding: 15px; background: #ddf; border-radius: 6px;}
    .cart-title { font-weight: bold; margin-bottom: 8px;}
    .cart-list { margin-bottom: 12px; }
    .cart-list li { margin-bottom: 4px; }
  </style>
</head>
<body>
  <header>
    <h1>Southern Water Rods</h1>
    <p>Your One-Stop Shop for Quality Fishing Rods</p>
  </header>
  <div class="container">
    <h2>Our Fishing Rods</h2>
    <div class="products" id="products">
      <!-- Products will be injected by JavaScript -->
    </div>

    <div class="cart" id="cart">
      <div class="cart-title">Shopping Cart</div>
      <ul class="cart-list" id="cart-list"></ul>
      <div id="cart-total"></div>
      <button onclick="checkout()" id="checkout-btn" style="display:none;">Checkout</button>
    </div>
  </div>
  <script>
    // Sample product data
    const products = [
      {
        id: 1,
        name: "Classic Spinning Rod",
        price: 39.99,
        image: "https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=400&q=80",
        description: "Durable fiberglass spinning rod for beginners and pros."
      },
      {
        id: 2,
        name: "Carbon Fiber Baitcasting Rod",
        price: 79.99,
        image: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=400&q=80",
        description: "Lightweight carbon fiber rod for precision casting."
      },
      {
        id: 3,
        name: "Telescopic Travel Rod",
        price: 54.99,
        image: "https://images.unsplash.com/photo-1502086223501-7ea6ecd79368?auto=format&fit=crop&w=400&q=80",
        description: "Compact telescopic rod, perfect for traveling anglers."
      },
      {
        id: 4,
        name: "Kids' Fishing Rod",
        price: 19.99,
        image: "https://images.unsplash.com/photo-1465101046530-73398c7f28ca?auto=format&fit=crop&w=400&q=80",
        description: "Easy-to-handle rod for young fishing enthusiasts."
      }
    ];

    // Render products
    const productsDiv = document.getElementById('products');
    products.forEach(product => {
      const p = document.createElement('div');
      p.className = 'product';
      p.innerHTML = `
        <img src="${product.image}" alt="${product.name}">
        <h3>${product.name}</h3>
        <div class="price">$${product.price.toFixed(2)}</div>
        <div>${product.description}</div>
        <button onclick="addToCart(${product.id})">Add to Cart</button>
      `;
      productsDiv.appendChild(p);
    });

    // Cart logic
    let cart = [];

    function addToCart(id) {
      const product = products.find(p => p.id === id);
      const cartItem = cart.find(item => item.id === id);
      if (cartItem) {
        cartItem.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
    }

    function removeFromCart(id) {
      cart = cart.filter(item => item.id !== id);
      renderCart();
    }

    function renderCart() {
      const cartList = document.getElementById('cart-list');
      cartList.innerHTML = '';
      let total = 0;
      cart.forEach(item => {
        total += item.price * item.qty;
        const li = document.createElement('li');
        li.innerHTML = `
          ${item.name} x${item.qty} - $${(item.price * item.qty).toFixed(2)}
          <button style="margin-left:12px;background:#c00;" onclick="removeFromCart(${item.id})">Remove</button>
        `;
        cartList.appendChild(li);
      });
      document.getElementById('cart-total').innerText = cart.length > 0 ? `Total: $${total.toFixed(2)}` : '';
      document.getElementById('checkout-btn').style.display = cart.length > 0 ? 'inline-block' : 'none';
    }

    function checkout() {
      alert('Thank you for your purchase! (Checkout is a demo.)');
      cart = [];
      renderCart();
    }
  </script>
</body>
</html>
