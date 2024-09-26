<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shopping & Music App</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css"></link>
    <link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/axios@0.21.1/dist/axios.min.js"></script>
</head>
<body class="bg-gray-100 h-screen">
    <header class="bg-white py-4">
        <nav class="container mx-auto flex justify-between items-center">
            <a href="#" class="text-2xl font-bold">Shopping & Music App</a>
            <ul class="flex items-center">
                <li class="mr-4"><a href="#" class="text-gray-600 hover:text-gray-900">Home</a></li>
                <li class="mr-4"><a href="#" class="text-gray-600 hover:text-gray-900">Shopping</a></li>
                <li class="mr-4"><a href="#" class="text-gray-600 hover:text-gray-900">Music</a></li>
                <li><a href="#" class="text-gray-600 hover:text-gray-900">More</a></li>
            </ul>
        </nav>
    </header>
    <main class="container mx-auto p-4">
        <section class="bg-white p-4 rounded shadow-md">
            <h2 class="text-2xl font-bold mb-4">Shopping Segment</h2>
            <div class="grid grid-cols-3 gap-4">
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">Photo Shopping Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Bags</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Home</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Men Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Crafts</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Appliances</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Musical</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pets</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Household</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Food</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Garden</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Baby Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Toy</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Sports</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Kids</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Industrial</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Products</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">Audio Shopping Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Bags</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Home</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Men Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Crafts</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Appliances</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Musical</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pets</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Household</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Food</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Garden</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Baby Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Toy</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Sports</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Kids</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Industrial</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Products</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">Video Shopping Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Bags</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Home</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Men Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Crafts</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Appliances</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Musical</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pets</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Household</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Food</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Garden</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Baby Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Toy</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Sports</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Kids</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Industrial</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Products</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">AI Voice Shopping Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Bags</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Home</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Men Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900"> Crafts</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Appliances</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Musical</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pets</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Household</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Food</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Garden</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Baby Wares</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Toy</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Sports</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Kids</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Industrial</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Products</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
            </div>
        </section>
        <section class="bg-white p-4 rounded shadow-md">
            <h2 class="text-2xl font-bold mb-4">Music Segment</h2>
            <div class="grid grid-cols-3 gap-4">
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">Audio Music Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Afrobeat Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pop Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Gospel Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Hip Hop Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Reggae Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Music</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">Video Music Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Afrobeat Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pop Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Gospel Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Hip Hop Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Reggae Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Music</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
                <div class="bg-white p-4 rounded shadow-md">
                    <h3 class="text-lg font-bold mb-2">AI Voice Music Segment</h3>
                    <ul>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Afrobeat Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Pop Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Gospel Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray -900">Hip Hop Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">Reggae Tracks</a></li>
                        <li><a href="#" class="text-gray-600 hover:text-gray-900">More Music</a></li>
                    </ul>
                    <button class="bg-orange-500 hover:bg-orange-700 text-white font-bold py-2 px-4 rounded">Search</button>
                </div>
            </div>
        </section>
    </main>
    <script>
        // Fetch products from API
        axios.get('https://example.com/api/products')
            .then(response => {
                const products = response.data;
                const productsHtml = products.map(product => `
                    <div class="bg-white p-4 rounded shadow-md">
                        <h2 class="text-lg font-bold mb-2">${product.name}</h2>
                        <p class="text-gray-600">${product.description}</p>
                        <p class="text-gray-600">${product.price}</p>
                    </div>
                `).join('');
                document.getElementById('products').innerHTML = productsHtml;
            })
            .catch(error => {
                console.error(error);
            });
    </script>
</body>
</html>