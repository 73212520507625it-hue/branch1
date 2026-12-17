# sample-1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Delicious Bites - Food & Menu</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #fdf8f5;
            color: #444;
        }
        header {
            background-color: #d9534f;
            color: black;
            text-align: center;
            padding: 2rem 1rem;
        }
        .container {
            max-width: 800px;
            margin: 2rem auto;
            padding: 0 1rem;
        }
        .menu-item {
            background: white;
            border-radius: 8px;
            padding: 1.5rem;
            margin-bottom: 1rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .price {
            font-weight: bold;
            color: #d9534f;
            font-size: 1.2rem;
            margin-right: 0.75rem;
        }
        button {
            background-color: #28a745;
            color: white;
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
        }
        button:hover {
            background-color: #218838;
        }
    </style>
</head>
<body>

    <header>
        <h1>Delicious Bites</h1>
        <p>Fresh, hot, and ready to eat!</p>
    </header>

    <div class="container">
        <h2>Today's Menu</h2>

        <div class="menu-item">
            <div>
                <h3>Masala Dosa</h3>
                <p>Crispy rice crepe served with sambar and coconut chutney.</p>
            </div>
            <div>
                <span class="price">₹80</span>
                <button onclick="alert('Added Masala Dosa to your order!')">Order</button>
            </div>
        </div>

        <div class="menu-item">
            <div>
                <h3>Chicken Biryani</h3>
                <p>Fragrant basmati rice cooked with tender chicken and spices.</p>
            </div>
            <div>
                <span class="price">₹180</span>
                <button onclick="alert('Added Chicken Biryani to your order!')">Order</button>
            </div>
        </div>

        <div class="menu-item">
            <div>
                <h3>Paneer Butter Masala</h3>
                <p>Soft cottage cheese cubes in a rich, creamy tomato gravy.</p>
            </div>
            <div>
                <span class="price">₹150</span>
                <button onclick="alert('Added Paneer Butter Masala to your order!')">Order</button>
            </div>
        </div>
    </div>

</body>
</html>
