<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VIRELLYE | Italian Luxury Skincare</title>
    
    <!-- Tailwind CSS & Google Fonts -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400&family=Inter:wght@200;300;400;500;600&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg: #f8f6f2;
            --text: #171717;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: #fff;
            color: var(--text);
            overflow-x: hidden;
        }

        h1, h2, h3, .serif {
            font-family: 'Playfair Display', serif;
        }

        /* HERO BACKGROUND */
        .hero-gradient {
            background: linear-gradient(
                to right,
                rgba(245, 244, 240, 0.95) 28%,
                rgba(245, 244, 240, 0.6) 65%,
                rgba(245, 244, 240, 0.1)
            ),
            url('');
            background-size: cover;
            background-position: center;
        }

        nav {
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
        }

        /* CONFIGURACIÓN DE FILTROS Y TRANSICIÓN ESTÁNDAR */
        .product-card {
            transition: opacity 0.5s cubic-bezier(0.25, 1, 0.5, 1), transform 0.5s cubic-bezier(0.25, 1, 0.5, 1), box-shadow 0.5s ease;
            opacity: 1;
        }
        
        .product-card.hidden-card {
            opacity: 0;
            position: absolute;
            pointer-events: none;
            visibility: hidden;
        }

        /* CONTENEDOR DE IMAGEN POR DEFECTO (PÁGINA PRINCIPAL: ESTÁTICO) */
        .product-image-container {
            position: relative;
            overflow: hidden;
            background: #fafaf9; 
            border-radius: 8px;
            max-width: 220px; 
            margin: 0 auto; 
            transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        /* --- EFECTO DE MOVIMIENTO DINÁMICO (SOLO AL FILTRAR/BUSCAR) --- */
        .active-search-mode .product-card:not(.hidden-card):hover .product-image-container {
            transform: translateY(-8px);
            box-shadow: 0 12px 24px rgba(0, 0, 0, 0.04);
        }

        /* MICRO-INTERACTIONS (Elementos de UI) */
        @keyframes pop {
            0% { transform: scale(0.7); }
            50% { transform: scale(1.25); }
            100% { transform: scale(1); }
        }
        .badge-pop { animation: pop 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }

        @keyframes slideInUp {
            from { transform: translateY(15px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .animate-item { animation: slideInUp 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards; }

        /* TOAST NOTIFICATION */
        #toast {
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            transform: translateY(100px) translateX(-50%);
        }
        #toast.show {
            transform: translateY(0) translateX(-50%);
            opacity: 1;
        }

        /* CUSTOM SCROLLBAR */
        ::-webkit-scrollbar { width: 5px; }
        ::-webkit-scrollbar-track { background: #fdfdfd; }
        ::-webkit-scrollbar-thumb { background: #e4e4e7; border-radius: 999px; }
    </style>
</head>

<body class="antialiased">

    <!-- TOAST NOTIFICATION -->
    <div id="toast" class="fixed bottom-8 left-1/2 -translate-x-1/2 bg-zinc-950 text-white text-[11px] tracking-[0.2em] uppercase px-6 py-3.5 rounded-full z-[200] opacity-0 pointer-events-none shadow-xl flex items-center space-x-3">
        <span class="w-1.5 h-1.5 bg-emerald-400 rounded-full inline-block"></span>
        <span id="toast-msg">Added to bag</span>
    </div>

    <!-- ANNOUNCEMENT BAR -->
    <div id="promo-bar" class="bg-black text-white text-[10px] tracking-[0.3em] py-3 text-center uppercase font-light">
        FREE SHIPPING ON ORDERS OVER $25 USD
    </div>

    <!-- NAV -->
    <nav class="flex justify-between items-center px-6 md:px-12 py-5 bg-white/80 sticky top-0 z-50 border-b border-zinc-100">
        <div class="text-2xl tracking-[0.4em] font-light serif uppercase select-none cursor-pointer hover:opacity-70 transition">
            Virellye
        </div>
        
        <div class="hidden lg:flex space-x-12 text-[10px] uppercase tracking-[0.2em] font-medium text-zinc-400">
            <a href="#collection" class="hover:text-black transition-colors duration-300 relative group py-1">
                Shop
                <span class="absolute bottom-0 left-0 w-0 h-[1px] bg-black transition-all duration-300 group-hover:w-full"></span>
            </a>
            <a href="#collection" onclick="filterCategory('all')" class="hover:text-black transition-colors duration-300 relative group py-1">
                Bestsellers
                <span class="absolute bottom-0 left-0 w-0 h-[1px] bg-black transition-all duration-300 group-hover:w-full"></span>
            </a>
            <a href="#" class="hover:text-black transition-colors duration-300 relative group py-1">
                About
                <span class="absolute bottom-0 left-0 w-0 h-[1px] bg-black transition-all duration-300 group-hover:w-full"></span>
            </a>
        </div>

        <div class="flex items-center space-x-6">
            <button onclick="toggleCart()" class="relative p-1 hover:scale-105 transition duration-300" aria-label="Open Cart">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-width="1.2"/>
                </svg>
                <span id="cart-count" class="absolute -top-1 -right-1 bg-black text-white text-[8px] w-4 h-4 rounded-full flex items-center justify-center opacity-0 scale-75 transition-all duration-300 font-medium">
                    0
                </span>
            </button>
        </div>
    </nav>

    <!-- HERO -->
    <header class="hero-gradient h-[85vh] flex items-center px-6 md:px-24">
        <div class="max-w-xl">
            <span class="text-[10px] uppercase tracking-[0.5em] text-zinc-500 mb-4 block font-medium">
                Mediterranean Botanical Lab
            </span>
            <h1 class="text-5xl md:text-7xl mb-6 leading-[1.15] font-light tracking-tight">
                Luxury Italian <br>
                <span class="italic font-normal serif text-zinc-800">Skincare</span>
            </h1>
            <p class="text-sm md:text-base mb-10 font-light text-zinc-600 max-w-sm leading-relaxed">
                Conscious formulas, ultra-refined textures. High-performance results crafted for modern skin.
            </p>
            <a href="#collection" class="inline-block bg-black text-white px-10 py-4 text-[10px] uppercase tracking-[0.3em] hover:bg-zinc-800 transition-all duration-300 shadow-lg shadow-black/5 rounded-full">
                Shop Collection
            </a>
        </div>
    </header>

    <!-- PRODUCTS SECTION -->
    <section id="collection" class="py-24 px-6 md:px-12 max-w-[1200px] mx-auto scroll-mt-20">
        
        <!-- Header & Filters -->
        <div class="flex flex-col md:flex-row justify-between items-start md:items-baseline mb-16 border-b border-zinc-100 pb-6 gap-6">
            <div>
                <h2 class="text-2xl md:text-3xl serif font-light tracking-wide mb-1">The Bestsellers</h2>
                <p class="text-zinc-400 italic text-xs font-light tracking-wide">Our most coveted treatments.</p>
            </div>
            
            <div class="flex flex-wrap gap-2 text-[10px] uppercase tracking-widest font-medium">
                <button onclick="filterCategory('all')" id="btn-all" class="filter-btn px-4 py-2 rounded-full border border-black bg-black text-white transition duration-300">All</button>
                <button onclick="filterCategory('hydration')" id="btn-hydration" class="filter-btn px-4 py-2 rounded-full border border-zinc-200 text-zinc-400 hover:border-zinc-400 hover:text-black transition duration-300">Hydration</button>
                <button onclick="filterCategory('pores')" id="btn-pores" class="filter-btn px-4 py-2 rounded-full border border-zinc-200 text-zinc-400 hover:border-zinc-400 hover:text-black transition duration-300">Pores & Oil</button>
                <button onclick="filterCategory('cleanser')" id="btn-cleanser" class="filter-btn px-4 py-2 rounded-full border border-zinc-200 text-zinc-400 hover:border-zinc-400 hover:text-black transition duration-300">Cleansers</button>
            </div>
        </div>

        <!-- PRODUCT GRID (El id grid-container controlará el modo de búsqueda mediante JS) -->
        <div id="grid-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-x-8 gap-y-16 text-center">
            
            <!-- PRODUCTO 1 -->
            <div class="product-card group flex flex-col justify-between" data-category="hydration">
                <div>
                    <div class="product-image-container aspect-[4/5] mb-4">
                        <img src="https://i.ibb.co/n8Y37zGx/234-sin-t-tulo-20260521020327.png" alt="Hyaluronic Acid">></a>" alt="Hyaluronic Acid" class="w-full h-full object-cover">
                    </div>
                    <div class="px-2">
                        <h3 class="text-[13px] font-medium text-zinc-900 mb-1">Hyaluronic Acid 2% + B5</h3>
                        <p class="text-[11px] text-zinc-400 mb-2 font-light">Deep cellular hydration & plumping.</p>
                    </div>
                </div>
                <div class="px-4 mt-2">
                    <p class="text-[12px] font-medium text-zinc-900 mb-3">$18.00 <span class="text-[9px] text-zinc-400 uppercase">usd</span></p>
                    <button onclick="addToCart('Hyaluronic Acid 2% + B5', 18.00)" class="w-full border border-zinc-900 py-2.5 text-[9px] uppercase tracking-[0.25em] font-medium hover:bg-black hover:text-white transition-all duration-300 rounded-full">
                        Add to Bag
                    </button>
                </div>
            </div>

            <!-- PRODUCTO 2 -->
            <div class="product-card group flex flex-col justify-between" data-category="pores">
                <div>
                    <div class="product-image-container aspect-[4/5] mb-4">
                        <img src="https://i.ibb.co/NdNXk4G1/235-sin-t-tulo-20260521020402.png></a>" alt="Niacinamide" class="w-full h-full object-cover">
                    </div>
                    <div class="px-2">
                        <h3 class="text-[13px] font-medium text-zinc-900 mb-1">Niacinamide 10% + Zinc</h3>
                        <p class="text-[11px] text-zinc-400 mb-2 font-light">Refines pores and balances oil.</p>
                    </div>
                </div>
                <div class="px-4 mt-2">
                    <p class="text-[12px] font-medium text-zinc-900 mb-3">$14.00 <span class="text-[9px] text-zinc-400 uppercase">usd</span></p>
                    <button onclick="addToCart('Niacinamide 10% + Zinc', 14.00)" class="w-full border border-zinc-900 py-2.5 text-[9px] uppercase tracking-[0.25em] font-medium hover:bg-black hover:text-white transition-all duration-300 rounded-full">
                        Add to Bag
                    </button>
                </div>
            </div>

            <!-- PRODUCTO 3 -->
            <div class="product-card group flex flex-col justify-between" data-category="cleanser">
                <div>
                    <div class="product-image-container aspect-[4/5] mb-4">
                        <img src="https://i.ibb.co/35RTpT7t/236-sin-t-tulo-20260521020437.png></a>" alt="Gentle Cleanser" class="w-full h-full object-cover">
                    </div>
                    <div class="px-2">
                        <h3 class="text-[13px] font-medium text-zinc-900 mb-1">Gentle Cleanser</h3>
                        <p class="text-[11px] text-zinc-400 mb-2 font-light">Purifies without damaging the barrier.</p>
                    </div>
                </div>
                <div class="px-4 mt-2">
                    <p class="text-[12px] font-medium text-zinc-900 mb-3">$16.00 <span class="text-[9px] text-zinc-400 uppercase">usd</span></p>
                    <button onclick="addToCart('Gentle Cleanser', 16.00)" class="w-full border border-zinc-900 py-2.5 text-[9px] uppercase tracking-[0.25em] font-medium hover:bg-black hover:text-white transition-all duration-300 rounded-full">
                        Add to Bag
                    </button>
                </div>
            </div>

            <!-- PRODUCTO 4 -->
            <div class="product-card group flex flex-col justify-between" data-category="hydration">
                <div>
                    <div class="product-image-container aspect-[4/5] mb-4">
                        <img src="https://i.ibb.co/mFbNjnPR/237-sin-t-tulo-20260521020503.png" ></a>" alt="Peptide Eye Cream" class="w-full h-full object-cover">
                    </div>
                    <div class="px-2">
                        <h3 class="text-[13px] font-medium text-zinc-900 mb-1">Peptide Eye Cream</h3>
                        <p class="text-[11px] text-zinc-400 mb-2 font-light">Smooths fine lines and hydrates.</p>
                    </div>
                </div>
                <div class="px-4 mt-2">
                    <p class="text-[12px] font-medium text-zinc-900 mb-3">$26.00 <span class="text-[9px] text-zinc-400 uppercase">usd</span></p>
                    <button onclick="addToCart('Peptide Eye Cream', 26.00)" class="w-full border border-zinc-900 py-2.5 text-[9px] uppercase tracking-[0.25em] font-medium hover:bg-black hover:text-white transition-all duration-300 rounded-full">
                        Add to Bag
                    </button>
                </div>
            </div>

        </div>
            <!-- FOOTER / SOCIAL -->
    <footer class="py-20 text-center border-t border-zinc-100">
        <div class="flex flex-col items-center space-y-4">
            <span class="text-[10px] uppercase tracking-[0.3em] text-zinc-400">Follow our journey</span>
            <a href="https://www.instagram.com/virellye" target="_blank" 
               class="text-sm serif italic text-zinc-900 hover:text-zinc-500 transition-colors duration-300">
                @virellye
            </a>
        </div>
    </footer>

    </section>

    <!-- BACKDROP -->
    <div id="overlay" onclick="toggleCart()" class="fixed inset-0 bg-black/20 backdrop-blur-[4px] hidden opacity-0 transition-opacity duration-300 z-[90]"></div>

    <!-- CART SIDEBAR -->
    <div id="cart-sidebar" class="fixed inset-y-0 right-0 w-full sm:w-[440px] bg-white z-[100] shadow-[-10px_0_40px_rgba(0,0,0,0.03)] transform translate-x-full transition-transform duration-500 ease-in-out p-8 flex flex-col">
        
        <div class="flex justify-between items-center mb-8 border-b border-zinc-100 pb-4">
            <h2 class="text-lg serif uppercase tracking-widest font-light text-zinc-800">Your Bag</h2>
            <button onclick="toggleCart()" class="text-zinc-400 hover:text-black text-2xl p-2 transition duration-200">&times;</button>
        </div>

        <div id="cart-items" class="flex-grow overflow-y-auto space-y-6 pr-1">
            <!-- Dynamic items -->
        </div>

        <div class="border-t border-zinc-100 pt-6 mt-6">
            <div class="flex justify-between items-center mb-6">
                <span class="text-[10px] uppercase tracking-[0.2em] text-zinc-400 font-medium">Subtotal</span>
                <span id="cart-total" class="text-lg font-medium text-zinc-900">$0.00 USD</span>
            </div>
            <button onclick="simulateCheckout()" class="w-full bg-black text-white py-4 rounded-full text-[10px] uppercase tracking-[0.3em] font-medium hover:bg-zinc-800 transition-all duration-300 shadow-md shadow-black/5">
                Proceed to Checkout
            </button>
        </div>
    </div>

    <!-- SCRIPTS -->
    <script>
        let cart = {};

        // MANIPULACIÓN INTELIGENTE DEL MODO DE BÚSQUEDA
        function filterCategory(category) {
            const cards = document.querySelectorAll('.product-card');
            const buttons = document.querySelectorAll('.filter-btn');
            const gridContainer = document.getElementById('grid-container');
            
            // Si el usuario selecciona algo diferente a 'all', activamos el modo movimiento
            if (category !== 'all') {
                gridContainer.classList.add('active-search-mode');
            } else {
                gridContainer.classList.remove('active-search-mode');
            }

            buttons.forEach(btn => {
                btn.classList.remove('bg-black', 'text-white', 'border-black');
                btn.classList.add('border-zinc-200', 'text-zinc-400');
            });
            const activeBtn = document.getElementById(`btn-${category}`);
            activeBtn.classList.replace('border-zinc-200', 'border-black');
            activeBtn.classList.replace('text-zinc-400', 'text-white');
            activeBtn.classList.add('bg-black');

            cards.forEach(card => {
                if (category === 'all' || card.getAttribute('data-category') === category) {
                    card.classList.remove('hidden-card');
                } else {
                    card.classList.add('hidden-card');
                }
            });
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-msg').innerText = message;
            toast.classList.add('show');
            setTimeout(() => { toast.classList.remove('show'); }, 2500);
        }

        function addToCart(name, price) {
            if (cart[name]) {
                cart[name].qty += 1;
            } else {
                cart[name] = { price: price, qty: 1 };
            }
            updateUI();
            showToast(`${name} added to your bag`);
            
            const countEl = document.getElementById('cart-count');
            countEl.classList.remove('badge-pop');
            void countEl.offsetWidth; 
            countEl.classList.add('badge-pop');
        }

        function toggleCart() {
            const sidebar = document.getElementById('cart-sidebar');
            const overlay = document.getElementById('overlay');
            const isOpen = sidebar.classList.contains('translate-x-0');

            if (isOpen) {
                sidebar.classList.replace('translate-x-0', 'translate-x-full');
                overlay.classList.replace('opacity-100', 'opacity-0');
                setTimeout(() => overlay.classList.add('hidden'), 300);
                document.body.style.overflow = '';
            } else {
                overlay.classList.remove('hidden');
                setTimeout(() => overlay.classList.add('opacity-100'), 10);
                sidebar.classList.replace('translate-x-full', 'translate-x-0');
                document.body.style.overflow = 'hidden';
            }
        }

        function updateQty(name, amount) {
            if (!cart[name]) return;
            cart[name].qty += amount;
            if (cart[name].qty <= 0) delete cart[name];
            updateUI();
        }

        function updateUI() {
            const itemsContainer = document.getElementById('cart-items');
            const totalEl = document.getElementById('cart-total');
            const countEl = document.getElementById('cart-count');

            let total = 0;
            let totalItems = 0;
            let html = '';

            const keys = Object.keys(cart);

            if (keys.length === 0) {
                html = `
                    <div class="flex flex-col items-center justify-center py-32 text-center opacity-75">
                        <svg class="w-7 h-7 text-zinc-300 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-width="1"/>
                        </svg>
                        <p class="text-zinc-400 text-[10px] tracking-[0.2em] uppercase font-light">Your bag is empty</p>
                    </div>
                `;
            } else {
                keys.forEach(name => {
                    const item = cart[name];
                    total += item.price * item.qty;
                    totalItems += item.qty;

                    html += `
                        <div class="flex justify-between items-start border-b border-zinc-100 pb-5 animate-item">
                            <div class="text-left">
                                <h4 class="text-[11px] uppercase tracking-wider font-medium text-zinc-800 mb-2">${name}</h4>
                                <div class="flex items-center space-x-3 bg-zinc-50 px-3 py-1.5 rounded-full inline-flex">
                                    <button onclick="updateQty('${name}', -1)" class="text-zinc-400 hover:text-black font-medium transition text-xs px-1">-</button>
                                    <span class="text-[11px] font-medium w-4 text-center select-none">${item.qty}</span>
                                    <button onclick="updateQty('${name}', 1)" class="text-zinc-400 hover:text-black font-medium transition text-xs px-1">+</button>
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="text-[12px] font-medium text-zinc-900 mb-1">$${(item.price * item.qty).toFixed(2)}</div>
                                <button onclick="updateQty('${name}', -${item.qty})" class="text-[9px] text-zinc-400 hover:text-zinc-900 uppercase tracking-wider transition">Remove</button>
                            </div>
                        </div>
                    `;
                });
            }

            itemsContainer.innerHTML = html;
            totalEl.innerText = `$${total.toFixed(2)} USD`;

            if (totalItems > 0) {
                countEl.innerText = totalItems;
                countEl.classList.remove('opacity-0', 'scale-75');
                countEl.classList.add('opacity-100', 'scale-100');
            } else {
                countEl.classList.remove('opacity-100', 'scale-100');
                countEl.classList.add('opacity-0', 'scale-75');
            }
        }

        function simulateCheckout() {
            if (Object.keys(cart).length === 0) {
                showToast("Your bag is empty.");
                return;
            }
            showToast("Connecting with checkout bank...");
            setTimeout(() => {
                alert("✨ Order processed successfully! Thank you for choosing Virellye.");
                cart = {};
                updateUI();
                toggleCart();
            }, 1200);
        }
        
        document.addEventListener('DOMContentLoaded', updateUI);
    </script>
</body>
</html>


