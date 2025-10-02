<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CP10 SPORTS - Catálogo de Camisas</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f3f4f6; margin: 0; padding: 0; }
    .container { max-width: 1200px; margin: auto; padding: 20px; }
    h1 { text-align: center; margin-bottom: 30px; }
    .form, .cart { background: white; padding: 20px; border-radius: 15px; margin-bottom: 30px; }
    input { width: 100%; padding: 10px; margin-bottom: 10px; border-radius: 8px; border: 1px solid #ccc; }
    button { padding: 10px 20px; border: none; border-radius: 8px; background: #1f2937; color: white; cursor: pointer; }
    button:hover { background: #111827; }
    .products { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; }
    .product { background: white; border-radius: 15px; overflow: hidden; text-align: center; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    .product img { width: 100%; height: 250px; object-fit: cover; }
    .cart-items { margin-bottom: 15px; }
    .cart-item { display: flex; justify-content: space-between; margin-bottom: 5px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>CP10 SPORTS - Catálogo de Camisas</h1><div class="form">
  <h2>Adicionar Camisa</h2>
  <input type="text" id="name" placeholder="Nome da camisa">
  <input type="text" id="price" placeholder="Preço (ex: 150)">
  <input type="text" id="image" placeholder="URL da imagem">
  <button onclick="addProduct()">Adicionar</button>
</div>

<div class="products" id="products"></div>

<div class="cart">
  <h2>Carrinho</h2>
  <div id="cart-items" class="cart-items"></div>
  <div id="cart-total"></div>
  <button onclick="checkout()">Finalizar Pedido no WhatsApp</button>
</div>

  </div>  <script>
    const products = [
      { name: 'Camisa Barcelona 23/24', price: 150, image: 'https://via.placeholder.com/300x400.png?text=Barcelona+23/24' },
      { name: 'Camisa Real Madrid 23/24', price: 150, image: 'https://via.placeholder.com/300x400.png?text=Real+Madrid+23/24' }
    ];

    const cart = [];

    function renderProducts() {
      const container = document.getElementById('products');
      container.innerHTML = '';
      products.forEach((p, i) => {
        const div = document.createElement('div');
        div.className = 'product';
        div.innerHTML = `
          <img src='${p.image}' alt='${p.name}'>
          <h3>${p.name}</h3>
          <p>R$ ${p.price.toFixed(2)}</p>
          <button onclick='addToCart(${i})'>Adicionar ao Carrinho</button>
        `;
        container.appendChild(div);
      });
    }

    function addProduct() {
      const name = document.getElementById('name').value;
      const price = parseFloat(document.getElementById('price').value);
      const image = document.getElementById('image').value;
      if (!name || !price || !image) return;
      products.push({ name, price, image });
      document.getElementById('name').value = '';
      document.getElementById('price').value = '';
      document.getElementById('image').value = '';
      renderProducts();
    }

    function addToCart(index) {
      cart.push(products[index]);
      renderCart();
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      renderCart();
    }

    function renderCart() {
      const container = document.getElementById('cart-items');
      container.innerHTML = '';
      let total = 0;
      cart.forEach((item, i) => {
        total += item.price;
        const div = document.createElement('div');
        div.className = 'cart-item';
        div.innerHTML = `
          <span>${item.name} - R$ ${item.price.toFixed(2)}</span>
          <button onclick='removeFromCart(${i})'>Remover</button>
        `;
        container.appendChild(div);
      });
      document.getElementById('cart-total').innerHTML = `<strong>Total: R$ ${total.toFixed(2)}</strong>`;
    }

    function checkout() {
      if (cart.length === 0) return;
      let message = 'Olá, gostaria de finalizar meu pedido:%0A%0A';
      cart.forEach((item, i) => {
        message += `${i+1}. ${item.name} - R$ ${item.price.toFixed(2)}%0A`;
      });
      let total = cart.reduce((acc, item) => acc + item.price, 0);
      message += `%0ATotal: R$ ${total.toFixed(2)}`;
      const phone = '5547991938901';
      const url = `https://wa.me/${phone}?text=${message}`;
      window.open(url, '_blank');
    }

    renderProducts();
  </script></body>
</html>