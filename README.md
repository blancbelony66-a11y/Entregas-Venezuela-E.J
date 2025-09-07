# Entregas-Venezuela-E.J
Disfruta la compra por el extranjero desde la comodidad de su hogar 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Entregas Venezuela E.J.</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .section-title {
            position: relative;
            padding-bottom: 0.5rem;
            margin-bottom: 1.5rem;
        }
        .section-title::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50px;
            height: 4px;
            background-color: #2563eb;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">

    <!-- Header Section -->
    <header class="bg-blue-600 text-white shadow-md p-4 sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <a href="#" class="text-xl md:text-2xl font-bold">
                ENTREGAS VENEZUELA E.J.
            </a>
            <nav class="flex space-x-6">
                <a href="#inicio" class="hover:text-gray-200">Inicio</a>
                <a href="#servicios" class="hover:text-gray-200">Servicios</a>
                <a href="#envios" class="hover:text-gray-200">Envíos</a>
                <a href="#contacto" class="hover:text-gray-200">Contacto</a>
            </nav>
        </div>
    </header>

    <main class="container mx-auto px-4 py-8 md:py-16">

        <!-- Hero Section -->
        <section id="inicio" class="text-center py-16 md:py-24 bg-white rounded-xl shadow-lg mb-8">
            <h1 class="text-4xl md:text-5xl font-extrabold mb-4 text-blue-800 leading-tight">
                Traemos tus compras del mundo a Venezuela
            </h1>
            <p class="text-lg md:text-xl text-gray-600 mb-8 max-w-2xl mx-auto">
                Olvídate de las barreras. Te ayudamos a comprar en las tiendas más grandes del extranjero y recibir tus productos en la puerta de tu casa.
            </p>
            <a href="#servicios" class="inline-block bg-blue-600 text-white font-bold py-3 px-8 rounded-full shadow-lg hover:bg-blue-700 transition duration-300">
                ¡Conoce nuestros servicios!
            </a>
        </section>

        <!-- Services Section -->
        <section id="servicios" class="py-12">
            <h2 class="section-title text-3xl font-bold text-blue-700 mb-8">Nuestros Servicios</h2>
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Service Card 1: Compras en el extranjero -->
                <div class="bg-white p-6 rounded-lg shadow-md transition-transform duration-300 hover:scale-105">
                    <h3 class="text-xl font-bold text-blue-600 mb-2">Compra en el Extranjero</h3>
                    <p class="text-gray-700">Compramos por ti en las tiendas más grandes de EE. UU. Solo envíanos el link del producto y nosotros nos encargamos del resto.</p>
                </div>
                <!-- Service Card 2: Entrega en tu ciudad -->
                <div class="bg-white p-6 rounded-lg shadow-md transition-transform duration-300 hover:scale-105">
                    <h3 class="text-xl font-bold text-blue-600 mb-2">Entrega en Venezuela</h3>
                    <p class="text-gray-700">Recibimos tus productos en Venezuela y los entregamos directamente en Caracas o en la oficina de Zoom más cercana en tu estado.</p>
                </div>
                <!-- Service Card 3: Consolidación de paquetes -->
                <div class="bg-white p-6 rounded-lg shadow-md transition-transform duration-300 hover:scale-105">
                    <h3 class="text-xl font-bold text-blue-600 mb-2">Consolidación de Paquetes</h3>
                    <p class="text-gray-700">Ahorra dinero en el flete. Agrupamos todos tus pedidos en un solo envío para que pagues menos y recibas todo junto.</p>
                </div>
            </div>
        </section>

        <!-- Stores Section -->
        <section class="py-12">
            <h2 class="section-title text-3xl font-bold text-blue-700 mb-8">Tiendas Disponibles</h2>
            <p class="text-lg text-gray-700 mb-6">
                Te damos acceso a cualquier tienda en línea que haga envíos a los Estados Unidos. Algunas de las más populares son:
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-6 text-center">
                <div class="bg-white p-4 rounded-lg shadow-md"><p class="font-bold">Amazon</p></div>
                <div class="bg-white p-4 rounded-lg shadow-md"><p class="font-bold">eBay</p></div>
                <div class="bg-white p-4 
