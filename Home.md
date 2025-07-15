<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wizora.pk - Premium Electronics Store</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Roboto:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #e63946;
            --dark: #121212;
            --darker: #0a0a0a;
            --medium: #1e1e1e;
            --light: #f8f9fa;
            --gray: #8d99ae;
            --transition: all 0.3s ease;
            --shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--dark);
            color: var(--light);
            line-height: 1.6;
            overflow-x: hidden;
        }/* ...existing code... */

        h1, h2, h3, h4, h5, h6 {
            font-family: 'Roboto', sans-serif;
            font-weight: 600;
            color: var(--light);
        }
/* ...existing code... */

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .btn {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 12px 30px;
            border-radius: 4px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            border: none;
            cursor: pointer;
            transition: var(--transition);
            font-size: 14px;
        }

        .btn:hover {
            background: #c1121f;
            transform: translateY(-3px);
            box-shadow: var(--shadow);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
            position: relative;
        }

        .section-title h2 {
            font-size: 2.5rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            display: inline-block;
            padding-bottom: 15px;
        }

        .section-title h2:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--primary);
            border-radius: 2px;
        }

        /* Header Styles */
        header {
            background-color: rgba(10, 10, 10, 0.95);
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            box-shadow: var(--shadow);
            padding: 15px 0;
            backdrop-filter: blur(5px);
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
        }

        .logo h1 {
            font-size: 1.8rem;
            background: linear-gradient(to right, #ffffff, var(--primary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--primary);
        }

        .nav-links {
            display: flex;
        }

        .nav-links li {
            margin: 0 15px;
        }

        .nav-links a {
            font-size: 16px;
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a:after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: var(--transition);
        }

        .nav-links a:hover:after {
            width: 100%;
        }

        .nav-icons {
            display: flex;
            align-items: center;
        }

        .nav-icons div {
            margin-left: 20px;
            font-size: 1.2rem;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
        }

        .nav-icons div:hover {
            color: var(--primary);
        }

        .nav-icons .cart-icon span {
            position: absolute;
            top: -10px;
            right: -10px;
            background: var(--primary);
            color: white;
            font-size: 12px;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
        }

        .search-box {
            display: flex;
            align-items: center;
            background: var(--medium);
            border-radius: 30px;
            padding: 8px 15px;
            width: 300px;
        }

        .search-box input {
            background: transparent;
            border: none;
            outline: none;
            color: white;
            padding: 5px 10px;
            width: 100%;
            font-size: 14px;
        }

        .search-box i {
            color: var(--gray);
        }

        .hamburger {
            display: none;
            cursor: pointer;
            font-size: 1.5rem;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1518770660439-4636190af475?ixlib=rb-4.0.3') no-repeat center center/cover;
            display: flex;
            align-items: center;
            text-align: center;
            padding-top: 80px;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 20px;
            letter-spacing: 2px;
            line-height: 1.2;
            text-transform: uppercase;
        }

        .hero-content h1 span {
            color: var(--primary);
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            color: var(--gray);
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Categories Section */
        .categories {
            padding: 100px 0;
            background-color: var(--darker);
        }

        .category-filter {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }

        .filter-btn {
            background: var(--medium);
            border: none;
            color: var(--light);
            padding: 8px 20px;
            margin: 5px;
            border-radius: 30px;
            cursor: pointer;
            transition: var(--transition);
            font-size: 14px;
        }

        .filter-btn:hover, .filter-btn.active {
            background: var(--primary);
        }

        .category-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 25px;
        }

        .category-card {
            background: var(--medium);
            border-radius: 10px;
            overflow: hidden;
            transition: var(--transition);
            text-align: center;
            padding: 25px 15px;
            cursor: pointer;
        }

        .category-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow);
            background: #252525;
        }

        .category-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: var(--primary);
        }

        .category-card h3 {
            font-size: 1.1rem;
            font-weight: 500;
        }

        /* Products Section */
        .products {
            padding: 100px 0;
            background-color: var(--dark);
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 30px;
        }

        .product-card {
            background: var(--medium);
            border-radius: 10px;
            overflow: hidden;
            transition: var(--transition);
            position: relative;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow);
        }

        .product-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--primary);
            color: white;
            padding: 5px 10px;
            border-radius: 4px;
            font-size: 12px;
            font-weight: bold;
            z-index: 2;
        }

        .product-image {
            height: 200px;
            width: 100%;
            overflow: hidden;
            position: relative;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .product-card:hover .product-image img {
            transform: scale(1.1);
        }

        .product-thumbnails {
            display: flex;
            justify-content: center;
            padding: 10px;
            background: rgba(0, 0, 0, 0.4);
            position: absolute;
            bottom: 0;
            width: 100%;
            opacity: 0;
            transition: var(--transition);
        }

        .product-card:hover .product-thumbnails {
            opacity: 1;
        }

        .thumb {
            width: 40px;
            height: 40px;
            margin: 0 5px;
            border-radius: 4px;
            overflow: hidden;
            border: 2px solid transparent;
            cursor: pointer;
        }

        .thumb:hover, .thumb.active {
            border-color: var(--primary);
        }

        .thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-info {
            padding: 20px;
        }

        .product-info h3 {
            font-size: 1.2rem;
            margin-bottom: 10px;
            font-weight: 500;
        }

        .product-info .price {
            color: var(--primary);
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 15px;
            display: block;
        }

        .product-info .old-price {
            text-decoration: line-through;
            color: var(--gray);
            font-size: 0.9rem;
            margin-left: 10px;
        }

        .product-info .btn {
            width: 100%;
            text-align: center;
        }

        /* About Section */
        .about {
            padding: 100px 0;
            background: linear-gradient(to bottom, var(--darker), var(--dark));
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-text h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .about-text p {
            margin-bottom: 20px;
            color: var(--gray);
        }

        .about-image {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            position: relative;
        }

        .about-image img {
            width: 100%;
            display: block;
            transition: var(--transition);
        }

        .about-image:hover img {
            transform: scale(1.05);
        }

        /* Contact Section */
        .contact {
            padding: 100px 0;
            background-color: var(--darker);
        }

        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
        }

        .contact-form {
            background: var(--medium);
            padding: 40px;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            background: var(--dark);
            border: 1px solid #333;
            border-radius: 4px;
            color: white;
            font-family: 'Poppins', sans-serif;
            font-size: 16px;
            transition: var(--transition);
        }

        .form-group input:focus,
        .form-group textarea:focus {
            border-color: var(--primary);
            outline: none;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
        }

        .contact-info p {
            margin-bottom: 20px;
            color: var(--gray);
        }

        .contact-methods {
            margin-top: 30px;
        }

        .contact-method {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
        }

        .contact-method i {
            font-size: 1.5rem;
            color: var(--primary);
            margin-right: 15px;
            width: 40px;
        }

        /* Cart Section */
        .cart {
            padding: 100px 0;
            background-color: var(--dark);
        }

        .cart-container {
            max-width: 1000px;
            margin: 0 auto;
        }

        .cart-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 30px;
            background: var(--medium);
            border-radius: 10px;
            overflow: hidden;
        }

        .cart-table th {
            background: var(--darker);
            padding: 15px;
            text-align: left;
            font-weight: 600;
        }

        .cart-table td {
            padding: 15px;
            border-bottom: 1px solid #333;
        }

        .cart-table tr:last-child td {
            border-bottom: none;
        }

        .cart-item {
            display: flex;
            align-items: center;
        }

        .cart-item img {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 4px;
            margin-right: 15px;
        }

        .quantity {
            display: flex;
            align-items: center;
        }

        .quantity-btn {
            width: 30px;
            height: 30px;
            background: var(--dark);
            border: none;
            color: white;
            font-size: 1rem;
            cursor: pointer;
            border-radius: 4px;
            transition: var(--transition);
        }

        .quantity-btn:hover {
            background: var(--primary);
        }

        .quantity-input {
            width: 50px;
            height: 30px;
            text-align: center;
            margin: 0 10px;
            background: var(--dark);
            border: 1px solid #333;
            color: white;
            border-radius: 4px;
        }

        .remove-btn {
            color: #ff6b6b;
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1.2rem;
            transition: var(--transition);
        }

        .remove-btn:hover {
            color: #ff0000;
        }

        .cart-total {
            display: flex;
            justify-content: flex-end;
            margin-bottom: 30px;
        }

        .total-box {
            background: var(--medium);
            padding: 25px;
            border-radius: 10px;
            width: 300px;
        }

        .total-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 1px solid #333;
        }

        .total-row:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
            font-weight: 700;
            font-size: 1.2rem;
        }

        .checkout-btn {
            width: 100%;
            text-align: center;
        }

        /* Payment Methods */
        .payment-methods {
            padding: 80px 0;
            background-color: var(--darker);
        }

        .payment-logos {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 40px;
            margin-top: 40px;
        }

        .payment-logo {
            background: var(--medium);
            width: 120px;
            height: 80px;
            border-radius: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: var(--transition);
        }

        .payment-logo:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow);
        }

        .payment-logo i {
            font-size: 3rem;
            color: var(--primary);
        }

        .payment-logo img {
            max-width: 80%;
            max-height: 70%;
        }

        /* Footer */
        footer {
            background: var(--darker);
            padding: 70px 0 0;
            border-top: 1px solid #252525;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
            margin-bottom: 50px;
        }

        .footer-col h4 {
            font-size: 1.2rem;
            margin-bottom: 25px;
            position: relative;
            padding-bottom: 10px;
        }

        .footer-col h4:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 2px;
            background: var(--primary);
        }

        .footer-col ul li {
            margin-bottom: 12px;
        }

        .footer-col ul li a {
            color: var(--gray);
            transition: var(--transition);
        }

        .footer-col ul li a:hover {
            color: var(--primary);
            padding-left: 5px;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: var(--medium);
            border-radius: 50%;
            transition: var(--transition);
        }

        .social-links a:hover {
            background: var(--primary);
            transform: translateY(-5px);
        }

        .copyright {
            text-align: center;
            padding: 25px 0;
            border-top: 1px solid #252525;
            color: var(--gray);
            font-size: 14px;
        }

        /* Modal Styles */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            opacity: 0;
            visibility: hidden;
            transition: var(--transition);
        }

        .modal.active {
            opacity: 1;
            visibility: visible;
        }

        .modal-content {
            background: var(--darker);
            width: 90%;
            max-width: 500px;
            border-radius: 10px;
            padding: 40px;
            position: relative;
            transform: translateY(-50px);
            transition: var(--transition);
            box-shadow: var(--shadow);
        }

        .modal.active .modal-content {
            transform: translateY(0);
        }

        .close-modal {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 1.5rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .close-modal:hover {
            color: var(--primary);
        }

        .modal-title {
            text-align: center;
            margin-bottom: 30px;
            font-size: 1.8rem;
        }

        .form-footer {
            text-align: center;
            margin-top: 20px;
            font-size: 14px;
        }

        .form-footer a {
            color: var(--primary);
            font-weight: 600;
        }

        /* Responsive Styles */
        @media (max-width: 992px) {
            .about-content,
            .contact-container,
            .footer-content {
                grid-template-columns: 1fr;
            }
            
            .about-image {
                order: -1;
            }
            
            .footer-content {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .hero-content h1 {
                font-size: 3rem;
            }
            
            .category-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                top: 80px;
                left: -100%;
                flex-direction: column;
                background: var(--darker);
                width: 100%;
                text-align: center;
                transition: var(--transition);
                padding: 20px 0;
                box-shadow: var(--shadow);
            }
            
            .nav-links.active {
                left: 0;
            }
            
            .nav-links li {
                margin: 15px 0;
            }
            
            .hamburger {
                display: block;
            }
            
            .search-box {
                width: 200px;
            }
            
            .hero-content h1 {
                font-size: 2.5rem;
            }
            
            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            }
        }

        @media (max-width: 576px) {
            .search-box {
                display: none;
            }
            
            .hero {
                padding-top: 60px;
            }
            
            .hero-content h1 {
                font-size: 2rem;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
            }
            
            .cart-table {
                display: block;
                overflow-x: auto;
            }
            
            .payment-logos {
                gap: 20px;
            }
            
            .payment-logo {
                width: 100px;
                height: 70px;
            }
        }

    </style>
</head>
<body>
    <a href="file:///D:/New%20folder%20(5)/wizora.html" target="_blank">Open Wizora</a>

    <!-- Header & Navigation -->
    <header>
        <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <h1>WIZORA<span>.pk</span></h1>
                </div>
                
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#categories">Categories</a></li>
                    <li><a href="#products">Products</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
                
                <div class="search-box">
                    <i class="fas fa-search"></i>
                    <input type="text" placeholder="Search products...">
                </div>
                
                <div class="nav-icons">
                    <div class="user-icon" id="loginBtn">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="cart-icon" id="cartIcon">
                        <i class="fas fa-shopping-cart"></i>
                        <span id="cartCount">0</span>
                    </div>
                </div>
                
                <div class="hamburger" id="hamburger">
                    <i class="fas fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h1>Experience the <span>Future</span> of Technology</h1>
                <p>Discover the latest electronics with premium quality and unbeatable prices. Elevate your digital lifestyle with Wizora.pk</p>
                <a href="#products" class="btn">Shop Now</a>
            </div>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="categories" id="categories">
        <div class="container">
            <div class="section-title">
                <h2>Product Categories</h2>
            </div>
            
            <div class="category-filter">
                <button class="filter-btn active">All</button>
                <button class="filter-btn">Computers</button>
                <button class="filter-btn">Mobile</button>
                <button class="filter-btn">Audio</button>
                <button class="filter-btn">Gaming</button>
                <button class="filter-btn">Wearables</button>
            </div>
            
            <div class="category-grid">
                <!-- 25+ categories will be generated by JS -->
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <div class="container">
            <div class="section-title">
                <h2>Featured Products</h2>
            </div>
            
            <div class="product-grid">
                <!-- Products will be generated by JS -->
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>About Wizora.pk</h2>
                    <p>Wizora.pk is Pakistan's premier destination for cutting-edge electronics and technology products. Founded in 2018, we've grown to become the trusted choice for tech enthusiasts across the country.</p>
                    <p>Our mission is to provide the latest technology at competitive prices while delivering exceptional customer service. With over 50,000 satisfied customers, we take pride in being at the forefront of Pakistan's digital revolution.</p>
                    <p>We source products directly from manufacturers to ensure authenticity and the best possible prices. Our team of tech experts carefully tests each product to guarantee quality and performance.</p>
                    <a href="#contact" class="btn btn-outline">Contact Us</a>
                </div>
                
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1550009158-9ebf69173e03?ixlib=rb-4.0.3" alt="Wizora Store">
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>Contact Us</h2>
            </div>
            
            <div class="contact-container">
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Full Name</label>
                            <input type="text" id="name" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="message">Your Message</label>
                            <textarea id="message" rows="5" required></textarea>
                        </div>
                        
                        <button type="submit" class="btn">Send Message</button>
                    </form>
                </div>
                
                <div class="contact-info">
                    <h3>Get In Touch</h3>
                    <p>Have questions about our products or services? Our support team is ready to help you 24/7.</p>
                    
                    <div class="contact-methods">
                        <div class="contact-method">
                            <i class="fas fa-map-marker-alt"></i>
                            <div>
                                <h4>Our Location</h4>
                                <p>Tech Hub Plaza, Main Boulevard, Gulberg, Lahore</p>
                            </div>
                        </div>
                        
                        <div class="contact-method">
                            <i class="fas fa-phone-alt"></i>
                            <div>
                                <h4>Phone Number</h4>
                                <p>03272591778</p>
                            </div>
                        </div>
                        
                        <div class="contact-method">
                            <i class="fas fa-envelope"></i>
                            <div>
                                <h4>Email Address</h4>
                                <p>support@wizora.pk</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Shopping Cart Page -->
    <section class="cart" id="cart">
        <div class="container">
            <div class="cart-container">
                <div class="section-title">
                    <h2>Your Shopping Cart</h2>
                </div>
                
                <table class="cart-table">
                    <thead>
                        <tr>
                            <th>Product</th>
                            <th>Price</th>
                            <th>Quantity</th>
                            <th>Total</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="cartItems">
                        <!-- Cart items will be populated by JS -->
                    </tbody>
                </table>
                
                <div class="cart-total">
                    <div class="total-box">
                        <div class="total-row">
                            <span>Subtotal:</span>
                            <span id="subtotal">Rs 0</span>
                        </div>
                        <div class="total-row">
                            <span>Shipping:</span>
                            <span>Rs 250</span>
                        </div>
                        <div class="total-row">
                            <span>Total:</span>
                            <span id="total">Rs 250</span>
                        </div>
                    </div>
                </div>
                
                <div class="checkout-btn">
                    <button class="btn">Proceed to Checkout</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Payment Methods -->
    <section class="payment-methods">
        <div class="container">
            <div class="section-title">
                <h2>Payment Methods</h2>
            </div>
            
            <div class="payment-logos">
                <div class="payment-logo">
                    <i class="fab fa-cc-visa"></i>
                </div>
                <div class="payment-logo">
                    <i class="fab fa-cc-mastercard"></i>
                </div>
                <div class="payment-logo"> 
                    <img src="https://upload.wikimedia.org/wikipedia/commons/0/06/JazzCash_Logo.png" alt="JazzCash">
                </div>
                <div class="payment-logo">
                    <img src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Easypaisa_logo.png" alt="Easypaisa">
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-col">
                    <h4>WIZORA.pk</h4>
                    <p>Pakistan's leading electronics store offering premium products at competitive prices with exceptional customer service.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div class="footer-col">
                    <h4>Quick Links</h4>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#categories">Categories</a></li>
                        <li><a href="#products">Products</a></li>
                        <li><a href="#about">About Us</a></li>
                        <li><a href="#contact">Contact Us</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h4>Customer Service</h4>
                    <ul>
                        <li><a href="#">FAQs</a></li>
                        <li><a href="#">Shipping Policy</a></li>
                        <li><a href="#">Return Policy</a></li>
                        <li><a href="#">Warranty</a></li>
                        <li><a href="#">Track Order</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h4>Newsletter</h4>
                    <p>Subscribe to get special offers, free giveaways, and new product announcements.</p>
                    <div class="form-group">
                        <input type="email" placeholder="Enter your email">
                    </div>
                    <button class="btn">Subscribe</button>
                </div>
            </div>
        </div>
        
        <div class="copyright">
            <div class="container">
                <p>&copy; 2023 WIZORA.pk - All Rights Reserved</p>
            </div>
        </div>
    </footer>

    <!-- Login Modal -->
    <div class="modal" id="loginModal">
        <div class="modal-content">
            <span class="close-modal" id="closeLogin">&times;</span>
            <h3 class="modal-title">Login to Your Account</h3>
            <form id="loginForm">
                <div class="form-group">
                    <label for="loginEmail">Email Address</label>
                    <input type="email" id="loginEmail" required>
                </div>
                
                <div class="form-group">
                    <label for="loginPassword">Password</label>
                    <input type="password" id="loginPassword" required>
                </div>
                
                <button type="submit" class="btn">Login</button>
                
                <div class="form-footer">
                    <p>Don't have an account? <a href="#" id="showSignup">Sign Up</a></p>
                </div>
            </form>
        </div>
    </div>

    <!-- Signup Modal -->
    <div class="modal" id="signupModal">
        <div class="modal-content">
            <span class="close-modal" id="closeSignup">&times;</span>
            <h3 class="modal-title">Create New Account</h3>
            <form id="signupForm">
                <div class="form-group">
                    <label for="signupName">Full Name</label>
                    <input type="text" id="signupName" required>
                </div>
                
                <div class="form-group">
                    <label for="signupEmail">Email Address</label>
                    <input type="email" id="signupEmail" required>
                </div>
                
                <div class="form-group">
                    <label for="signupPassword">Password</label>
                    <input type="password" id="signupPassword" required>
                </div>
                
                <div class="form-group">
                    <label for="signupConfirm">Confirm Password</label>
                    <input type="password" id="signupConfirm" required>
                </div>
                
                <button type="submit" class="btn">Sign Up</button>
                
                <div class="form-footer">
                    <p>Already have an account? <a href="#" id="showLogin">Login</a></p>
                </div>
            </form>
        </div>
    </div>

    <script>
        // DOM Elements
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.querySelector('.nav-links');
        const loginBtn = document.getElementById('loginBtn');
        const signupBtn = document.getElementById('signupBtn');
        const loginModal = document.getElementById('loginModal');
        const signupModal = document.getElementById('signupModal');
        const closeLogin = document.getElementById('closeLogin');
        const closeSignup = document.getElementById('closeSignup');
        const showSignup = document.getElementById('showSignup');
        const showLogin = document.getElementById('showLogin');
        const cartIcon = document.getElementById('cartIcon');
        const cartCount = document.getElementById('cartCount');
        const cartItems = document.getElementById('cartItems');
        const subtotalEl = document.getElementById('subtotal');
        const totalEl = document.getElementById('total');
        const categoryGrid = document.querySelector('.category-grid');
        const productGrid = document.querySelector('.product-grid');
        const contactForm = document.getElementById('contactForm');
        const loginForm = document.getElementById('loginForm');
        const signupForm = document.getElementById('signupForm');

        // Categories Data
        const categories = [
            { name: "Laptops", icon: "laptop" },
            { name: "Smartphones", icon: "mobile-alt" },
            { name: "Tablets", icon: "tablet-alt" },
            { name: "Headphones", icon: "headphones" },
            { name: "Speakers", icon: "music" },
            { name: "Monitors", icon: "tv" },
            { name: "Keyboards", icon: "keyboard" },
            { name: "Mouse", icon: "mouse" },
            { name: "GPUs", icon: "microchip" },
            { name: "CPUs", icon: "microchip" },
            { name: "RAM", icon: "memory" },
            { name: "SSD", icon: "hdd" },
            { name: "Power Supply", icon: "plug" },
            { name: "Motherboards", icon: "microchip" },
            { name: "Cooling", icon: "wind" },
            { name: "Smart Watches", icon: "clock" },
            { name: "Fitness Trackers", icon: "running" },
            { name: "Gaming Consoles", icon: "gamepad" },
            { name: "VR Headsets", icon: "vr-cardboard" },
            { name: "Cameras", icon: "camera" },
            { name: "Drones", icon: "helicopter" },
            { name: "Routers", icon: "wifi" },
            { name: "Printers", icon: "print" },
            { name: "External Storage", icon: "hdd" },
            { name: "Cables & Adapters", icon: "plug" },
            { name: "Chargers", icon: "battery-full" },
            { name: "Smart Home", icon: "home" }
        ];

        // Products Data
        const products = [
            {
                id: 1,
                name: "Wireless Headphones Pro",
                price: 12999,
                category: "Headphones",
                images: [
                    "https://images.unsplash.com/photo-1505740420928-5e560c06d30e",
                    "https://images.unsplash.com/photo-1546435770-a3e426bf472b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b"
                ]
            },
            {
                id: 2,
                name: "Gaming Mouse X7",
                price: 7499,
                category: "Mouse",
                images: [
                    "https://images.unsplash.com/photo-1527864550417-7fd91fc51a46",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7"
                ]
            },
            {
                id: 3,
                name: "Mechanical Keyboard RGB",
                price: 15999,
                category: "Keyboards",
                images: [
                    "https://images.unsplash.com/photo-1587829741301-dc798b83add3",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef"
                ]
            },
            {
                id: 4,
                name: "27\" 4K Gaming Monitor",
                price: 89999,
                category: "Monitors",
                images: [
                    "https://images.unsplash.com/photo-1546435770-a3e426bf472b",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45"
                ]
            },
            {
                id: 5,
                name: "RTX 4080 Graphics Card",
                price: 259999,
                category: "GPUs",
                images: [
                    "https://images.unsplash.com/photo-1593508512255-86ab42a8e620",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79"
                ]
            },
            {
                id: 6,
                name: "Intel Core i9 Processor",
                price: 129999,
                category: "CPUs",
                images: [
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea"
                ]
            },
            {
                id: 7,
                name: "32GB DDR5 RAM",
                price: 34999,
                category: "RAM",
                images: [
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8"
                ]
            },
          
            {
                id: 9,
                name: "850W Power Supply",
                price: 21999,
                category: "Power Supply",
                images: [
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7"
                ]
            },
            {
                id: 10,
                name: "Gaming Laptop Pro",
                price: 249999,
                category: "Laptops",
                images: [
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6"
                ]
            },
            {
                id: 11,
                name: "Premium Tablet Max",
                price: 89999,
                category: "Tablets",
                images: [
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166"
                ]
            },
            {
                id: 12,
                name: "Smart Watch Series 5",
                price: 34999,
                category: "Smart Watches",
                images: [
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30"
                ]
            },
            {
                id: 1,
                name: "Wireless Headphones Pro",
                price: 12999,
                category: "Headphones",
                images: [
                    "https://images.unsplash.com/photo-1505740420928-5e560c06d30e",
                    "https://images.unsplash.com/photo-1546435770-a3e426bf472b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b"
                ]
            },
            {
                id: 2,
                name: "Gaming Mouse X7",
                price: 7499,
                category: "Mouse",
                images: [
                    "https://images.unsplash.com/photo-1527864550417-7fd91fc51a46",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7"
                ]
            },
            {
                id: 3,
                name: "Mechanical Keyboard RGB",
                price: 15999,
                category: "Keyboards",
                images: [
                    "https://images.unsplash.com/photo-1587829741301-dc798b83add3",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef"
                ]
            },
            {
                id: 4,
                name: "27\" 4K Gaming Monitor",
                price: 89999,
                category: "Monitors",
                images: [
                    "https://images.unsplash.com/photo-1546435770-a3e426bf472b",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45"
                ]
            },
            {
                id: 5,
                name: "RTX 4080 Graphics Card",
                price: 259999,
                category: "GPUs",
                images: [
                    "https://images.unsplash.com/photo-1593508512255-86ab42a8e620",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79"
                ]
            },
            {
                id: 6,
                name: "Intel Core i9 Processor",
                price: 129999,
                category: "CPUs",
                images: [
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea"
                ]
            },
            {
                id: 7,
                name: "32GB DDR5 RAM",
                price: 34999,
                category: "RAM",
                images: [
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8"
                ]
            },
            
            {
                id: 10,
                name: "Gaming Laptop Pro",
                price: 249999,
                category: "Laptops",
                images: [
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6",
                    "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6"
                ]
            },
            {
                id: 11,
                name: "Premium Tablet Max",
                price: 89999,
                category: "Tablets",
                images: [
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166"
                ]
            },
            {
                id: 12,
                name: "Smart Watch Series 5",
                price: 34999,
                category: "Smart Watches",
                images: [
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30"
                ]
            },
            {
                id: 9,
                name: "850W Power Supply",
                price: 21999,
                category: "Power Supply",
                images: [
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7"
                ]
            },
            {
                id: 11,
                name: "Premium Tablet Max",
                price: 89999,
                category: "Tablets",
                images: [
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166"
                ]
            },
            {
                id: 12,
                name: "Smart Watch Series 5",
                price: 34999,
                category: "Smart Watches",
                images: [
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30"
                ]
            },
              {
                id: 1,
                name: "Wireless Headphones Pro",
                price: 12999,
                category: "Headphones",
                images: [
                    "https://images.unsplash.com/photo-1505740420928-5e560c06d30e",
                    "https://images.unsplash.com/photo-1546435770-a3e426bf472b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b",
                    "https://images.unsplash.com/photo-1572536147248-ac59a8abfa4b"
                ]
            },
            {
                id: 2,
                name: "Gaming Mouse X7",
                price: 7499,
                category: "Mouse",
                images: [
                    "https://images.unsplash.com/photo-1527864550417-7fd91fc51a46",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7"
                ]
            },
            {
                id: 3,
                name: "Mechanical Keyboard RGB",
                price: 15999,
                category: "Keyboards",
                images: [
                    "https://images.unsplash.com/photo-1587829741301-dc798b83add3",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef",
                    "https://images.unsplash.com/photo-1618384887929-16ec33fab9ef"
                ]
            },
            {
                id: 4,
                name: "27\" 4K Gaming Monitor",
                price: 89999,
                category: "Monitors",
                images: [
                    "https://images.unsplash.com/photo-1546435770-a3e426bf472b",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45",
                    "https://images.unsplash.com/photo-1593642632823-8f785ba67e45"
                ]
            },
            {
                id: 5,
                name: "RTX 4080 Graphics Card",
                price: 259999,
                category: "GPUs",
                images: [
                    "https://images.unsplash.com/photo-1593508512255-86ab42a8e620",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79",
                    "https://images.unsplash.com/photo-1626218174358-7769486c4b79"
                ]
            },
            {
                id: 6,
                name: "Intel Core i9 Processor",
                price: 129999,
                category: "CPUs",
                images: [
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea",
                    "https://images.unsplash.com/photo-1591799264318-7e6ef8ddb7ea"
                ]
            },
            {
                id: 7,
                name: "32GB DDR5 RAM",
                price: 34999,
                category: "RAM",
                images: [
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8",
                    "https://images.unsplash.com/photo-1591370874773-6702e8f12fd8"
                ]
            },
            {
                id: 9,
                name: "850W Power Supply",
                price: 21999,
                category: "Power Supply",
                images: [
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7",
                    "https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7"
                ]
            },
            {
                id: 11,
                name: "Premium Tablet Max",
                price: 89999,
                category: "Tablets",
                images: [
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166",
                    "https://images.unsplash.com/photo-1547658719-da2b51169166"
                ]
            },
            {
                id: 12,
                name: "Smart Watch Series 5",
                price: 34999,
                category: "Smart Watches",
                images: [
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30",
                    "https://images.unsplash.com/photo-1523275335684-37898b6baf30"
                ]
            }
        ];
        // Cart array
        let cart = [];

        // Initialize the page
        document.addEventListener('DOMContentLoaded', () => {
            renderCategories();
            renderProducts();
            updateCartCount();
            setupEventListeners();
        });

        // Render categories
        function renderCategories() {
            categoryGrid.innerHTML = '';
            categories.slice(0, 25).forEach(category => {
                const categoryCard = document.createElement('div');
                categoryCard.className = 'category-card';
                categoryCard.innerHTML = `
                    <div class="category-icon">
                        <i class="fas fa-${category.icon}"></i>
                    </div>
                    <h3>${category.name}</h3>
                `;
                categoryGrid.appendChild(categoryCard);
            });
        }

        // Render products
        function renderProducts() {
            productGrid.innerHTML = '';
            products.forEach(product => {
                const productCard = document.createElement('div');
                productCard.className = 'product-card';
                productCard.innerHTML = `
                    <div class="product-badge">New</div>
                    <div class="product-image">
                        <img src="${product.images[0]}?auto=format&fit=crop&w=500&h=500&q=80" alt="${product.name}">
                        <div class="product-thumbnails">
                            ${product.images.slice(0, 5).map((img, index) => `
                                <div class="thumb ${index === 0 ? 'active' : ''}" data-index="${index}">
                                    <img src="${img}?auto=format&fit=crop&w=100&h=100&q=80" alt="Thumbnail">
                                </div>
                            `).join('')}
                        </div>
                    </div>
                    <div class="product-info">
                        <h3>${product.name}</h3>
                        <span class="price">Rs ${product.price.toLocaleString()}</span>
                        <button class="btn add-to-cart" data-id="${product.id}">Add to Cart</button>
                    </div>
                `;
                productGrid.appendChild(productCard);
            });
        }

        // Setup event listeners
        function setupEventListeners() {
            // Mobile menu toggle
            hamburger.addEventListener('click', () => {
                navLinks.classList.toggle('active');
            });

            // Login/Signup modals
            loginBtn.addEventListener('click', () => {
                loginModal.classList.add('active');
            });

            closeLogin.addEventListener('click', () => {
                loginModal.classList.remove('active');
            });

            closeSignup.addEventListener('click', () => {
                signupModal.classList.remove('active');
            });

            showSignup.addEventListener('click', (e) => {
                e.preventDefault();
                loginModal.classList.remove('active');
                signupModal.classList.add('active');
            });

            showLogin.addEventListener('click', (e) => {
                e.preventDefault();
                signupModal.classList.remove('active');
                loginModal.classList.add('active');
            });

            // Cart icon
            cartIcon.addEventListener('click', () => {
                document.getElementById('cart').scrollIntoView({ behavior: 'smooth' });
            });

            // Add to cart buttons
            document.addEventListener('click', (e) => {
                if (e.target.classList.contains('add-to-cart')) {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    addToCart(productId);
                }
                
                if (e.target.classList.contains('remove-item')) {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    removeFromCart(productId);
                }
                
                if (e.target.classList.contains('quantity-btn')) {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    const type = e.target.getAttribute('data-type');
                    updateQuantity(productId, type);
                }
            });

            // Form submissions
            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();
                alert('Thank you for your message! We will contact you soon.');
                contactForm.reset();
            });

            loginForm.addEventListener('submit', (e) => {
                e.preventDefault();
                alert('Login successful!');
                loginModal.classList.remove('active');
                loginForm.reset();
            });

            signupForm.addEventListener('submit', (e) => {
                e.preventDefault();
                alert('Account created successfully!');
                signupModal.classList.remove('active');
                signupForm.reset();
            });
        }

        // Cart functions
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            const existingItem = cart.find(item => item.id === productId);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    id: product.id,
                    name: product.name,
                    price: product.price,
                    image: product.images[0],
                    quantity: 1
                });
            }
            
            updateCartCount();
            renderCartItems();
            showNotification(`${product.name} added to cart!`);
        }

        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            updateCartCount();
            renderCartItems();
        }

        function updateQuantity(productId, type) {
            const item = cart.find(item => item.id === productId);
            
            if (item) {
                if (type === 'increase') {
                    item.quantity += 1;
                } else if (type === 'decrease' && item.quantity > 1) {
                    item.quantity -= 1;
                }
                
                renderCartItems();
            }
        }

        function updateCartCount() {
            const count = cart.reduce((total, item) => total + item.quantity, 0);
            cartCount.textContent = count;
        }

        function renderCartItems() {
            cartItems.innerHTML = '';
            
            if (cart.length === 0) {
                cartItems.innerHTML = `
                    <tr>
                        <td colspan="5" style="text-align: center; padding: 40px;">
                            <h3>Your cart is empty</h3>
                            <p>Add some products to your cart</p>
                        </td>
                    </tr>
                `;
                subtotalEl.textContent = 'Rs 0';
                totalEl.textContent = 'Rs 250';
                return;
            }
            
            let subtotal = 0;
            
            cart.forEach(item => {
                const total = item.price * item.quantity;
                subtotal += total;
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>
                        <div class="cart-item">
                            <img src="${item.image}?auto=format&fit=crop&w=100&h=100&q=80" alt="${item.name}">
                            <span>${item.name}</span>
                        </div>
                    </td>
                    <td>Rs ${item.price.toLocaleString()}</td>
                    <td>
                        <div class="quantity">
                            <button class="quantity-btn" data-id="${item.id}" data-type="decrease">-</button>
                            <input type="number" class="quantity-input" value="${item.quantity}" min="1" readonly>
                            <button class="quantity-btn" data-id="${item.id}" data-type="increase">+</button>
                        </div>
                    </td>
                    <td>Rs ${total.toLocaleString()}</td>
                    <td>
                        <button class="remove-btn remove-item" data-id="${item.id}">
                            <i class="fas fa-trash"></i>
                        </button>
                    </td>
                `;
                cartItems.appendChild(row);
            });
            
            subtotalEl.textContent = `Rs ${subtotal.toLocaleString()}`;
            totalEl.textContent = `Rs ${(subtotal + 250).toLocaleString()}`;
        }

        function showNotification(message) {
            const notification = document.createElement('div');
            notification.className = 'notification';
            notification.textContent = message;
            notification.style.cssText = `
                position: fixed;
                bottom: 20px;
                right: 20px;
                background: var(--primary);
                color: white;
                padding: 15px 25px;
                border-radius: 4px;
                z-index: 10000;
                box-shadow: var(--shadow);
                animation: slideIn 0.3s ease, fadeOut 0.5s ease 2.5s forwards;
            `;
            
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.remove();
            }, 3000);
        }

        // Close modals when clicking outside
        window.addEventListener('click', (e) => {
            if (e.target === loginModal) {
                loginModal.classList.remove('active');
            }
            if (e.target === signupModal) {
                signupModal.classList.remove('active');
            }
        });
    </script>
</body>
</html>