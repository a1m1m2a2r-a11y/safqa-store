<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صفقة - أفضل العروض من أمازون في بلدك</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #2EC4B6;
            --secondary-color: #F5F7FA;
            --accent-color: #FF9F1C;
            --text-color: #333333;
            --light-text: #666666;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--secondary-color);
            color: var(--text-color);
            transition: all 0.3s ease;
        }
        
        body.ltr {
            direction: ltr;
        }
        
        .primary-bg {
            background-color: var(--primary-color);
        }
        
        .primary-text {
            color: var(--primary-color);
        }
        
        .accent-bg {
            background-color: var(--accent-color);
        }
        
        .product-card {
            transition: all 0.3s ease;
            border-radius: 12px;
            overflow: hidden;
            position: relative;
        }
        
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        }
        
        .discount-badge {
            position: absolute;
            top: 10px;
            right: 10px;
            background: linear-gradient(135deg, #E63946, #D62828);
            color: white;
            padding: 5px 12px;
            border-radius: 20px;
            font-weight: bold;
            z-index: 10;
            box-shadow: 0 2px 10px rgba(230, 57, 70, 0.3);
        }
        
        .country-selector {
            position: fixed;
            top: 80px;
            right: 20px;
            z-index: 1000;
            background: white;
            border-radius: 12px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            padding: 15px;
            min-width: 300px;
            max-height: 400px;
            overflow-y: auto;
            display: none;
        }
        
        .country-selector.active {
            display: block;
        }
        
        .country-item {
            display: flex;
            align-items: center;
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        .country-item:hover {
            background-color: var(--secondary-color);
        }
        
        .country-flag {
            width: 30px;
            height: 20px;
            margin-left: 10px;
            border-radius: 3px;
            object-fit: cover;
        }
        
        .currency-converter {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: white;
            border-radius: 12px;
            padding: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            z-index: 999;
            min-width: 250px;
        }
        
        .chat-container {
            position: fixed;
            bottom: 20px;
            left: 20px;
            width: 350px;
            height: 500px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 25px rgba(0,0,0,0.15);
            display: flex;
            flex-direction: column;
            z-index: 1000;
            transition: all 0.3s ease;
        }
        
        .chat-container.minimized {
            height: 60px;
        }
        
        .loading-skeleton {
            background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
            background-size: 200% 100%;
            animation: loading 1.5s infinite;
        }
        
        @keyframes loading {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }
        
        .deal-timer {
            background: linear-gradient(135deg, #FF6B6B, #FF8E53);
            color: white;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            display: inline-flex;
            align-items: center;
            margin-top: 8px;
        }
        
        .region-banner {
            background: linear-gradient(135deg, var(--primary-color), #1A9B8F);
            color: white;
            padding: 10px 20px;
            text-align: center;
            font-size: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .price-display {
            display: flex;
            align-items: baseline;
            gap: 8px;
            margin: 10px 0;
        }
        
        .current-price {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
        }
        
        .original-price {
            font-size: 16px;
            color: #999;
            text-decoration: line-through;
        }
        
        .savings {
            background: #4CAF50;
            color: white;
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: bold;
        }
        
        .shipping-info {
            display: flex;
            align-items: center;
            gap: 5px;
            color: #666;
            font-size: 12px;
            margin-top: 5px;
        }
        
        .rating-stars {
            color: #FFD700;
            display: inline-flex;
            gap: 2px;
        }
        
        .language-dialect {
            background: #FFF3E0;
            border: 1px solid #FFCC80;
            border-radius: 8px;
            padding: 8px 12px;
            margin: 10px 0;
            font-size: 13px;
            color: #E65100;
        }
        
        @media (max-width: 768px) {
            .country-selector {
                right: 10px;
                left: 10px;
                min-width: auto;
            }
            
            .chat-container {
                width: 90%;
                left: 5%;
                right: 5%;
            }
            
            .currency-converter {
                left: 10px;
                right: 10px;
                min-width: auto;
            }
        }
        
        .pulse-animation {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .flag-icon {
            width: 24px;
            height: 16px;
            display: inline-block;
            margin-left: 8px;
            border-radius: 2px;
        }
        
        .affiliate-disclaimer {
            background: #E8F5E9;
            border: 1px solid #A5D6A7;
            border-radius: 8px;
            padding: 10px;
            margin: 15px 0;
            font-size: 12px;
            color: #2E7D32;
        }
    </style>
</head>
<body>
    <!-- Region Banner -->
    <div class="region-banner" id="regionBanner">
        <i class="fas fa-globe"></i>
        <span id="regionText">جاري تحديد منطقتك...</span>
        <button id="changeRegionBtn" class="bg-white text-gray-800 px-3 py-1 rounded-full text-sm hover:bg-gray-100">
            <i class="fas fa-edit"></i> تغيير
        </button>
    </div>
    
    <!-- Header -->
    <header class="primary-bg text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4">
            <div class="flex justify-between items-center">
                <div class="flex items-center">
                    <h1 class="text-2xl font-bold ml-2">
                        صفقة
                        <span class="flag-icon" id="countryFlag"></span>
                    </h1>
                    <span class="text-sm opacity-80" id="tagline">- أفضل العروض من أمازون</span>
                </div>
                
                <div class="flex items-center space-x-reverse space-x-4">
                    <!-- Search Bar -->
                    <div class="relative">
                        <input type="text" id="searchInput" placeholder="ابحث عن منتج..." 
                               class="bg-white text-gray-800 rounded-full py-2 px-4 pr-10 w-64 focus:outline-none focus:ring-2 focus:ring-white">
                        <button class="absolute left-2 top-1/2 transform -translate-y-1/2 text-gray-600">
                            <i class="fas fa-search"></i>
                        </button>
                    </div>
                    
                    <!-- Currency Display -->
                    <div class="flex items-center bg-white/20 rounded-full px-3 py-1">
                        <i class="fas fa-coins ml-2"></i>
                        <span id="currentCurrency">ريال</span>
                    </div>
                    
                    <!-- Language Selector -->
                    <div class="relative">
                        <button id="languageBtn" class="flex items-center">
                            <i class="fas fa-language ml-2"></i>
                            <span id="currentLang">العربية</span>
                            <i class="fas fa-chevron-down mr-2 text-xs"></i>
                        </button>
                    </div>
                    
                    <!-- User Account -->
                    <button class="relative">
                        <i class="fas fa-user-circle text-2xl"></i>
                        <span class="absolute -top-1 -right-1 bg-red-500 text-white text-xs rounded-full w-4 h-4 flex items-center justify-center">0</span>
                    </button>
                </div>
            </div>
        </div>
    </header>
    
    <!-- Country Selector Modal -->
    <div class="country-selector" id="countrySelector">
        <div class="flex justify-between items-center mb-3">
            <h3 class="font-bold">اختر بلدك</h3>
            <button id="closeCountrySelector" class="text-gray-500 hover:text-gray-700">
                <i class="fas fa-times"></i>
            </button>
        </div>
        <input type="text" id="countrySearch" placeholder="ابحث عن بلدك..." 
               class="w-full px-3 py-2 border rounded mb-3">
        <div id="countryList"></div>
    </div>
    
    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8">
        <!-- Affiliate Disclaimer -->
        <div class="affiliate-disclaimer">
            <i class="fas fa-info-circle ml-2"></i>
            <span id="disclaimerText">نحن شركاء في برنامج أمازون للأفلييت، نحصل على عمولة عند شرائك من خلال روابطنا.</span>
        </div>
        
        <!-- Special Offers Section -->
        <section class="mb-8">
            <h2 class="text-2xl font-bold mb-4">
                <i class="fas fa-fire text-orange-500 ml-2"></i>
                عروض حصرية لـ <span id="countryName">بلدك</span>
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4" id="specialOffers">
                <!-- Special offers will be loaded here -->
            </div>
        </section>
        
        <!-- Filter Bar -->
        <div class="bg-white rounded-lg shadow-md p-4 mb-6">
            <div class="flex flex-wrap items-center justify-between gap-4">
                <div class="flex items-center gap-4">
                    <select id="categoryFilter" class="border rounded px-3 py-2">
                        <option value="">جميع الفئات</option>
                        <option value="electronics">إلكترونيات</option>
                        <option value="fashion">أزياء</option>
                        <option value="home">منزل ومطبخ</option>
                        <option value="beauty">جمال وعناية</option>
                    </select>
                    
                    <select id="discountFilter" class="border rounded px-3 py-2">
                        <option value="">أي خصم</option>
                        <option value="10">10% فأكثر</option>
                        <option value="25">25% فأكثر</option>
                        <option value="50">50% فأكثر</option>
                        <option value="70">70% فأكثر</option>
                    </select>
                    
                    <select id="sortFilter" class="border rounded px-3 py-2">
                        <option value="discount">الأكثر خصماً</option>
                        <option value="price-low">السعر: من الأقل</option>
                        <option value="price-high">السعر: من الأعلى</option>
                        <option value="rating">الأعلى تقييماً</option>
                        <option value="ending">ينتهي قريباً</option>
                    </select>
                </div>
                
                <div class="flex items-center gap-2">
                    <span class="text-sm text-gray-600">عرض:</span>
                    <button class="px-3 py-1 bg-gray-200 rounded hover:bg-gray-300">
                        <i class="fas fa-th"></i>
                    </button>
                    <button class="px-3 py-1 bg-gray-200 rounded hover:bg-gray-300">
                        <i class="fas fa-list"></i>
                    </button>
                </div>
            </div>
        </div>
        
        <!-- Products Grid -->
        <section>
            <div class="flex justify-between items-center mb-4">
                <h2 class="text-xl font-bold">
                    <span id="productCount">156</span> منتج متوفر
                </h2>
                <div class="language-dialect">
                    <i class="fas fa-comment-dots ml-2"></i>
                    <span id="dialectText">اللهجة: عربية سعودية</span>
                </div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6" id="productsGrid">
                <!-- Products will be loaded here -->
            </div>
            
            <!-- Load More Button -->
            <div class="text-center mt-8">
                <button id="loadMoreBtn" class="primary-bg text-white px-6 py-3 rounded-full hover:opacity-90 transition">
                    <i class="fas fa-plus ml-2"></i>
                    عرض المزيد من المنتجات
                </button>
            </div>
        </section>
    </main>
    
    <!-- Currency Converter Widget -->
    <div class="currency-converter">
        <h4 class="font-bold mb-2">محول العملات</h4>
        <div class="flex items-center gap-2 mb-2">
            <input type="number" id="convertAmount" value="100" class="w-20 px-2 py-1 border rounded">
            <select id="fromCurrency" class="border rounded px-2 py-1">
                <option value="USD">USD</option>
                <option value="EUR">EUR</option>
                <option value="SAR">SAR</option>
            </select>
            <i class="fas fa-arrow-left"></i>
            <span id="toCurrency">SAR</span>
        </div>
        <div class="text-sm text-gray-600">
            = <span id="convertedAmount" class="font-bold">375</span> ريال سعودي
        </div>
    </div>
    
    <!-- Chat Widget -->
    <div class="chat-container" id="chatContainer">
        <div class="primary-bg text-white p-3 rounded-t-lg flex justify-between items-center cursor-pointer" id="chatHeader">
            <div class="flex items-center">
                <i class="fas fa-robot ml-2"></i>
                <span>مساعد صفقة الذكي</span>
            </div>
            <div class="flex items-center gap-2">
                <span class="text-xs">متصل</span>
                <div class="w-2 h-2 bg-green-400 rounded-full"></div>
                <i class="fas fa-chevron-down" id="chatToggle"></i>
            </div>
        </div>
        
        <div class="flex-1 p-3 overflow-y-auto" id="chatBody">
            <div class="bg-gray-100 rounded-lg p-3 mb-3">
                <p class="text-sm" id="welcomeMessage">مرحباً! أنا مساعد صفقة الذكي. كيف يمكنني مساعدتك اليوم؟</p>
            </div>
            <div id="chatMessages"></div>
        </div>
        
        <div class="border-t p-3">
            <div class="flex gap-2">
                <input type="text" id="chatInput" placeholder="اكتب سؤالك..." 
                       class="flex-1 border rounded-full px-3 py-2">
                <button id="chatSendBtn" class="primary-bg text-white rounded-full w-10 h-10 flex items-center justify-center">
                    <i class="fas fa-paper-plane"></i>
                </button>
            </div>
        </div>
    </div>
    
    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8 mt-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                <div>
                    <h3 class="font-bold mb-3">عن صفقة</h3>
                    <p class="text-sm text-gray-400" id="aboutText">منصتك الأولى للعثور على أفضل العروض والخصومات من أمازون في بلدك.</p>
                </div>
                <div>
                    <h3 class="font-bold mb-3">روابط سريعة</h3>
                    <ul class="text-sm text-gray-400 space-y-2">
                        <li><a href="#" class="hover:text-white">العروض اليومية</a></li>
                        <li><a href="#" class="hover:text-white">الأكثر مبيعاً</a></li>
                        <li><a href="#" class="hover:text-white">منتجات جديدة</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="font-bold mb-3">الدعم</h3>
                    <ul class="text-sm text-gray-400 space-y-2">
                        <li><a href="#" class="hover:text-white">مركز المساعدة</a></li>
                        <li><a href="#" class="hover:text-white">سياسة الخصوصية</a></li>
                        <li><a href="#" class="hover:text-white">شروط الاستخدام</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="font-bold mb-3">تابعنا</h3>
                    <div class="flex gap-3">
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-whatsapp"></i></a>
                    </div>
                </div>
            </div>
            <div class="border-t border-gray-700 mt-6 pt-6 text-center text-sm text-gray-400">
                <p>&copy; 2024 صفقة. جميع الحقوق محفوظة.</p>
            </div>
        </div>
    </footer>
    
    <script>
        // Global Configuration
        const CONFIG = {
            // Countries and their configurations
            countries: {
                'SA': {
                    name: 'السعودية',
                    nameEn: 'Saudi Arabia',
                    currency: 'SAR',
                    currencySymbol: 'ر.س',
                    language: 'ar',
                    dialect: 'saudi',
                    amazonDomain: 'amazon.sa',
                    affiliateTag: 'safqa-sa-21',
                    flag: '🇸🇦',
                    timezone: 'Asia/Riyadh',
                    phrases: {
                        welcome: 'مرحباً! كيف يمكنني مساعدتك اليوم؟',
                        search: 'ابحث عن منتج...',
                        buyNow: 'اشترِ الآن من أمازون السعودية',
                        freeShipping: 'شحن مجاني فوق 200 ريال',
                        bestDeals: 'أفضل العروض في السعودية',
                        savings: 'توفير'
                    }
                },
                'AE': {
                    name: 'الإمارات',
                    nameEn: 'UAE',
                    currency: 'AED',
                    currencySymbol: 'د.إ',
                    language: 'ar',
                    dialect: 'emirati',
                    amazonDomain: 'amazon.ae',
                    affiliateTag: 'safqa-ae-21',
                    flag: '🇦🇪',
                    timezone: 'Asia/Dubai',
                    phrases: {
                        welcome: 'أهلاً! شلون أقدر أساعدك اليوم؟',
                        search: 'دور على منتج...',
                        buyNow: 'اطلب من أمازون الإمارات',
                        freeShipping: 'توصيل مجاني فوق 100 درهم',
                        bestDeals: 'أفضل العروض في الإمارات',
                        savings: 'وفر'
                    }
                },
                'EG': {
                    name: 'مصر',
                    nameEn: 'Egypt',
                    currency: 'EGP',
                    currencySymbol: 'ج.م',
                    language: 'ar',
                    dialect: 'egyptian',
                    amazonDomain: 'amazon.eg',
                    affiliateTag: 'safqa-eg-21',
                    flag: '🇪🇬',
                    timezone: 'Africa/Cairo',
                    phrases: {
                        welcome: 'أهلاً بيك! إزاي أقدر أساعدك النهاردة؟',
                        search: 'دور على منتج...',
                        buyNow: 'اشتري من أمازون مصر',
                        freeShipping: 'شحن مجاني فوق 350 جنيه',
                        bestDeals: 'أفضل العروض في مصر',
                        savings: 'ادخر'
                    }
                },
                'US': {
                    name: 'USA',
                    nameEn: 'United States',
                    currency: 'USD',
                    currencySymbol: '$',
                    language: 'en',
                    dialect: 'american',
                    amazonDomain: 'amazon.com',
                    affiliateTag: 'safqa-20',
                    flag: '🇺🇸',
                    timezone: 'America/New_York',
                    phrases: {
                        welcome: 'Hello! How can I help you today?',
                        search: 'Search for a product...',
                        buyNow: 'Buy from Amazon US',
                        freeShipping: 'Free shipping over $25',
                        bestDeals: 'Best deals in USA',
                        savings: 'Save'
                    }
                },
                'GB': {
                    name: 'UK',
                    nameEn: 'United Kingdom',
                    currency: 'GBP',
                    currencySymbol: '£',
                    language: 'en',
                    dialect: 'british',
                    amazonDomain: 'amazon.co.uk',
                    affiliateTag: 'safqa-uk-21',
                    flag: '🇬🇧',
                    timezone: 'Europe/London',
                    phrases: {
                        welcome: 'Hello! How can I assist you today?',
                        search: 'Search for products...',
                        buyNow: 'Buy from Amazon UK',
                        freeShipping: 'Free delivery over £20',
                        bestDeals: 'Best deals in the UK',
                        savings: 'Save'
                    }
                },
                'DE': {
                    name: 'Germany',
                    nameEn: 'Deutschland',
                    currency: 'EUR',
                    currencySymbol: '€',
                    language: 'de',
                    dialect: 'german',
                    amazonDomain: 'amazon.de',
                    affiliateTag: 'safqa-de-21',
                    flag: '🇩🇪',
                    timezone: 'Europe/Berlin',
                    phrases: {
                        welcome: 'Hallo! Wie kann ich Ihnen heute helfen?',
                        search: 'Produkte suchen...',
                        buyNow: 'Kaufen bei Amazon DE',
                        freeShipping: 'Kostenloser Versand ab 29€',
                        bestDeals: 'Beste Angebote in Deutschland',
                        savings: 'Sparen'
                    }
                },
                'FR': {
                    name: 'France',
                    nameEn: 'France',
                    currency: 'EUR',
                    currencySymbol: '€',
                    language: 'fr',
                    dialect: 'french',
                    amazonDomain: 'amazon.fr',
                    affiliateTag: 'safqa-fr-21',
                    flag: '🇫🇷',
                    timezone: 'Europe/Paris',
                    phrases: {
                        welcome: 'Bonjour! Comment puis-je vous aider aujourd\'hui?',
                        search: 'Rechercher des produits...',
                        buyNow: 'Acheter sur Amazon FR',
                        freeShipping: 'Livraison gratuite à partir de 25€',
                        bestDeals: 'Meilleures offres en France',
                        savings: 'Économiser'
                    }
                },
                'ES': {
                    name: 'Spain',
                    nameEn: 'España',
                    currency: 'EUR',
                    currencySymbol: '€',
                    language: 'es',
                    dialect: 'spanish',
                    amazonDomain: 'amazon.es',
                    affiliateTag: 'safqa-es-21',
                    flag: '🇪🇸',
                    timezone: 'Europe/Madrid',
                    phrases: {
                        welcome: '¡Hola! ¿Cómo puedo ayudarte hoy?',
                        search: 'Buscar productos...',
                        buyNow: 'Comprar en Amazon ES',
                        freeShipping: 'Envío gratis a partir de 29€',
                        bestDeals: 'Mejores ofertas en España',
                        savings: 'Ahorra'
                    }
                },
                'IT': {
                    name: 'Italy',
                    nameEn: 'Italia',
                    currency: 'EUR',
                    currencySymbol: '€',
                    language: 'it',
                    dialect: 'italian',
                    amazonDomain: 'amazon.it',
                    affiliateTag: 'safqa-it-21',
                    flag: '🇮🇹',
                    timezone: 'Europe/Rome',
                    phrases: {
                        welcome: 'Ciao! Come posso aiutarti oggi?',
                        search: 'Cerca prodotti...',
                        buyNow: 'Acquista su Amazon IT',
                        freeShipping: 'Spedizione gratuita da 29€',
                        bestDeals: 'Migliori offerte in Italia',
                        savings: 'Risparmia'
                    }
                },
                'JP': {
                    name: 'Japan',
                    nameEn: '日本',
                    currency: 'JPY',
                    currencySymbol: '¥',
                    language: 'ja',
                    dialect: 'japanese',
                    amazonDomain: 'amazon.co.jp',
                    affiliateTag: 'safqa-jp-21',
                    flag: '🇯🇵',
                    timezone: 'Asia/Tokyo',
                    phrases: {
                        welcome: 'こんにちは！今日はどのようにお手伝いできますか？',
                        search: '商品を検索...',
                        buyNow: 'Amazon JPで購入',
                        freeShipping: '2000円以上で送料無料',
                        bestDeals: '日本のベストセール',
                        savings: '節約'
                    }
                },
                'IN': {
                    name: 'India',
                    nameEn: 'India',
                    currency: 'INR',
                    currencySymbol: '₹',
                    language: 'hi',
                    dialect: 'hindi',
                    amazonDomain: 'amazon.in',
                    affiliateTag: 'safqa-in-21',
                    flag: '🇮🇳',
                    timezone: 'Asia/Kolkata',
                    phrases: {
                        welcome: 'नमस्ते! मैं आज आपकी कैसे सहायता कर सकता हूँ?',
                        search: 'उत्पाद खोजें...',
                        buyNow: 'Amazon IN से खरीदें',
                        freeShipping: '499 रुपये से अधिक पर मुफ़्त शिपिंग',
                        bestDeals: 'भारत में सर्वश्रेष्ठ ऑफ़र',
                        savings: 'बचत करें'
                    }
                },
                'BR': {
                    name: 'Brazil',
                    nameEn: 'Brasil',
                    currency: 'BRL',
                    currencySymbol: 'R$',
                    language: 'pt',
                    dialect: 'brazilian',
                    amazonDomain: 'amazon.com.br',
                    affiliateTag: 'safqa-br-21',
                    flag: '🇧🇷',
                    timezone: 'America/Sao_Paulo',
                    phrases: {
                        welcome: 'Olá! Como posso ajudá-lo hoje?',
                        search: 'Buscar produtos...',
                        buyNow: 'Compre na Amazon BR',
                        freeShipping: 'Frete grátis acima de R$99',
                        bestDeals: 'Melhores ofertas no Brasil',
                        savings: 'Economize'
                    }
                },
                'CA': {
                    name: 'Canada',
                    nameEn: 'Canada',
                    currency: 'CAD',
                    currencySymbol: 'C$',
                    language: 'en',
                    dialect: 'canadian',
                    amazonDomain: 'amazon.ca',
                    affiliateTag: 'safqa-ca-21',
                    flag: '🇨🇦',
                    timezone: 'America/Toronto',
                    phrases: {
                        welcome: 'Hello! How can I help you today, eh?',
                        search: 'Search for products...',
                        buyNow: 'Buy from Amazon Canada',
                        freeShipping: 'Free shipping over $35',
                        bestDeals: 'Best deals in Canada',
                        savings: 'Save'
                    }
                },
                'AU': {
                    name: 'Australia',
                    nameEn: 'Australia',
                    currency: 'AUD',
                    currencySymbol: 'A$',
                    language: 'en',
                    dialect: 'australian',
                    amazonDomain: 'amazon.com.au',
                    affiliateTag: 'safqa-au-21',
                    flag: '🇦🇺',
                    timezone: 'Australia/Sydney',
                    phrases: {
                        welcome: 'G\'day! How can I help you today?',
                        search: 'Search for products...',
                        buyNow: 'Buy from Amazon AU',
                        freeShipping: 'Free shipping over $39',
                        bestDeals: 'Best deals in Australia',
                        savings: 'Save'
                    }
                },
                'MX': {
                    name: 'Mexico',
                    nameEn: 'México',
                    currency: 'MXN',
                    currencySymbol: 'Mex$',
                    language: 'es',
                    dialect: 'mexican',
                    amazonDomain: 'amazon.com.mx',
                    affiliateTag: 'safqa-mx-21',
                    flag: '🇲🇽',
                    timezone: 'America/Mexico_City',
                    phrases: {
                        welcome: '¡Hola! ¿Cómo puedo ayudarte hoy?',
                        search: 'Buscar productos...',
                        buyNow: 'Compra en Amazon MX',
                        freeShipping: 'Envío gratis a partir de $499',
                        bestDeals: 'Mejores ofertas en México',
                        savings: 'Ahorra'
                    }
                },
                'NL': {
                    name: 'Netherlands',
                    nameEn: 'Nederland',
                    currency: 'EUR',
                    currencySymbol: '€',
                    language: 'nl',
                    dialect: 'dutch',
                    amazonDomain: 'amazon.nl',
                    affiliateTag: 'safqa-nl-21',
                    flag: '🇳🇱',
                    timezone: 'Europe/Amsterdam',
                    phrases: {
                        welcome: 'Hallo! Hoe kan ik u vandaag helpen?',
                        search: 'Producten zoeken...',
                        buyNow: 'Koop bij Amazon NL',
                        freeShipping: 'Gratis verzending vanaf €20',
                        bestDeals: 'Beste aanbiedingen in Nederland',
                        savings: 'Bespaar'
                    }
                },
                'TR': {
                    name: 'Turkey',
                    nameEn: 'Türkiye',
                    currency: 'TRY',
                    currencySymbol: '₺',
                    language: 'tr',
                    dialect: 'turkish',
                    amazonDomain: 'amazon.com.tr',
                    affiliateTag: 'safqa-tr-21',
                    flag: '🇹🇷',
                    timezone: 'Europe/Istanbul',
                    phrases: {
                        welcome: 'Merhaba! Bugün size nasıl yardımcı olabilirim?',
                        search: 'Ürün ara...',
                        buyNow: 'Amazon TR\'den satın al',
                        freeShipping: '100 TL üzeri ücretsiz kargo',
                        bestDeals: 'Türkiye\'deki en iyi fırsatlar',
                        savings: 'Tasarruf et'
                    }
                },
                'SG': {
                    name: 'Singapore',
                    nameEn: 'Singapore',
                    currency: 'SGD',
                    currencySymbol: 'S$',
                    language: 'en',
                    dialect: 'singaporean',
                    amazonDomain: 'amazon.sg',
                    affiliateTag: 'safqa-sg-21',
                    flag: '🇸🇬',
                    timezone: 'Asia/Singapore',
                    phrases: {
                        welcome: 'Hello! How can I help you today?',
                        search: 'Search for products...',
                        buyNow: 'Buy from Amazon SG',
                        freeShipping: 'Free shipping over S$40',
                        bestDeals: 'Best deals in Singapore',
                        savings: 'Save'
                    }
                }
            },
            
            // Exchange rates (relative to USD)
            exchangeRates: {
                'USD': 1,
                'SAR': 3.75,
                'AED': 3.67,
                'EGP': 30.9,
                'GBP': 0.79,
                'EUR': 0.92,
                'JPY': 149.5,
                'INR': 83.12,
                'BRL': 4.97,
                'CAD': 1.36,
                'AUD': 1.53,
                'MXN': 17.15,
                'TRY': 32.05,
                'SGD': 1.34
            }
        };
        
        // Current state
        let currentCountry = 'SA';
        let currentConfig = CONFIG.countries['SA'];
        let products = [];
        let filteredProducts = [];
        
        // Initialize the application
        document.addEventListener('DOMContentLoaded', () => {
            detectUserLocation();
            setupEventListeners();
            loadProducts();
            initializeChat();
        });
        
        // Detect user location
        function detectUserLocation() {
            // Try to get location from browser
            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    position => {
                        // In a real app, would use reverse geocoding API
                        // For demo, we'll use timezone detection
                        const timezone = Intl.DateTimeFormat().resolvedOptions().timeZone;
                        detectCountryFromTimezone(timezone);
                    },
                    error => {
                        // Fallback to IP-based detection
                        detectCountryFromIP();
                    }
                );
            } else {
                detectCountryFromIP();
            }
        }
        
        // Detect country from timezone
        function detectCountryFromTimezone(timezone) {
            const timezoneMap = {
                'Asia/Riyadh': 'SA',
                'Asia/Dubai': 'AE',
                'Africa/Cairo': 'EG',
                'America/New_York': 'US',
                'Europe/London': 'GB',
                'Europe/Berlin': 'DE',
                'Europe/Paris': 'FR',
                'Europe/Madrid': 'ES',
                'Europe/Rome': 'IT',
                'Asia/Tokyo': 'JP',
                'Asia/Kolkata': 'IN',
                'America/Sao_Paulo': 'BR',
                'America/Toronto': 'CA',
                'Australia/Sydney': 'AU',
                'America/Mexico_City': 'MX',
                'Europe/Amsterdam': 'NL',
                'Europe/Istanbul': 'TR',
                'Asia/Singapore': 'SG'
            };
            
            const detectedCountry = timezoneMap[timezone] || 'US';
            changeCountry(detectedCountry);
        }
        
        // Detect country from IP (simulated)
        function detectCountryFromIP() {
            // In a real app, would use IP geolocation API
            // For demo, we'll use browser language
            const browserLang = navigator.language || navigator.userLanguage;
            
            if (browserLang.startsWith('ar')) {
                changeCountry('SA');
            } else if (browserLang.startsWith('de')) {
                changeCountry('DE');
            } else if (browserLang.startsWith('fr')) {
                changeCountry('FR');
            } else if (browserLang.startsWith('es')) {
                changeCountry('ES');
            } else if (browserLang.startsWith('it')) {
                changeCountry('IT');
            } else if (browserLang.startsWith('ja')) {
                changeCountry('JP');
            } else if (browserLang.startsWith('hi')) {
                changeCountry('IN');
            } else if (browserLang.startsWith('pt')) {
                changeCountry('BR');
            } else if (browserLang.startsWith('nl')) {
                changeCountry('NL');
            } else if (browserLang.startsWith('tr')) {
                changeCountry('TR');
            } else {
                changeCountry('US');
            }
        }
        
        // Change country
        function changeCountry(countryCode) {
            currentCountry = countryCode;
            currentConfig = CONFIG.countries[countryCode];
            
            // Update UI
            updateUIForCountry();
            
            // Reload products for new country
            loadProducts();
            
            // Save preference
            localStorage.setItem('preferredCountry', countryCode);
        }
        
        // Update UI for country
        function updateUIForCountry() {
            // Update direction for RTL languages
            if (currentConfig.language === 'ar') {
                document.body.dir = 'rtl';
                document.body.classList.remove('ltr');
            } else {
                document.body.dir = 'ltr';
                document.body.classList.add('ltr');
            }
            
            // Update HTML lang attribute
            document.documentElement.lang = currentConfig.language;
            
            // Update region banner
            document.getElementById('regionText').textContent = 
                `أنت في ${currentConfig.name} - ${currentConfig.nameEn}`;
            document.getElementById('countryFlag').textContent = currentConfig.flag;
            document.getElementById('countryName').textContent = currentConfig.name;
            
            // Update currency display
            document.getElementById('currentCurrency').textContent = currentConfig.currencySymbol;
            document.getElementById('toCurrency').textContent = currentConfig.currency;
            
            // Update language display
            const langNames = {
                'ar': 'العربية',
                'en': 'English',
                'de': 'Deutsch',
                'fr': 'Français',
                'es': 'Español',
                'it': 'Italiano',
                'ja': '日本語',
                'hi': 'हिन्दी',
                'pt': 'Português',
                'nl': 'Nederlands',
                'tr': 'Türkçe'
            };
            document.getElementById('currentLang').textContent = langNames[currentConfig.language] || 'English';
            
            // Update tagline
            const taglines = {
                'ar': '- أفضل العروض من أمازون',
                'en': '- Best Amazon Deals',
                'de': '- Beste Amazon Angebote',
                'fr': '- Meilleures offres Amazon',
                'es': '- Mejores ofertas de Amazon',
                'it': '- Migliori offerte Amazon',
                'ja': '- Amazonのベストセール',
                'hi': '- सर्वश्रेष्ठ Amazon ऑफ़र',
                'pt': '- Melhores ofertas da Amazon',
                'nl': '- Beste Amazon-aanbiedingen',
                'tr': '- En İyi Amazon Fırsatları'
            };
            document.getElementById('tagline').textContent = taglines[currentConfig.language] || '- Best Amazon Deals';
            
            // Update dialect text
            const dialectNames = {
                'saudi': 'عربية سعودية',
                'emirati': 'عربية إماراتية',
                'egyptian': 'عربية مصرية',
                'american': 'English (US)',
                'british': 'English (UK)',
                'german': 'Deutsch',
                'french': 'Français',
                'spanish': 'Español',
                'italian': 'Italiano',
                'japanese': '日本語',
                'hindi': 'हिन्दी',
                'brazilian': 'Português (BR)',
                'canadian': 'English (CA)',
                'australian': 'English (AU)',
                'mexican': 'Español (MX)',
                'dutch': 'Nederlands',
                'turkish': 'Türkçe',
                'singaporean': 'English (SG)'
            };
            document.getElementById('dialectText').textContent = `اللهجة: ${dialectNames[currentConfig.dialect]}`;
            
            // Update welcome message in chat
            document.getElementById('welcomeMessage').textContent = currentConfig.phrases.welcome;
            
            // Update search placeholder
            document.getElementById('searchInput').placeholder = currentConfig.phrases.search;
            
            // Update disclaimer
            const disclaimers = {
                'ar': 'نحن شركاء في برنامج أمازون للأفلييت، نحصل على عمولة عند شرائك من خلال روابطنا.',
                'en': 'We are Amazon Associates, we earn commission on qualifying purchases through our links.',
                'de': 'Wir sind Amazon-Partner und verdienen Provisionen für qualifizierte Käufe über unsere Links.',
                'fr': 'Nous sommes des associés Amazon et gagnons des commissions sur les achats qualifiés via nos liens.',
                'es': 'Somos Asociados de Amazon y ganamos comisiones en compras calificadas a través de nuestros enlaces.',
                'it': 'Siamo Associati Amazon e guadagniamo commissioni sugli acquisti qualificati tramite i nostri link.',
                'ja': '私たちはAmazonアソシエイトであり、リンク経由の適格購入でコミッションを得ています。',
                'hi': 'हम अमेज़न एसोसिएट्स हैं और हमारे लिंक के माध्यम से योग्य खरीदारी पर कमीशन कमाते हैं।',
                'pt': 'Somos Associados Amazon e ganhamos comissões em compras qualificadas através dos nossos links.',
                'nl': 'Wij zijn Amazon Associates en verdienen commissie op gekwalificeerde aankopen via onze links.',
                'tr': 'Biz Amazon Associate\'yiz ve linklerimiz üzerinden nitelikli alışverişlerden komisyon kazanıyoruz.'
            };
            document.getElementById('disclaimerText').textContent = disclaimers[currentConfig.language] || disclaimers['en'];
            
            // Update about text
            const aboutTexts = {
                'ar': 'منصتك الأولى للعثور على أفضل العروض والخصومات من أمازون في بلدك.',
                'en': 'Your first platform for finding the best deals and discounts from Amazon in your country.',
                'de': 'Ihre erste Plattform für die besten Angebote und Rabatte von Amazon in Ihrem Land.',
                'fr': 'Votre première plateforme pour trouver les meilleures offres et réductions d\'Amazon dans votre pays.',
                'es': 'Su primera plataforma para encontrar las mejores ofertas y descuentos de Amazon en su país.',
                'it': 'La tua prima piattaforma per trovare le migliori offerte e sconti da Amazon nel tuo paese.',
                'ja': 'あなたの国でAmazonの最高の取引と割引を見つけるための最初のプラットフォーム。',
                'hi': 'आपके देश में Amazon से सर्वश्रेष्ठ डील और छूट खोजने के लिए आपका पहला प्लेटफ़ॉर्म।',
                'pt': 'Sua primeira plataforma para encontrar as melhores ofertas e descontos da Amazon no seu país.',
                'nl': 'Uw eerste platform voor het vinden van de beste deals en kortingen van Amazon in uw land.',
                'tr': 'Ülkenizdeki Amazon\'dan en iyi fırsatları ve indirimleri bulmak için ilk platformunuz.'
            };
            document.getElementById('aboutText').textContent = aboutTexts[currentConfig.language] || aboutTexts['en'];
        }
        
        // Load products
        function loadProducts() {
            // Show loading state
            const productsGrid = document.getElementById('productsGrid');
            productsGrid.innerHTML = '';
            
            for (let i = 0; i < 8; i++) {
                const skeleton = document.createElement('div');
                skeleton.className = 'bg-white rounded-lg shadow-md overflow-hidden';
                skeleton.innerHTML = `
                    <div class="loading-skeleton h-48"></div>
                    <div class="p-4">
                        <div class="loading-skeleton h-4 mb-2"></div>
                        <div class="loading-skeleton h-4 w-3/4 mb-2"></div>
                        <div class="loading-skeleton h-6 w-1/2"></div>
                    </div>
                `;
                productsGrid.appendChild(skeleton);
            }
            
            // Simulate API call
            setTimeout(() => {
                generateMockProducts();
                renderProducts();
            }, 1000);
        }
        
        // Generate mock products
        function generateMockProducts() {
            const baseProducts = [
                {
                    title: {
                        'ar': 'سماعات لاسلكية عالية الجودة',
                        'en': 'Premium Wireless Headphones',
                        'de': 'Premium kabellose Kopfhörer',
                        'fr': 'Écouteurs sans fil premium',
                        'es': 'Auriculares inalámbricos premium',
                        'it': 'Cuffie wireless premium',
                        'ja': 'プレミアムワイヤレスヘッドホン',
                        'hi': 'प्रीमियम वायरलेस हेडफोन',
                        'pt': 'Fones de ouvido sem fio premium',
                        'nl': 'Premium draadloze koptelefoon',
                        'tr': 'Premium kablosuz kulaklık'
                    },
                    description: {
                        'ar': 'سماعات بلوتوث مع إلغاء الضوضاء، بطارية تدوم 30 ساعة',
                        'en': 'Bluetooth headphones with noise cancellation, 30-hour battery life',
                        'de': 'Bluetooth-Kopfhörer mit Geräuschunterdrückung, 30 Stunden Akkulaufzeit',
                        'fr': 'Écouteurs Bluetooth avec réduction de bruit, 30 heures d\'autonomie',
                        'es': 'Auriculares Bluetooth con cancelación de ruido, 30 horas de batería',
                        'it': 'Cuffie Bluetooth con cancellazione del rumore, 30 ore di batteria',
                        'ja': 'ノイズキャンセリング機能付きBluetoothヘッドホン、30時間のバッテリー寿命',
                        'hi': 'शोर रद्द करने के साथ ब्लूटूथ हेडफोन, 30 घंटे की बैटरी जीवन',
                        'pt': 'Fones de ouvido Bluetooth com cancelamento de ruído, 30 horas de bateria',
                        'nl': 'Bluetooth-koptelefoon met ruisonderdrukking, 30 uur batterijduur',
                        'tr': 'Gürültü engelleme özellikli Bluetooth kulaklık, 30 saat pil ömrü'
                    },
                    category: 'electronics',
                    rating: 4.5,
                    reviews: 1234,
                    image: 'headphones'
                },
                {
                    title: {
                        'ar': 'ساعة ذكية متطورة',
                        'en': 'Advanced Smart Watch',
                        'de': 'Fortschrittliche Smartwatch',
                        'fr': 'Montre connectée avancée',
                        'es': 'Reloj inteligente avanzado',
                        'it': 'Smartwatch avanzato',
                        'ja': '高度なスマートウォッチ',
                        'hi': 'उन्नत स्मार्ट वॉच',
                        'pt': 'Relógio inteligente avançado',
                        'nl': 'Geavanceerde smartwatch',
                        'tr': 'Gelişmiş Akıllı Saat'
                    },
                    description: {
                        'ar': 'تتبع اللياقة البدنية، مراقبة القلب، مقاومة الماء',
                        'en': 'Fitness tracking, heart monitoring, water resistant',
                        'de': 'Fitness-Tracking, Herzüberwachung, wasserbeständig',
                        'fr': 'Suivi fitness, surveillance cardiaque, résistant à l\'eau',
                        'es': 'Seguimiento fitness, monitor cardíaco, resistente al agua',
                        'it': 'Monitoraggio fitness, monitoraggio cardiaco, resistente all\'acqua',
                        'ja': 'フィットネストラッキング、心臓モニタリング、防水',
                        'hi': 'फिटनेस ट्रैकिंग, हार्ट मॉनिटरिंग, जल प्रतिरोधी',
                        'pt': 'Rastreamento fitness, monitoramento cardíaco, resistente à água',
                        'nl': 'Fitness-tracking, hartmonitoring, waterbestendig',
                        'tr': 'Fitness takibi, kalp izleme, suya dayanıklı'
                    },
                    category: 'electronics',
                    rating: 4.3,
                    reviews: 892,
                    image: 'smartwatch'
                },
                {
                    title: {
                        'ar': 'طقم أدوات مطبخ احترافي',
                        'en': 'Professional Kitchen Set',
                        'de': 'Professionelles Küchenset',
                        'fr': 'Ensemble de cuisine professionnel',
                        'es': 'Juego de cocina profesional',
                        'it': 'Set da cucina professionale',
                        'ja': 'プロフェッショナルキッチンセット',
                        'hi': 'पेशेवर किचन सेट',
                        'pt': 'Conjunto de cozinha profissional',
                        'nl': 'Professionele keukenset',
                        'tr': 'Profesyonel Mutfak Seti'
                    },
                    description: {
                        'ar': '12 قطعة من الفولاذ المقاوم للصدأ، مقابض مريحة',
                        'en': '12-piece stainless steel set, comfortable handles',
                        'de': '12-teiliges Edelstahlset, bequeme Griffe',
                        'fr': 'Ensemble 12 pièces en acier inoxydable, poignées confortables',
                        'es': 'Juego de 12 piezas de acero inoxidable, mangos cómodos',
                        'it': 'Set da 12 pezzi in acciaio inossidabile, manici comodi',
                        'ja': '12ピースステンレススチールセット、快適なハンドル',
                        'hi': '12-पीस स्टेनलेस स्टील सेट, आरामदायक हैंडल',
                        'pt': 'Conjunto de 12 peças em aço inoxidável, cabos confortáveis',
                        'nl': '12-delig roestvrijstalen set, comfortabele handvatten',
                        'tr': '12 parçalık paslanmaz çelik set, rahat tutamaklar'
                    },
                    category: 'home',
                    rating: 4.6,
                    reviews: 567,
                    image: 'kitchen'
                },
                {
                    title: {
                        'ar': 'حذاء رياضي مريح',
                        'en': 'Comfortable Sports Shoes',
                        'de': 'Bequeme Sportschuhe',
                        'fr': 'Chaussures de sport confortables',
                        'es': 'Zapatillas deportivas cómodas',
                        'it': 'Scarpe sportive comode',
                        'ja': '快適なスポーツシューズ',
                        'hi': 'आरामदायक खेल के जूते',
                        'pt': 'Tênis esportivos confortáveis',
                        'nl': 'Comfortabele sportschoenen',
                        'tr': 'Rahat Spor Ayakkabıları'
                    },
                    description: {
                        'ar': 'تقنية امتصاص الصدمات، تهوية ممتازة، تصميم عصري',
                        'en': 'Shock absorption technology, excellent ventilation, modern design',
                        'de': 'Stoßdämpfungstechnologie, ausgezeichnete Belüftung, modernes Design',
                        'fr': 'Technologie d\'absorption des chocs, excellente ventilation, design moderne',
                        'es': 'Tecnología de absorción de impactos, excelente ventilación, diseño moderno',
                        'it': 'Tecnologia di assorbimento degli urti, eccellente ventilazione, design moderno',
                        'ja': '衝撃吸収技術、優れた換気、モダンなデザイン',
                        'hi': 'झटका अवशोषण तकनीक, उत्कृष्ट वेंटिलेशन, आधुनिक डिज़ाइन',
                        'pt': 'Tecnologia de absorção de impacto, excelente ventilação, design moderno',
                        'nl': 'Schokabsorptietechnologie, uitstekende ventilatie, modern design',
                        'tr': 'Şok emilim teknolojisi, mükemmel havalandırma, modern tasarım'
                    },
                    category: 'fashion',
                    rating: 4.2,
                    reviews: 2341,
                    image: 'shoes'
                },
                {
                    title: {
                        'ar': 'كاميرا رقمية احترافية',
                        'en': 'Professional Digital Camera',
                        'de': 'Professionelle Digitalkamera',
                        'fr': 'Appareil photo numérique professionnel',
                        'es': 'Cámara digital profesional',
                        'it': 'Fotocamera digitale professionale',
                        'ja': 'プロフェッショナルデジタルカメラ',
                        'hi': 'पेशेवर डिजिटल कैमरा',
                        'pt': 'Câmera digital profissional',
                        'nl': 'Professionele digitale camera',
                        'tr': 'Profesyonel Dijital Kamera'
                    },
                    description: {
                        'ar': '24.1 ميجابكسل، تسجيل فيديو 4K، عدسة قابلة للتغيير',
                        'en': '24.1 megapixels, 4K video recording, interchangeable lens',
                        'de': '24.1 Megapixel, 4K-Videoaufzeichnung, austauschbares Objektiv',
                        'fr': '24.1 mégapixels, enregistrement vidéo 4K, objectif interchangeable',
                        'es': '24.1 megapíxeles, grabación de video 4K, lente intercambiable',
                        'it': '24.1 megapixel, registrazione video 4K, lente intercambiabile',
                        'ja': '24.1メガピクセル、4Kビデオ録画、交換可能なレンズ',
                        'hi': '24.1 मेगापिक्सल, 4K वीडियो रिकॉर्डिंग, बदली जा सकने वाली लेंस',
                        'pt': '24.1 megapixels, gravação de vídeo 4K, lente intercambiável',
                        'nl': '24.1 megapixels, 4K-videorecording, verwisselbare lens',
                        'tr': '24.1 megapiksel, 4K video kaydı, değiştirilebilir lens'
                    },
                    category: 'electronics',
                    rating: 4.7,
                    reviews: 445,
                    image: 'camera'
                },
                {
                    title: {
                        'ar': 'حقيبة ظهر عصرية',
                        'en': 'Stylish Backpack',
                        'de': 'Stilvoller Rucksack',
                        'fr': 'Sac à dos élégant',
                        'es': 'Mochila elegante',
                        'it': 'Zaino elegante',
                        'ja': 'スタイリッシュバックパック',
                        'hi': 'स्टाइलिश बैकपैक',
                        'pt': 'Mochila estilosa',
                        'nl': 'Stijlvolle rugzak',
                        'tr': 'Şık Sırt Çantası'
                    },
                    description: {
                        'ar': 'مصممة للعمل والسفر، متعددة الجيوب، مقاومة للماء',
                        'en': 'Designed for work and travel, multi-pocket, water resistant',
                        'de': 'Entworfen für Arbeit und Reise, Mehrfachfächer, wasserbeständig',
                        'fr': 'Conçu pour le travail et les voyages, poches multiples, résistant à l\'eau',
                        'es': 'Diseñado para trabajo y viajes, múltiples bolsillos, resistente al agua',
                        'it': 'Progettato per lavoro e viaggi, tasche multiple, resistente all\'acqua',
                        'ja': '仕事と旅行用に設計、多ポケット、防水',
                        'hi': 'काम और यात्रा के लिए डिज़ाइन किया गया, बहु-जेब, जल प्रतिरोधी',
                        'pt': 'Projetado para trabalho e viagem, múltiplos bolsos, resistente à água',
                        'nl': 'Ontworpen voor werk en reizen, meerdere vakken, waterbestendig',
                        'tr': 'İş ve seyahat için tasarlandı, çok cepli, suya dayanıklı'
                    },
                    category: 'fashion',
                    rating: 4.4,
                    reviews: 1789,
                    image: 'backpack'
                },
                {
                    title: {
                        'ar': 'مجموعة مستحضرات تجميل',
                        'en': 'Beauty Care Set',
                        'de': 'Pflegeset für Schönheit',
                        'fr': 'Ensemble de soins de beauté',
                        'es': 'Juego de cuidado de belleza',
                        'it': 'Set di cura della bellezza',
                        'ja': 'ビューティーケアセット',
                        'hi': 'ब्यूटी केयर सेट',
                        'pt': 'Conjunto de cuidados de beleza',
                        'nl': 'Verzorgingsset voor schoonheid',
                        'tr': 'Bakım Seti'
                    },
                    description: {
                        'ar': 'منتجات طبيعية 100%، مناسبة لجميع أنواع البشرة',
                        'en': '100% natural products, suitable for all skin types',
                        'de': '100% natürliche Produkte, geeignet für alle Hauttypen',
                        'fr': 'Produits 100% naturels, adaptés à tous les types de peau',
                        'es': 'Productos 100% naturales, adecuados para todo tipo de piel',
                        'it': 'Prodotti 100% naturali, adatti a tutti i tipi di pelle',
                        'ja': '100%天然製品、すべての肌タイプに適しています',
                        'hi': '100% प्राकृतिक उत्पाद, सभी त्वचा प्रकारों के लिए उपयुक्त',
                        'pt': 'Produtos 100% naturais, adequados para todos os tipos de pele',
                        'nl': '100% natuurlijke producten, geschikt voor alle huidtypes',
                        'tr': '%100 doğal ürünler, tüm cilt tipleri için uygun'
                    },
                    category: 'beauty',
                    rating: 4.5,
                    reviews: 923,
                    image: 'beauty'
                },
                {
                    title: {
                        'ar': 'لوحة مفاتيح ميكانيكية',
                        'en': 'Mechanical Keyboard',
                        'de': 'Mechanische Tastatur',
                        'fr': 'Clavier mécanique',
                        'es': 'Teclado mecánico',
                        'it': 'Tastiera meccanica',
                        'ja': 'メカニカルキーボード',
                        'hi': 'मैकेनिकल कीबोर्ड',
                        'pt': 'Teclado mecânico',
                        'nl': 'Mechanisch toetsenbord',
                        'tr': 'Mekanik Klavye'
                    },
                    description: {
                        'ar': 'إضاءة RGB، مفاتيح قابلة للبرمجة، عمر طويل',
                        'en': 'RGB lighting, programmable keys, long lifespan',
                        'de': 'RGB-Beleuchtung, programmierbare Tasten, lange Lebensdauer',
                        'fr': 'Éclairage RVB, touches programmables, longue durée de vie',
                        'es': 'Iluminación RGB, teclas programables, larga vida útil',
                        'it': 'Illuminazione RGB, tasti programmabili, lunga durata',
                        'ja': 'RGB照明、プログラム可能なキー、長寿命',
                        'hi': 'RGB लाइटिंग, प्रोग्राम करने योग्य की, लंबी उम्र',
                        'pt': 'Iluminação RGB, teclas programáveis, longa vida útil',
                        'nl': 'RGB-verlichting, programmeerbare toetsen, lange levensduur',
                        'tr': 'RGB aydınlatma, programlanabilir tuşlar, uzun ömürlü'
                    },
                    category: 'electronics',
                    rating: 4.6,
                    reviews: 1567,
                    image: 'keyboard'
                }
            ];
            
            // Generate products with country-specific pricing
            products = baseProducts.map((product, index) => {
                const basePriceUSD = 50 + Math.random() * 450; // $50-$500
                const localPrice = convertPrice(basePriceUSD, currentConfig.currency);
                const discount = 10 + Math.floor(Math.random() * 65); // 10-75% discount
                const finalPrice = localPrice * (1 - discount / 100);
                
                return {
                    id: index + 1,
                    title: product.title[currentConfig.language] || product.title['en'],
                    description: product.description[currentConfig.language] || product.description['en'],
                    category: product.category,
                    rating: product.rating,
                    reviews: product.reviews,
                    image: `https://picsum.photos/seed/${product.image}${index}/300/300.jpg`,
                    originalPrice: localPrice,
                    finalPrice: finalPrice,
                    discount: discount,
                    currency: currentConfig.currencySymbol,
                    freeShipping: localPrice > getFreeShippingThreshold(),
                    dealEnds: new Date(Date.now() + Math.random() * 7 * 24 * 60 * 60 * 1000), // Random within 7 days
                    affiliateLink: generateAffiliateLink(index + 1)
                };
            });
            
            filteredProducts = [...products];
        }
        
        // Convert price to local currency
        function convertPrice(priceUSD, targetCurrency) {
            const rate = CONFIG.exchangeRates[targetCurrency] || 1;
            return Math.round(priceUSD * rate * 100) / 100;
        }
        
        // Get free shipping threshold for country
        function getFreeShippingThreshold() {
            const thresholds = {
                'SAR': 200,
                'AED': 100,
                'EGP': 350,
                'USD': 25,
                'GBP': 20,
                'EUR': 29,
                'JPY': 2000,
                'INR': 499,
                'BRL': 99,
                'CAD': 35,
                'AUD': 39,
                'MXN': 499,
                'TRY': 100,
                'SGD': 40
            };
            return thresholds[currentConfig.currency] || 25;
        }
        
        // Generate affiliate link
        function generateAffiliateLink(productId) {
            return `https://${currentConfig.amazonDomain}/dp/B08N5M7S6K${productId}?tag=${currentConfig.affiliateTag}`;
        }
        
        // Render products
        function renderProducts() {
            const productsGrid = document.getElementById('productsGrid');
            productsGrid.innerHTML = '';
            
            filteredProducts.forEach(product => {
                const productCard = document.createElement('div');
                productCard.className = 'product-card bg-white rounded-lg shadow-md overflow-hidden';
                
                const timeLeft = getTimeLeft(product.dealEnds);
                
                productCard.innerHTML = `
                    <div class="relative">
                        <img src="${product.image}" alt="${product.title}" class="w-full h-48 object-cover">
                        <div class="discount-badge">${product.discount}% ${currentConfig.phrases.savings}</div>
                        ${product.freeShipping ? `
                            <div class="absolute top-10 left-2 bg-green-500 text-white px-2 py-1 rounded text-xs">
                                <i class="fas fa-truck"></i> ${currentConfig.language === 'ar' ? 'شحن مجاني' : 'Free Shipping'}
                            </div>
                        ` : ''}
                    </div>
                    <div class="p-4">
                        <h3 class="font-semibold text-lg mb-2 line-clamp-2">${product.title}</h3>
                        <p class="text-gray-600 text-sm mb-3 line-clamp-2">${product.description}</p>
                        
                        <div class="price-display">
                            <span class="current-price">${product.currency}${product.finalPrice.toFixed(2)}</span>
                            <span class="original-price">${product.currency}${product.originalPrice.toFixed(2)}</span>
                        </div>
                        
                        <div class="deal-timer">
                            <i class="fas fa-clock ml-2"></i>
                            ${currentConfig.language === 'ar' ? 'ينتهي خلال' : 'Ends in'} ${timeLeft}
                        </div>
                        
                        <div class="flex items-center justify-between mt-2">
                            <div class="rating-stars">
                                ${generateStars(product.rating)}
                                <span class="text-sm text-gray-600 mr-2">(${product.reviews})</span>
                            </div>
                        </div>
                        
                        <div class="shipping-info">
                            <i class="fas fa-shipping-fast"></i>
                            <span>${currentConfig.phrases.freeShipping}</span>
                        </div>
                        
                        <button class="w-full mt-3 primary-bg text-white py-2 rounded-lg hover:opacity-90 transition font-semibold buy-btn"
                                data-link="${product.affiliateLink}">
                            ${currentConfig.phrases.buyNow}
                        </button>
                    </div>
                `;
                
                productsGrid.appendChild(productCard);
            });
            
            // Update product count
            document.getElementById('productCount').textContent = filteredProducts.length;
            
            // Add event listeners to buy buttons
            document.querySelectorAll('.buy-btn').forEach(btn => {
                btn.addEventListener('click', handleBuyClick);
            });
        }
        
        // Generate star rating HTML
        function generateStars(rating) {
            const fullStars = Math.floor(rating);
            const halfStar = rating % 1 >= 0.5 ? 1 : 0;
            const emptyStars = 5 - fullStars - halfStar;
            
            let starsHTML = '';
            
            for (let i = 0; i < fullStars; i++) {
                starsHTML += '<i class="fas fa-star text-yellow-400"></i>';
            }
            
            if (halfStar) {
                starsHTML += '<i class="fas fa-star-half-alt text-yellow-400"></i>';
            }
            
            for (let i = 0; i < emptyStars; i++) {
                starsHTML += '<i class="far fa-star text-yellow-400"></i>';
            }
            
            return starsHTML;
        }
        
        // Get time left for deal
        function getTimeLeft(endDate) {
            const now = new Date();
            const diff = endDate - now;
            
            if (diff <= 0) {
                return currentConfig.language === 'ar' ? 'انتهى' : 'Ended';
            }
            
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            
            if (days > 0) {
                return `${days} ${currentConfig.language === 'ar' ? 'يوم' : 'day'}`;
            } else if (hours > 0) {
                return `${hours} ${currentConfig.language === 'ar' ? 'ساعة' : 'hour'}`;
            } else {
                return currentConfig.language === 'ar' ? 'أقل من ساعة' : 'Less than 1 hour';
            }
        }
        
        // Handle buy button click
        function handleBuyClick(e) {
            const affiliateLink = e.target.dataset.link;
            
            // Track click
            console.log('Affiliate click tracked:', affiliateLink);
            
            // Open in new tab
            window.open(affiliateLink, '_blank');
            
            // Show notification
            showNotification(currentConfig.language === 'ar' ? 
                'جاري توجيهك إلى أمازون...' : 
                'Redirecting you to Amazon...');
        }
        
        // Show notification
        function showNotification(message) {
            const notification = document.createElement('div');
            notification.className = 'fixed top-20 left-1/2 transform -translate-x-1/2 bg-green-500 text-white px-6 py-3 rounded-lg shadow-lg z-50';
            notification.innerHTML = `
                <div class="flex items-center">
                    <i class="fas fa-check-circle ml-2"></i>
                    <span>${message}</span>
                </div>
            `;
            
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.remove();
            }, 3000);
        }
        
        // Setup event listeners
        function setupEventListeners() {
            // Country selector
            document.getElementById('changeRegionBtn').addEventListener('click', () => {
                document.getElementById('countrySelector').classList.add('active');
                populateCountryList();
            });
            
            document.getElementById('closeCountrySelector').addEventListener('click', () => {
                document.getElementById('countrySelector').classList.remove('active');
            });
            
            document.getElementById('countrySearch').addEventListener('input', (e) => {
                const query = e.target.value.toLowerCase();
                const items = document.querySelectorAll('.country-item');
                
                items.forEach(item => {
                    const countryName = item.textContent.toLowerCase();
                    if (countryName.includes(query)) {
                        item.style.display = 'flex';
                    } else {
                        item.style.display = 'none';
                    }
                });
            });
            
            // Filters
            document.getElementById('categoryFilter').addEventListener('change', applyFilters);
            document.getElementById('discountFilter').addEventListener('change', applyFilters);
            document.getElementById('sortFilter').addEventListener('change', applyFilters);
            
            // Load more
            document.getElementById('loadMoreBtn').addEventListener('click', () => {
                // Simulate loading more products
                showNotification(currentConfig.language === 'ar' ? 
                    'جاري تحميل المزيد من المنتجات...' : 
                    'Loading more products...');
            });
            
            // Currency converter
            document.getElementById('convertAmount').addEventListener('input', updateCurrencyConverter);
            document.getElementById('fromCurrency').addEventListener('change', updateCurrencyConverter);
            
            // Chat
            document.getElementById('chatHeader').addEventListener('click', () => {
                document.getElementById('chatContainer').classList.toggle('minimized');
            });
            
            document.getElementById('chatSendBtn').addEventListener('click', sendChatMessage);
            document.getElementById('chatInput').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    sendChatMessage();
                }
            });
        }
        
        // Populate country list
        function populateCountryList() {
            const countryList = document.getElementById('countryList');
            countryList.innerHTML = '';
            
            Object.entries(CONFIG.countries).forEach(([code, config]) => {
                const countryItem = document.createElement('div');
                countryItem.className = 'country-item';
                countryItem.innerHTML = `
                    <span class="text-2xl">${config.flag}</span>
                    <div class="flex-1">
                        <div class="font-semibold">${config.name}</div>
                        <div class="text-sm text-gray-600">${config.nameEn} • ${config.currency}</div>
                    </div>
                `;
                
                countryItem.addEventListener('click', () => {
                    changeCountry(code);
                    document.getElementById('countrySelector').classList.remove('active');
                });
                
                countryList.appendChild(countryItem);
            });
        }
        
        // Apply filters
        function applyFilters() {
            const category = document.getElementById('categoryFilter').value;
            const minDiscount = parseInt(document.getElementById('discountFilter').value) || 0;
            const sortBy = document.getElementById('sortFilter').value;
            
            // Filter products
            filteredProducts = products.filter(product => {
                if (category && product.category !== category) return false;
                if (product.discount < minDiscount) return false;
                return true;
            });
            
            // Sort products
            switch (sortBy) {
                case 'discount':
                    filteredProducts.sort((a, b) => b.discount - a.discount);
                    break;
                case 'price-low':
                    filteredProducts.sort((a, b) => a.finalPrice - b.finalPrice);
                    break;
                case 'price-high':
                    filteredProducts.sort((a, b) => b.finalPrice - a.finalPrice);
                    break;
                case 'rating':
                    filteredProducts.sort((a, b) => b.rating - a.rating);
                    break;
                case 'ending':
                    filteredProducts.sort((a, b) => a.dealEnds - b.dealEnds);
                    break;
            }
            
            renderProducts();
        }
        
        // Update currency converter
        function updateCurrencyConverter() {
            const amount = parseFloat(document.getElementById('convertAmount').value) || 0;
            const fromCurrency = document.getElementById('fromCurrency').value;
            const toCurrency = currentConfig.currency;
            
            // Convert to USD first, then to target currency
            const usdAmount = amount / CONFIG.exchangeRates[fromCurrency];
            const convertedAmount = usdAmount * CONFIG.exchangeRates[toCurrency];
            
            document.getElementById('convertedAmount').textContent = 
                `${currentConfig.currencySymbol}${convertedAmount.toFixed(2)}`;
        }
        
        // Initialize chat
        function initializeChat() {
            // Add initial message based on country
            const initialMessages = {
                'saudi': 'أهلاً بك! أنا هنا لمساعدتك في إيجاد أفضل العروض في السعودية. كيف يمكنني خدمتك؟',
                'emirati': 'أهلاً وشلونك! أنا مساعدك لإيجار أفضل العروض في الإمارات. شلون أقدر أساعدك؟',
                'egyptian': 'أهلاً بيك! أنا هنا عشان أساعدك تلاقي أحسن العروض في مصر. عايز إزاي أساعدك؟',
                'american': 'Hello! I\'m here to help you find the best deals in the USA. How can I assist you?',
                'british': 'Hello! I\'m here to help you find the best deals in the UK. How may I assist you?',
                'german': 'Hallo! Ich helfe Ihnen dabei, die besten Angebote in Deutschland zu finden. Wie kann ich Ihnen helfen?',
                'french': 'Bonjour! Je suis là pour vous aider à trouver les meilleures offres en France. Comment puis-je vous aider?',
                'spanish': '¡Hola! Estoy aquí para ayudarte a encontrar las mejores ofertas en España. ¿Cómo puedo ayudarte?',
                'italian': 'Ciao! Sono qui per aiutarti a trovare le migliori offerte in Italia. Come posso aiutarti?',
                'japanese': 'こんにちは！私は日本で最高の取引を見つけるのを手伝うためにここにいます。どのようにお手伝いできますか？',
                'hindi': 'नमस्ते! मैं भारत में सर्वश्रेष्ठ डील खोजने में आपकी सहायता के लिए यहाँ हूँ। मैं आपकी कैसे सहायता कर सकता हूँ?',
                'brazilian': 'Olá! Estou aqui para ajudá-lo a encontrar as melhores ofertas no Brasil. Como posso ajudá-lo?',
                'canadian': 'Hello! I\'m here to help you find the best deals in Canada. How can I assist you, eh?',
                'australian': 'G\'day! I\'m here to help you find the best deals in Australia. How can I help you?',
                'mexican': '¡Hola! Estoy aquí para ayudarte a encontrar las mejores ofertas en México. ¿Cómo puedo ayudarte?',
                'dutch': 'Hallo! Ik ben hier om u te helpen de beste deals in Nederland te vinden. Hoe kan ik u helpen?',
                'turkish': 'Merhaba! Türkiye\'deki en iyi fırsatları bulmanıza yardımcı olmak için buradayım. Size nasıl yardımcı olabilirim?'
            };
            
            const initialMessage = initialMessages[currentConfig.dialect] || initialMessages['american'];
            
            setTimeout(() => {
                const messageDiv = document.createElement('div');
                messageDiv.className = 'bg-gray-100 rounded-lg p-3 mb-3';
                messageDiv.innerHTML = `<p class="text-sm">${initialMessage}</p>`;
                document.getElementById('chatMessages').appendChild(messageDiv);
            }, 1000);
        }
        
        // Send chat message
        function sendChatMessage() {
            const input = document.getElementById('chatInput');
            const message = input.value.trim();
            
            if (!message) return;
            
            // Add user message
            const userMessage = document.createElement('div');
            userMessage.className = 'bg-blue-100 rounded-lg p-3 mb-3 ml-auto max-w-xs';
            userMessage.innerHTML = `<p class="text-sm">${message}</p>`;
            document.getElementById('chatMessages').appendChild(userMessage);
            
            // Clear input
            input.value = '';
            
            // Simulate AI response
            setTimeout(() => {
                const aiResponse = generateAIResponse(message);
                const aiMessage = document.createElement('div');
                aiMessage.className = 'bg-gray-100 rounded-lg p-3 mb-3 mr-auto max-w-xs';
                aiMessage.innerHTML = `<p class="text-sm">${aiResponse}</p>`;
                document.getElementById('chatMessages').appendChild(aiMessage);
                
                // Scroll to bottom
                document.getElementById('chatBody').scrollTop = document.getElementById('chatBody').scrollHeight;
            }, 1000);
            
            // Scroll to bottom
            document.getElementById('chatBody').scrollTop = document.getElementById('chatBody').scrollHeight;
        }
        
        // Generate AI response based on dialect and keywords
        function generateAIResponse(message) {
            const lowerMessage = message.toLowerCase();
            
            // Responses based on dialect
            const responses = {
                'saudi': {
                    'discount': 'عندي好多 خصومات حلوة اليوم! ودي تشوف العروض اللي نسبة الخصم فيها فوق 50%؟',
                    'shipping': 'الشحن مجاني للطلبات فوق 200 ريال. معظم منتجاتنا توصل خلال 2-3 أيام.',
                    'payment': 'نقبل جميع وسائل الدفع المتوفرة في أمازون السعودية.',
                    'return': 'يمكنك إرجاع المنتجات خلال 30 يوم من تاريخ الاستلام.',
                    'default': 'كيف أقدر أساعدك اليوم؟ عندي好多 عروض حلوة انتظر!'
                },
                'emirati': {
                    'discount': 'عندي好多 خصومات حلوة اليوم! ودي تشوف العروض اللي نسبة الخصم فيها فوق 50%؟',
                    'shipping': 'التوصيل مجاني للطلبات فوق 100 درهم. معظم منتجاتنا توصل خلال يومين.',
                    'payment': 'نقبل جميع وسائل الدفع المتوفرة في أمازون الإمارات.',
                    'return': 'يمكنك إرجاع المنتجات خلال 15 يوم من تاريخ الاستلام.',
                    'default': 'شلون أقدر أساعدك اليوم؟ عندي好多 عروض حلوة انتظر!'
                },
                'egyptian': {
                    'discount': 'عندي好多 خصومات حلوة النهاردة! عايز تشوف العروض اللي نسبة الخصم فيها فوق 50%؟',
                    'shipping': 'الشحن مجاني للطلبات فوق 350 جنيه. معظم منتجاتنا توصل خلال 3-5 أيام.',
                    'payment': 'بنقبل كل وسائل الدفع المتوفرة في أمازون مصر.',
                    'return': 'تقدر ترجع المنتجات خلال 15 يوم من تاريخ الاستلام.',
                    'default': 'إزاي أقدر أساعدك النهاردة؟ عندي好多 عروض حلوة انتظر!'
                },
                'american': {
                    'discount': 'I have great discounts today! Would you like to see deals over 50% off?',
                    'shipping': 'Free shipping on orders over $25. Most products arrive within 2-3 days.',
                    'payment': 'We accept all payment methods available on Amazon US.',
                    'return': 'You can return products within 30 days of delivery.',
                    'default': 'How can I help you today? I have great deals waiting for you!'
                },
                'british': {
                    'discount': 'I have brilliant discounts today! Would you like to see deals over 50% off?',
                    'shipping': 'Free delivery on orders over £20. Most products arrive within 2-3 days.',
                    'payment': 'We accept all payment methods available on Amazon UK.',
                    'return': 'You can return products within 30 days of delivery.',
                    'default': 'How may I assist you today? I have brilliant deals waiting for you!'
                },
                'german': {
                    'discount': 'Ich habe tolle Rabatte heute! Möchten Sie Angebote über 50% Rabatt sehen?',
                    'shipping': 'Kostenloser Versand bei Bestellungen über 29€. Die meisten Produkte arrive within 2-3 Tage.',
                    'payment': 'Wir akzeptieren alle auf Amazon DE verfügbaren Zahlungsmethoden.',
                    'return': 'Sie können Produkte innerhalb von 30 Tagen nach Lieferung zurückgeben.',
                    'default': 'Wie kann ich Ihnen heute helfen? Ich habe tolle Angebote für Sie!'
                },
                'french': {
                    'discount': 'J\'ai d\'excellentes réductions aujourd\'hui! Souhaitez-vous voir des offres de plus de 50%?',
                    'shipping': 'Livraison gratuite sur les commandes de plus de 25€. La plupart des produits arrivent dans 2-3 jours.',
                    'payment': 'Nous acceptons tous les modes de paiement disponibles sur Amazon FR.',
                    'return': 'Vous pouvez retourner les produits dans les 30 jours suivant la livraison.',
                    'default': 'Comment puis-je vous aider aujourd\'hui? J\'ai d\'excellentes offres qui vous attendent!'
                },
                'spanish': {
                    'discount': '¡Tengo excelentes descuentos hoy! ¿Le gustaría ver ofertas con más del 50% de descuento?',
                    'shipping': 'Envío gratuito en pedidos superiores a 29€. La mayoría de los productos llegan en 2-3 días.',
                    'payment': 'Aceptamos todos los métodos de pago disponibles en Amazon ES.',
                    'return': 'Puede devolver los productos dentro de los 30 días posteriores a la entrega.',
                    'default': '¿Cómo puedo ayudarle hoy? ¡Tengo excelentes ofertas esperándole!'
                },
                'italian': {
                    'discount': 'Ho ottimi sconti oggi! Vuoi vedere offerte con oltre il 50% di sconto?',
                    'shipping': 'Spedizione gratuita per ordini superiori a 29€. La maggior parte dei prodotti arriva in 2-3 giorni.',
                    'payment': 'Accettiamo tutti i metodi di pagamento disponibili su Amazon IT.',
                    'return': 'Puoi restituire i prodotti entro 30 giorni dalla consegna.',
                    'default': 'Come posso aiutarti oggi? Ho ottimi offerte che ti aspettano!'
                },
                'japanese': {
                    'discount': '今日は素晴らしい割引があります！50%以上の割引を見たいですか？',
                    'shipping': '29ドル以上のご注文で送料無料。ほとんどの商品は2-3日で到着します。',
                    'payment': 'Amazon JPで利用可能なすべての支払い方法を受け付けます。',
                    'return': '商品は配送から30日以内に返品できます。',
                    'default': '今日どのようにお手伝いできますか？素晴らしいセールがお待ちしています！'
                },
                'hindi': {
                    'discount': 'मेरे पास आज शानदार छूट है! क्या आप 50% से अधिक की छूट वाले ऑफ़र देखना चाहेंगे?',
                    'shipping': '25 डॉलर से अधिक के ऑर्डर पर मुफ़्त शिपिंग। अधिकांश उत्पाद 2-3 दिनों में पहुंचते हैं।',
                    'payment': 'हम Amazon IN पर उपलब्ध सभी भुगतान विधियों को स्वीकार करते हैं।',
                    'return': 'आप डिलीवरी के 30 दिनों के भीतर उत्पादों को वापस कर सकते हैं।',
                    'default': 'मैं आज आपकी कैसे सहायता कर सकता हूँ? मेरे पास शानदार ऑफ़र इंतजार कर रहे हैं!'
                },
                'brazilian': {
                    'discount': 'Tenho ótimos descontos hoje! Gostaria de ver ofertas com mais de 50% de desconto?',
                    'shipping': 'Frete grátis em pedidos acima de R$99. A maioria dos produtos chega em 2-3 dias.',
                    'payment': 'Aceitamos todos os métodos de pagamento disponíveis na Amazon BR.',
                    'return': 'Você pode devolver produtos dentro de 30 dias após a entrega.',
                    'default': 'Como posso ajudá-lo hoje? Tenho ótimas ofertas esperando por você!'
                },
                'canadian': {
                    'discount': 'I have great discounts today! Would you like to see deals over 50% off?',
                    'shipping': 'Free shipping on orders over $35. Most products arrive within 2-3 days.',
                    'payment': 'We accept all payment methods available on Amazon Canada.',
                    'return': 'You can return products within 30 days of delivery.',
                    'default': 'How can I help you today, eh? I have great deals waiting for you!'
                },
                'australian': {
                    'discount': 'I have great discounts today! Would you like to see deals over 50% off?',
                    'shipping': 'Free shipping on orders over $39. Most products arrive within 2-3 days.',
                    'payment': 'We accept all payment methods available on Amazon AU.',
                    'return': 'You can return products within 30 days of delivery.',
                    'default': 'G\'day! How can I help you today? I have great deals waiting for you!'
                },
                'mexican': {
                    'discount': '¡Tengo excelentes descuentos hoy! ¿Le gustaría ver ofertas con más del 50% de descuento?',
                    'shipping': 'Envío gratuito en pedidos superiores a $499. La mayoría de los productos llegan en 2-3 días.',
                    'payment': 'Aceptamos todos los métodos de pago disponibles en Amazon MX.',
                    'return': 'Puede devolver los productos dentro de los 30 días posteriores a la entrega.',
                    'default': '¿Cómo puedo ayudarte hoy? ¡Tengo excelentes ofertas esperándote!'
                },
                'dutch': {
                    'discount': 'Ik heb geweldige kortingen vandaag! Wilt u deals met meer dan 50% korting zien?',
                    'shipping': 'Gratis verzending bij bestellingen boven €20. De meeste producten arriveren binnen 2-3 dagen.',
                    'payment': 'We accepteren alle betaalmethoden beschikbaar op Amazon NL.',
                    'return': 'U kunt producten binnen 30 dagen na levering retourneren.',
                    'default': 'Hoe kan ik u vandaag helpen? Ik heb geweldige deals voor u!'
                },
                'turkish': {
                    'discount': 'Bugün harika indirimlerim var! %50 indirimli teklifleri görmek ister misiniz?',
                    'shipping': '100 TL üzeri siparişlerde ücretsiz kargo. Çoğu ürün 2-3 gün içinde ulaşır.',
                    'payment': 'Amazon TR\'de mevcut tüm ödeme yöntemlerini kabul ediyoruz.',
                    'return': 'Ürünleri teslimattan sonraki 30 gün içinde iade edebilirsiniz.',
                    'default': 'Bugün size nasıl yardımcı olabilirim? Sizi harika fırsatlar bekliyor!'
                }
            };
            
            const dialectResponses = responses[currentConfig.dialect] || responses['american'];
            
            // Check for keywords
            for (const [keyword, response] of Object.entries(dialectResponses)) {
                if (lowerMessage.includes(keyword)) {
                    return response;
                }
            }
            
            return dialectResponses.default;
        }
        
        // Initialize currency converter
        updateCurrencyConverter();
    </script>
</body>
</html>
