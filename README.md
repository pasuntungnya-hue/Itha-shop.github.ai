<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Itha Shop - Fashion Wanita Elegan</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #d4a5a5;
            --primary-dark: #b88484;
            --secondary: #f5e6e0;
            --accent: #8b6b6b;
            --dark: #2c2c2c;
            --light: #faf7f5;
            --gold: #d4af37;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--light);
            color: var(--dark);
            overflow-x: hidden;
        }

        h1, h2, h3, .brand {
            font-family: 'Playfair Display', serif;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand {
            font-size: 2rem;
            font-weight: 700;
            color: var(--primary-dark);
            text-decoration: none;
            letter-spacing: 2px;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            font-size: 0.95rem;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-icons {
            display: flex;
            gap: 1.5rem;
            align-items: center;
        }

        .nav-icons button {
            background: none;
            border: none;
            font-size: 1.2rem;
            cursor: pointer;
            color: var(--dark);
            position: relative;
            transition: transform 0.3s;
        }

        .nav-icons button:hover {
            transform: scale(1.1);
            color: var(--primary-dark);
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--primary);
            color: white;
            font-size: 0.7rem;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Hero Section */
        .hero {
            margin-top: 80px;
            height: 90vh;
            background: linear-gradient(135deg, var(--secondary) 0%, var(--light) 100%);
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            right: -10%;
            top: -10%;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(212,165,165,0.3) 0%, transparent 70%);
            border-radius: 50%;
        }

        .hero-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 2rem;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .hero-content h1 {
            font-size: 4rem;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            color: var(--dark);
        }

        .hero-content h1 span {
            color: var(--primary-dark);
            font-style: italic;
        }

        .hero-content p {
            font-size: 1.1rem;
            color: var(--accent);
            margin-bottom: 2rem;
            line-height: 1.8;
        }

        .btn-primary {
            display: inline-block;
            padding: 1rem 2.5rem;
            background: var(--primary-dark);
            color: white;
            text-decoration: none;
            border-radius: 30px;
            font-weight: 500;
            transition: all 0.3s;
            border: 2px solid var(--primary-dark);
            cursor: pointer;
        }

        .btn-primary:hover {
            background: transparent;
            color: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(184,132,132,0.3);
        }

        .btn-secondary {
            display: inline-block;
            padding: 1rem 2.5rem;
            background: transparent;
            color: var(--dark);
            text-decoration: none;
            border-radius: 30px;
            font-weight: 500;
            border: 2px solid var(--dark);
            margin-left: 1rem;
            transition: all 0.3s;
        }

        .btn-secondary:hover {
            background: var(--dark);
            color: white;
        }

        .hero-image {
            position: relative;
            height: 600px;
            background: url('https://images.unsplash.com/photo-1483985988355-763728e1935b?w=800&q=80') center/cover;
            border-radius: 20px;
            box-shadow: 0 30px 60px rgba(0,0,0,0.15);
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        /* Categories */
        .categories {
            padding: 5rem 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .section-title p {
            color: var(--accent);
        }

        .category-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .category-card {
            position: relative;
            height: 350px;
            border-radius: 15px;
            overflow: hidden;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .category-card:hover {
            transform: translateY(-10px);
        }

        .category-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .category-card:hover img {
            transform: scale(1.1);
        }

        .category-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.7), transparent);
            padding: 2rem;
            color: white;
        }

        .category-overlay h3 {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        /* Products Section */
        .products-section {
            padding: 5rem 2rem;
            background: white;
        }

        .products-container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .filter-bar {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 0.5rem 1.5rem;
            border: 1px solid var(--primary);
            background: transparent;
            color: var(--primary-dark);
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Poppins', sans-serif;
        }

        .filter-btn.active, .filter-btn:hover {
            background: var(--primary);
            color: white;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2.5rem;
        }

        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: all 0.3s;
            position: relative;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .product-badge {
            position: absolute;
            top: 15px;
            left: 15px;
            background: var(--gold);
            color: white;
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            z-index: 10;
        }

        .product-image {
            height: 350px;
            overflow: hidden;
            position: relative;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .product-card:hover .product-image img {
            transform: scale(1.1);
        }

        .product-actions {
            position: absolute;
            bottom: -50px;
            left: 0;
            right: 0;
            display: flex;
            justify-content: center;
            gap: 1rem;
            padding: 1rem;
            background: rgba(255,255,255,0.95);
            transition: bottom 0.3s;
        }

        .product-card:hover .product-actions {
            bottom: 0;
        }

        .action-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: none;
            background: var(--primary);
            color: white;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .action-btn:hover {
            background: var(--primary-dark);
            transform: scale(1.1);
        }

        .product-info {
            padding: 1.5rem;
        }

        .product-category {
            color: var(--primary-dark);
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        .product-name {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .product-price {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .current-price {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--primary-dark);
        }

        .original-price {
            text-decoration: line-through;
            color: #999;
            font-size: 0.9rem;
        }

        /* Admin Panel */
        .admin-panel {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            padding: 2rem;
        }

        .admin-container {
            background: white;
            width: 100%;
            max-width: 900px;
            max-height: 90vh;
            border-radius: 20px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        .admin-header {
            background: var(--dark);
            color: white;
            padding: 1.5rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .admin-content {
            padding: 2rem;
            overflow-y: auto;
            flex: 1;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: var(--dark);
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 0.8rem 1rem;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-family: 'Poppins', sans-serif;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--primary);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
        }

        .admin-products {
            margin-top: 2rem;
        }

        .admin-product-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1rem;
            background: var(--light);
            border-radius: 10px;
            margin-bottom: 1rem;
            transition: all 0.3s;
        }

        .admin-product-item:hover {
            background: var(--secondary);
        }

        .admin-product-img {
            width: 60px;
            height: 60px;
            border-radius: 8px;
            object-fit: cover;
        }

        .admin-product-info {
            flex: 1;
        }

        .admin-product-actions {
            display: flex;
            gap: 0.5rem;
        }

        .icon-btn {
            width: 35px;
            height: 35px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .edit-btn {
            background: #4CAF50;
            color: white;
        }

        .delete-btn {
            background: #f44336;
            color: white;
        }

        .icon-btn:hover {
            transform: scale(1.1);
            opacity: 0.9;
        }

        /* Contact Section */
        .contact-section {
            padding: 5rem 2rem;
            background: var(--dark);
            color: white;
        }

        .contact-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }

        .contact-info h2 {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
        }

        .contact-details {
            margin-top: 2rem;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .contact-item i {
            font-size: 1.2rem;
            color: var(--primary);
            margin-top: 0.3rem;
        }

        .contact-item div h4 {
            margin-bottom: 0.3rem;
            color: var(--primary);
        }

        .contact-item div p {
            color: #ccc;
            line-height: 1.6;
        }

        .contact-form {
            background: rgba(255,255,255,0.05);
            padding: 2.5rem;
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }

        .contact-form h3 {
            margin-bottom: 1.5rem;
            font-size: 1.5rem;
        }

        /* Footer */
        footer {
            background: #1a1a1a;
            color: white;
            padding: 3rem 2rem 1rem;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 3rem;
            margin-bottom: 2rem;
        }

        .footer-brand .brand {
            color: var(--primary);
            margin-bottom: 1rem;
            display: inline-block;
        }

        .footer-brand p {
            color: #999;
            line-height: 1.8;
            margin-bottom: 1.5rem;
        }

        .social-links {
            display: flex;
            gap: 1rem;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }

        .footer-links h4 {
            margin-bottom: 1.5rem;
            color: var(--primary);
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: #999;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--primary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid #333;
            color: #666;
        }

        /* Cart Sidebar */
        .cart-sidebar {
            position: fixed;
            top: 0;
            right: -400px;
            width: 400px;
            height: 100%;
            background: white;
            box-shadow: -5px 0 30px rgba(0,0,0,0.1);
            z-index: 1500;
            transition: right 0.3s;
            display: flex;
            flex-direction: column;
        }

        .cart-sidebar.open {
            right: 0;
        }

        .cart-header {
            padding: 1.5rem;
            background: var(--primary);
            color: white;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 1.5rem;
        }

        .cart-item {
            display: flex;
            gap: 1rem;
            margin-bottom: 1.5rem;
            padding-bottom: 1.5rem;
            border-bottom: 1px solid #eee;
        }

        .cart-item img {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 8px;
        }

        .cart-item-details h4 {
            font-size: 0.95rem;
            margin-bottom: 0.3rem;
        }

        .cart-item-details p {
            color: var(--primary-dark);
            font-weight: 600;
        }

        .cart-footer {
            padding: 1.5rem;
            border-top: 1px solid #eee;
            background: var(--light);
        }

        .cart-total {
            display: flex;
            justify-content: space-between;
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        /* Responsive */
        @media (max-width: 968px) {
            .hero-container {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .hero-image {
                height: 400px;
                display: none;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .footer-content {
                grid-template-columns: 1fr 1fr;
            }

            .nav-links {
                display: none;
            }
        }

        @media (max-width: 600px) {
            .form-row {
                grid-template-columns: 1fr;
            }

            .cart-sidebar {
                width: 100%;
                right: -100%;
            }

            .footer-content {
                grid-template-columns: 1fr;
            }
        }

        /* Animations */
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .notification {
            position: fixed;
            top: 100px;
            right: 20px;
            background: var(--primary-dark);
            color: white;
            padding: 1rem 2rem;
            border-radius: 8px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
            z-index: 3000;
            transform: translateX(400px);
            transition: transform 0.3s;
        }

        .notification.show {
            transform: translateX(0);
        }

        /* Login Modal */
        .login-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 2500;
            justify-content: center;
            align-items: center;
        }

        .login-box {
            background: white;
            padding: 3rem;
            border-radius: 20px;
            width: 90%;
            max-width: 400px;
            text-align: center;
        }

        .login-box h2 {
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .login-box p {
            color: #666;
            margin-bottom: 2rem;
        }

        .login-input {
            width: 100%;
            padding: 1rem;
            margin-bottom: 1rem;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-family: 'Poppins', sans-serif;
        }

        .login-btn {
            width: 100%;
            padding: 1rem;
            background: var(--primary-dark);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .login-btn:hover {
            background: var(--primary);
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <a href="#" class="brand">ITHA SHOP</a>
            <ul class="nav-links">
                <li><a href="#home">Beranda</a></li>
                <li><a href="#products">Produk</a></li>
                <li><a href="#categories">Kategori</a></li>
                <li><a href="#contact">Kontak</a></li>
            </ul>
            <div class="nav-icons">
                <button onclick="toggleAdmin()" title="Admin Panel"><i class="fas fa-user-shield"></i></button>
                <button onclick="toggleCart()" title="Keranjang">
                    <i class="fas fa-shopping-bag"></i>
                    <span class="cart-count" id="cartCount">0</span>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-container">
            <div class="hero-content fade-in">
                <h1>Temukan Gaya <span>Elegan</span> Anda</h1>
                <p>Koleksi fashion wanita terkini dengan desain eksklusif. Dari pakaian kasual hingga formal, temukan penampilan sempurna untuk setiap momen spesial Anda.</p>
                <div>
                    <a href="#products" class="btn-primary">Belanja Sekarang</a>
                    <a href="#categories" class="btn-secondary">Lihat Koleksi</a>
                </div>
            </div>
            <div class="hero-image"></div>
        </div>
    </section>

    <!-- Categories -->
    <section class="categories" id="categories">
        <div class="section-title">
            <h2>Kategori Populer</h2>
            <p>Jelajahi koleksi kami berdasarkan kategori</p>
        </div>
        <div class="category-grid">
            <div class="category-card" onclick="filterProducts('dress')">
                <img src="https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=400&q=80" alt="Dresses">
                <div class="category-overlay">
                    <h3>Dress</h3>
                    <p>Elegant & Feminine</p>
                </div>
            </div>
            <div class="category-card" onclick="filterProducts('atasan')">
                <img src="https://images.unsplash.com/photo-1564257631407-4deb1f99d992?w=400&q=80" alt="Tops">
                <div class="category-overlay">
                    <h3>Atasan</h3>
                    <p>Stylish & Comfortable</p>
                </div>
            </div>
            <div class="category-card" onclick="filterProducts('bawahan')">
                <img src="https://images.unsplash.com/photo-1582418702059-97ebafb35d09?w=400&q=80" alt="Bottoms">
                <div class="category-overlay">
                    <h3>Bawahan</h3>
                    <p>Chic & Modern</p>
                </div>
            </div>
            <div class="category-card" onclick="filterProducts('aksesoris')">
                <img src="https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=400&q=80" alt="Accessories">
                <div class="category-overlay">
                    <h3>Aksesoris</h3>
                    <p>Complete Your Look</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products-section" id="products">
        <div class="products-container">
            <div class="section-title">
                <h2>Koleksi Terbaru</h2>
                <p>Temukan produk fashion pilihan kami</p>
            </div>
            
            <div class="filter-bar">
                <button class="filter-btn active" onclick="filterProducts('all')">Semua</button>
                <button class="filter-btn" onclick="filterProducts('dress')">Dress</button>
                <button class="filter-btn" onclick="filterProducts('atasan')">Atasan</button>
                <button class="filter-btn" onclick="filterProducts('bawahan')">Bawahan</button>
                <button class="filter-btn" onclick="filterProducts('aksesoris')">Aksesoris</button>
            </div>

            <div class="products-grid" id="productsGrid">
                <!-- Products will be rendered here -->
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact-section" id="contact">
        <div class="contact-container">
            <div class="contact-info">
                <h2>Hubungi Kami</h2>
                <p>Tim kami siap membantu Anda dengan pertanyaan atau bantuan apa pun. Jangan ragu untuk menghubungi kami melalui informasi di bawah ini.</p>
                
                <div class="contact-details">
                    <div class="contact-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <h4>Alamat Toko</h4>
                            <p>Jl. Fashion Avenue No. 123<br>Kecamatan Style, Kota Elegan<br>Indonesia 12345</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-phone"></i>
                        <div>
                            <h4>Nomor Telepon</h4>
                            <p>+62 812-3456-7890<br>+62 821-9876-5432</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-envelope"></i>
                        <div>
                            <h4>Email</h4>
                            <p>hello@ithashop.com<br>support@ithashop.com</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-clock"></i>
                        <div>
                            <h4>Jam Operasional</h4>
                            <p>Senin - Sabtu: 09:00 - 21:00<br>Minggu: 10:00 - 20:00</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="contact-form">
                <h3>Kirim Pesan</h3>
                <form onsubmit="handleContactSubmit(event)">
                    <div class="form-group">
                        <input type="text" placeholder="Nama Lengkap" required>
                    </div>
                    <div class="form-group">
                        <input type="email" placeholder="Email Address" required>
                    </div>
                    <div class="form-group">
                        <input type="text" placeholder="Subjek">
                    </div>
                    <div class="form-group">
                        <textarea rows="4" placeholder="Pesan Anda..." required></textarea>
                    </div>
                    <button type="submit" class="btn-primary" style="width: 100%;">Kirim Pesan</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-brand">
                <a href="#" class="brand">ITHA SHOP</a>
                <p>Destinasi fashion wanita terpercaya dengan koleksi eksklusif dan berkualitas. Kami berkomitmen memberikan pengalaman berbelanja terbaik.</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-pinterest"></i></a>
                </div>
            </div>
            <div class="footer-links">
                <h4>Tautan Cepat</h4>
                <ul>
                    <li><a href="#home">Beranda</a></li>
                    <li><a href="#products">Produk</a></li>
                    <li><a href="#categories">Kategori</a></li>
                    <li><a href="#contact">Kontak</a></li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Layanan</h4>
                <ul>
                    <li><a href="#">Cara Pemesanan</a></li>
                    <li><a href="#">Pengiriman</a></li>
                    <li><a href="#">Pengembalian</a></li>
                    <li><a href="#">FAQ</a></li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Legal</h4>
                <ul>
                    <li><a href="#">Kebijakan Privasi</a></li>
                    <li><a href="#">Syarat & Ketentuan</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 Itha Shop. All rights reserved.</p>
        </div>
    </footer>

    <!-- Cart Sidebar -->
    <div class="cart-sidebar" id="cartSidebar">
        <div class="cart-header">
            <h3>Keranjang Belanja</h3>
            <button onclick="toggleCart()" style="background: none; border: none; color: white; font-size: 1.5rem; cursor: pointer;">
                <i class="fas fa-times"></i>
            </button>
        </div>
        <div class="cart-items" id="cartItems">
            <!-- Cart items will be rendered here -->
        </div>
        <div class="cart-footer">
            <div class="cart-total">
                <span>Total:</span>
                <span id="cartTotal">Rp 0</span>
            </div>
            <button class="btn-primary" style="width: 100%;">Checkout</button>
        </div>
    </div>

    <!-- Admin Panel -->
    <div class="admin-panel" id="adminPanel">
        <div class="admin-container">
            <div class="admin-header">
                <h2><i class="fas fa-cog"></i> Admin Panel - Kelola Produk</h2>
                <button onclick="toggleAdmin()" style="background: none; border: none; color: white; font-size: 1.5rem; cursor: pointer;">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <div class="admin-content">
                <form id="productForm" onsubmit="handleProductSubmit(event)">
                    <input type="hidden" id="editId">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nama Produk</label>
                            <input type="text" id="prodName" required placeholder="Contoh: Midi Dress Floral">
                        </div>
                        <div class="form-group">
                            <label>Kategori</label>
                            <select id="prodCategory" required>
                                <option value="dress">Dress</option>
                                <option value="atasan">Atasan</option>
                                <option value="bawahan">Bawahan</option>
                                <option value="aksesoris">Aksesoris</option>
                            </select>
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Harga (Rp)</label>
                            <input type="number" id="prodPrice" required placeholder="299000">
                        </div>
                        <div class="form-group">
                            <label>Harga Coret (Opsional)</label>
                            <input type="number" id="prodOldPrice" placeholder="399000">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>URL Gambar</label>
                        <input type="url" id="prodImage" required placeholder="https://images.unsplash.com/...">
                    </div>
                    <div class="form-group">
                        <label>Deskripsi</label>
                        <textarea id="prodDesc" rows="3" placeholder="Deskripsi produk..."></textarea>
                    </div>
                    <div class="form-group">
                        <label>
                            <input type="checkbox" id="prodBadge"> Tandai sebagai Best Seller
                        </label>
                    </div>
                    <button type="submit" class="btn-primary" id="submitBtn">
                        <i class="fas fa-plus"></i> Tambah Produk
                    </button>
                    <button type="button" class="btn-secondary" onclick="resetForm()" style="margin-left: 1rem;">
                        Reset
                    </button>
                </form>

                <div class="admin-products">
                    <h3 style="margin-bottom: 1rem;">Daftar Produk</h3>
                    <div id="adminProductList">
                        <!-- Admin product list will be rendered here -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Login Modal -->
    <div class="login-modal" id="loginModal">
        <div class="login-box">
            <h2>Admin Login</h2>
            <p>Masukkan kredensial admin untuk melanjutkan</p>
            <input type="password" class="login-input" id="adminPass" placeholder="Password Admin" value="admin123">
            <button class="login-btn" onclick="checkLogin()">Masuk</button>
            <p style="margin-top: 1rem; font-size: 0.9rem; color: #999;">Default: admin123</p>
        </div>
    </div>

    <!-- Notification -->
    <div class="notification" id="notification">
        Produk berhasil ditambahkan!
    </div>

    <script>
        // Data Store
        let products = [
            {
                id: 1,
                name: "Midi Dress Floral Elegan",
                category: "dress",
                price: 459000,
                oldPrice: 599000,
                image: "https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=400&q=80",
                badge: true,
                desc: "Dress midi dengan motif floral yang elegan"
            },
            {
                id: 2,
                name: "Blouse Silk Premium",
                category: "atasan",
                price: 329000,
                oldPrice: null,
                image: "https://images.unsplash.com/photo-1564257631407-4deb1f99d992?w=400&q=80",
                badge: false,
                desc: "Blouse bahan silk premium yang nyaman"
            },
            {
                id: 3,
                name: "Celana Kulot Highwaist",
                category: "bawahan",
                price: 289000,
                oldPrice: 359000,
                image: "https://images.unsplash.com/photo-1582418702059-97ebafb35d09?w=400&q=80",
                badge: true,
                desc: "Celana kulot dengan potongan highwaist"
            },
            {
                id: 4,
                name: "Maxi Dress Bohemian",
                category: "dress",
                price: 529000,
                oldPrice: null,
                image: "https://images.unsplash.com/photo-1496747611176-843222e1e57c?w=400&q=80",
                badge: false,
                desc: "Maxi dress dengan gaya bohemian"
            },
            {
                id: 5,
                name: "Statement Necklace Gold",
                category: "aksesoris",
                price: 189000,
                oldPrice: 249000,
                image: "https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=400&q=80",
                badge: false,
                desc: "Kalung statement berwarna gold"
            },
            {
                id: 6,
                name: "Knit Sweater Oversized",
                category: "atasan",
                price: 379000,
                oldPrice: null,
                image: "https://images.unsplash.com/photo-1434389677669-e08b4cac3105?w=400&q=80",
                badge: true,
                desc: "Sweater rajut oversized yang cozy"
            }
        ];

        let cart = [];
        let isAdmin = false;

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            renderProducts();
            renderAdminProducts();
            updateCartCount();
        });

        // Render Products
        function renderProducts(filter = 'all') {
            const grid = document.getElementById('productsGrid');
            grid.innerHTML = '';
            
            const filtered = filter === 'all' ? products : products.filter(p => p.category === filter);
            
            filtered.forEach(product => {
                const card = createProductCard(product);
                grid.appendChild(card);
            });
        }

        function createProductCard(product) {
            const card = document.createElement('div');
            card.className = 'product-card fade-in';
            card.innerHTML = `
                ${product.badge ? '<span class="product-badge">BEST SELLER</span>' : ''}
                <div class="product-image">
                    <img src="${product.image}" alt="${product.name}" onerror="this.src='https://via.placeholder.com/300x400?text=No+Image'">
                    <div class="product-actions">
                        <button class="action-btn" onclick="addToCart(${product.id})" title="Tambah ke Keranjang">
                            <i class="fas fa-shopping-bag"></i>
                        </button>
                        <button class="action-btn" onclick="showNotification('Ditambahkan ke wishlist')" title="Wishlist">
                            <i class="fas fa-heart"></i>
                        </button>
                        <button class="action-btn" onclick="showNotification('Quick view')" title="Quick View">
                            <i class="fas fa-eye"></i>
                        </button>
                    </div>
                </div>
                <div class="product-info">
                    <div class="product-category">${product.category}</div>
                    <h3 class="product-name">${product.name}</h3>
                    <div class="product-price">
                        <span class="current-price">Rp ${formatPrice(product.price)}</span>
                        ${product.oldPrice ? `<span class="original-price">Rp ${formatPrice(product.oldPrice)}</span>` : ''}
                    </div>
                </div>
            `;
            return card;
        }

        // Filter Products
        function filterProducts(category) {
            // Update active button
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active');
                if(btn.textContent.toLowerCase().includes(category) || (category === 'all' && btn.textContent === 'Semua')) {
                    btn.classList.add('active');
                }
            });
            
            renderProducts(category);
            
            // Scroll to products
            document.getElementById('products').scrollIntoView({ behavior: 'smooth' });
        }

        // Cart Functions
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            const existingItem = cart.find(item => item.id === productId);
            
            if(existingItem) {
                existingItem.quantity++;
            } else {
                cart.push({ ...product, quantity: 1 });
            }
            
            updateCartCount();
            renderCart();
            showNotification(`${product.name} ditambahkan ke keranjang`);
        }

        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            updateCartCount();
            renderCart();
        }

        function updateCartCount() {
            const count = cart.reduce((sum, item) => sum + item.quantity, 0);
            document.getElementById('cartCount').textContent = count;
        }

        function renderCart() {
            const container = document.getElementById('cartItems');
            const totalEl = document.getElementById('cartTotal');
            
            if(cart.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: #999; padding: 2rem;">Keranjang kosong</p>';
                totalEl.textContent = 'Rp 0';
                return;
            }
            
            container.innerHTML = '';
            let total = 0;
            
            cart.forEach(item => {
                total += item.price * item.quantity;
                const itemEl = document.createElement('div');
                itemEl.className = 'cart-item';
                itemEl.innerHTML = `
                    <img src="${item.image}" alt="${item.name}">
                    <div class="cart-item-details">
                        <h4>${item.name}</h4>
                        <p>Rp ${formatPrice(item.price)} x ${item.quantity}</p>
                    </div>
                    <button onclick="removeFromCart(${item.id})" style="background: none; border: none; color: #f44336; cursor: pointer;">
                        <i class="fas fa-trash"></i>
                    </button>
                `;
                container.appendChild(itemEl);
            });
            
            totalEl.textContent = 'Rp ' + formatPrice(total);
        }

        function toggleCart() {
            const sidebar = document.getElementById('cartSidebar');
            sidebar.classList.toggle('open');
        }

        // Admin Functions
        function toggleAdmin() {
            if(!isAdmin) {
                document.getElementById('loginModal').style.display = 'flex';
            } else {
                const panel = document.getElementById('adminPanel');
                panel.style.display = panel.style.display === 'flex' ? 'none' : 'flex';
            }
        }

        function checkLogin() {
            const pass = document.getElementById('adminPass').value;
            if(pass === 'admin123') {
                isAdmin = true;
                document.getElementById('loginModal').style.display = 'none';
                document.getElementById('adminPanel').style.display = 'flex';
                showNotification('Login admin berhasil!');
            } else {
                alert('Password salah!');
            }
        }

        function handleProductSubmit(e) {
            e.preventDefault();
            
            const id = document.getElementById('editId').value;
            const productData = {
                name: document.getElementById('prodName').value,
                category: document.getElementById('prodCategory').value,
                price: parseInt(document.getElementById('prodPrice').value),
                oldPrice: document.getElementById('prodOldPrice').value ? parseInt(document.getElementById('prodOldPrice').value) : null,
                image: document.getElementById('prodImage').value,
                desc: document.getElementById('prodDesc').value,
                badge: document.getElementById('prodBadge').checked
            };
            
            if(id) {
                // Edit existing
                const index = products.findIndex(p => p.id == id);
                products[index] = { ...products[index], ...productData };
                showNotification('Produk berhasil diupdate!');
            } else {
                // Add new
                const newId = products.length > 0 ? Math.max(...products.map(p => p.id)) + 1 : 1;
                products.push({ id: newId, ...productData });
                showNotification('Produk berhasil ditambahkan!');
            }
            
            resetForm();
            renderProducts();
            renderAdminProducts();
        }

        function editProduct(id) {
            const product = products.find(p => p.id === id);
            document.getElementById('editId').value = product.id;
            document.getElementById('prodName').value = product.name;
            document.getElementById('prodCategory').value = product.category;
            document.getElementById('prodPrice').value = product.price;
            document.getElementById('prodOldPrice').value = product.oldPrice || '';
            document.getElementById('prodImage').value = product.image;
            document.getElementById('prodDesc').value = product.desc || '';
            document.getElementById('prodBadge').checked = product.badge;
            
            document.getElementById('submitBtn').innerHTML = '<i class="fas fa-save"></i> Update Produk';
            window.scrollTo(0, 0);
        }

        function deleteProduct(id) {
            if(confirm('Yakin ingin menghapus produk ini?')) {
                products = products.filter(p => p.id !== id);
                renderProducts();
                renderAdminProducts();
                showNotification('Produk berhasil dihapus!');
            }
        }

        function resetForm() {
            document.getElementById('productForm').reset();
            document.getElementById('editId').value = '';
            document.getElementById('submitBtn').innerHTML = '<i class="fas fa-plus"></i> Tambah Produk';
        }

        function renderAdminProducts() {
            const container = document.getElementById('adminProductList');
            container.innerHTML = '';
            
            products.forEach(product => {
                const item = document.createElement('div');
                item.className = 'admin-product-item';
                item.innerHTML = `
                    <img src="${product.image}" alt="${product.name}" class="admin-product-img" onerror="this.src='https://via.placeholder.com/60?text=No+Image'">
                    <div class="admin-product-info">
                        <h4>${product.name}</h4>
                        <p style="font-size: 0.9rem; color: #666;">${product.category} | Rp ${formatPrice(product.price)}</p>
                    </div>
                    <div class="admin-product-actions">
                        <button class="icon-btn edit-btn" onclick="editProduct(${product.id})" title="Edit">
                            <i class="fas fa-edit"></i>
                        </button>
                        <button class="icon-btn delete-btn" onclick="deleteProduct(${product.id})" title="Hapus">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                container.appendChild(item);
            });
        }

        // Utilities
        function formatPrice(price) {
            return price.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ".");
        }

        function showNotification(message) {
            const notif = document.getElementById('notification');
            notif.textContent = message;
            notif.classList.add('show');
            setTimeout(() => {
                notif.classList.remove('show');
            }, 3000);
        }

        function handleContactSubmit(e) {
            e.preventDefault();
            showNotification('Pesan berhasil dikirim! Kami akan segera menghubungi Anda.');
            e.target.reset();
        }

        // Close modals on outside click
        window.onclick = function(event) {
            const loginModal = document.getElementById('loginModal');
            const adminPanel = document.getElementById('adminPanel');
            
            if(event.target === loginModal) {
                loginModal.style.display = 'none';
            }
        }
    </script>
</body>
</html>
# Itha-shop.github.ai
