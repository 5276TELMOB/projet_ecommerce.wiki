Welcome to the projet_ecommerce wiki!
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Boutique de Vêtements</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #333;
            color: #fff;
            padding: 10px 0;
            text-align: center;
        }
        .container {
            width: 80%;
            margin: auto;
            overflow: hidden;
        }
        .product {
            background: #fff;
            margin: 20px;
            padding: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
            text-align: center;
        }
        .product img {
            max-width: 100%;
            height: auto;
        }
        .product h2 {
            margin: 10px 0;
        }
        .product p {
            color: #555;
        }
        .product button {
            background-color: #333;
            color: #fff;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
        }
        .product button:hover {
            background-color: #555;
        }
    </style>
</head>
<body>
    <header>
        <h1>Boutique de Vêtements</h1>
    </header>
    <div class="container">
        <div class="product">
            <img src="tshirt.jpg" alt="T-shirt">
            <h2>T-shirt</h2>
            <p>Prix: 20€</p>
            <button>Ajouter au panier</button>
        </div>
        <div class="product">
            <img src="jeans.jpg" alt="Jeans">
            <h2>Jeans</h2>
            <p>Prix: 40€</p>
            <button>Ajouter au panier</button>
        </div>
        <!-- Ajoutez plus de produits ici -->
    </div>
</body>
</html>
