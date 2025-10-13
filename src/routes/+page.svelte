<script lang="ts">
    export let data;
</script>
<header>
    <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <i class="fas fa-compass"></i>
                    <span>G-Bambe</span>
                </div>
                <div class="nav-links">
                    <a href="#">Home</a>
                    <a href="#">Explore</a>
                    <a href="#">Road Trips</a>
                    <a href="#">Events</a>
                    <a href="#">Community</a>
                </div>
                <div class="nav-actions">
                    <button class="btn btn-outline">Log In</button>
                    <button class="btn btn-primary">Sign Up</button>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>Find Your Next Adventure</h1>
            <p>Discover hidden gems, plan road trips, find local events, and connect with fellow explorers in your area.</p>
            <div class="search-bar">
                <input type="text" placeholder="Search for activities, places, or events...">
                <button><i class="fas fa-search"></i></button>
            </div>
        </div>
    </section>

    <!-- Map Section -->
    <section class="map-section">
        <div class="container">
            <div class="map-container">
                <div class="map-header">
                    <div class="section-title">
                        <h2>Explore Nearby Adventures</h2>
                        <p>Discover fun spots and hidden gems in your area</p>
                    </div>
                    <div class="map-filters">
                        <button class="filter-btn active" data-filter="all">All</button>
                        <button class="filter-btn" data-filter="hiking">Hiking</button>
                        <button class="filter-btn" data-filter="camping">Camping</button>
                        <button class="filter-btn" data-filter="swimming">Swimming</button>
                        <button class="filter-btn" data-filter="food">Food & Drink</button>
                        <button class="filter-btn" data-filter="events">Events</button>
                    </div>
                </div>
                <div id="map"></div>
                <div class="map-controls">
                    <div class="location-search">
                        <input type="text" id="location-input" placeholder="Enter a location...">
                        <button class="btn btn-primary" id="location-search-btn">
                            <i class="fas fa-search"></i> Search
                        </button>
                    </div>
                    <button class="btn btn-outline" id="use-location-btn">
                        <i class="fas fa-location-arrow"></i> Use My Location
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="section">
        <div class="container">
            <div class="section-title">
                <h2>Explore by Category</h2>
                <p>Find exactly what you're looking for with our curated categories</p>
            </div>
            <div class="categories">
                <div class="category-card">
                    <div class="category-icon" style="background-color: #4A90E2;">
                        <i class="fas fa-hiking"></i>
                    </div>
                    <div class="category-content">
                        <h3>Hiking & Nature</h3>
                        <p>Discover trails, parks, and scenic spots</p>
                    </div>
                </div>
                <div class="category-card">
                    <div class="category-icon" style="background-color: #50C878;">
                        <i class="fas fa-campground"></i>
                    </div>
                    <div class="category-content">
                        <h3>Camping</h3>
                        <p>Find the perfect campsite for your next trip</p>
                    </div>
                </div>
                <div class="category-card">
                    <div class="category-icon" style="background-color: #FF6B6B;">
                        <i class="fas fa-music"></i>
                    </div>
                    <div class="category-content">
                        <h3>Concerts & Events</h3>
                        <p>See what's happening near you</p>
                    </div>
                </div>
                <div class="category-card">
                    <div class="category-icon" style="background-color: #9B59B6;">
                        <i class="fas fa-ice-cream"></i>
                    </div>
                    <div class="category-content">
                        <h3>Food & Drink</h3>
                        <p>Local favorites and hidden gems</p>
                    </div>
                </div>
                <div class="category-card">
                    <div class="category-icon" style="background-color: #3498DB;">
                        <i class="fas fa-car"></i>
                    </div>
                    <div class="category-content">
                        <h3>Road Trips</h3>
                        <p>Plan your next adventure on the road</p>
                    </div>
                </div>
                <div class="category-card">
                    <div class="category-icon" style="background-color: #1ABC9C;">
                        <i class="fas fa-users"></i>
                    </div>
                    <div class="category-content">
                        <h3>Community</h3>
                        <p>Connect with fellow explorers</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Featured Section -->
    <section class="section featured">
        <div class="container">
            <div class="section-title">
                <h2>Featured Adventures</h2>
                <p>Handpicked experiences for your next outing</p>
            </div>
            <div class="featured-grid">
                <div class="featured-card">
                    <div class="featured-image" style="background-image: url('https://images.unsplash.com/photo-1551632811-561732d1e306?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60');"></div>
                    <div class="featured-content">
                        <h3>Sunset Hike at Eagle Peak</h3>
                        <div class="featured-meta">
                            <span><i class="fas fa-map-marker-alt"></i> 15 miles away</span>
                            <span><i class="fas fa-star"></i> 4.8 (124)</span>
                        </div>
                        <p>A moderate 3-mile hike with breathtaking views of the valley at sunset.</p>
                        <div class="featured-tags">
                            <span class="tag">Hiking</span>
                            <span class="tag">Nature</span>
                            <span class="tag">Photography</span>
                        </div>
                    </div>
                </div>
                <div class="featured-card">
                    <div class="featured-image" style="background-image: url('https://images.unsplash.com/photo-1537565266759-34bbc16be345?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60');"></div>
                    <div class="featured-content">
                        <h3>Hidden Waterfall Swimming Hole</h3>
                        <div class="featured-meta">
                            <span><i class="fas fa-map-marker-alt"></i> 8 miles away</span>
                            <span><i class="fas fa-star"></i> 4.9 (87)</span>
                        </div>
                        <p>A secluded waterfall with a natural swimming pool, perfect for a summer day.</p>
                        <div class="featured-tags">
                            <span class="tag">Swimming</span>
                            <span class="tag">Hidden Gem</span>
                            <span class="tag">Waterfall</span>
                        </div>
                    </div>
                </div>
                <div class="featured-card">
                    <div class="featured-image" style="background-image: url('https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60');"></div>
                    <div class="featured-content">
                        <h3>Downtown Food & Art Walk</h3>
                        <div class="featured-meta">
                            <span><i class="fas fa-map-marker-alt"></i> 2 miles away</span>
                            <span><i class="fas fa-star"></i> 4.7 (203)</span>
                        </div>
                        <p>Explore local art galleries and taste the best food the city has to offer.</p>
                        <div class="featured-tags">
                            <span class="tag">Food</span>
                            <span class="tag">Art</span>
                            <span class="tag">Walking</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section class="section">
        <div class="container">
            <div class="section-title">
                <h2>How G-Bambe Works</h2>
                <p>Find, plan, and enjoy your next adventure in three simple steps</p>
            </div>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Discover</h3>
                    <p>Browse activities, hidden gems, and events based on your location and interests.</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Plan</h3>
                    <p>Create your itinerary, book tickets, or rent a car for your road trip.</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Connect</h3>
                    <p>Join like-minded explorers or share your experiences with the community.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="section testimonials">
        <div class="container">
            <div class="section-title">
                <h2>What Our Explorers Say</h2>
                <p>Real experiences from our community</p>
            </div>
            <div class="testimonial-grid">
                <div class="testimonial-card">
                    <div class="testimonial-content">
                        "G-Bambe helped me discover so many amazing places right in my own city that I never knew existed. The hiking trails section is my favorite!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">JS</div>
                        <div>
                            <h4>Jamie Smith</h4>
                            <p>Adventure Enthusiast</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-content">
                        "As someone new to the area, G-Bambe has been invaluable for meeting people and finding fun things to do. The community features are fantastic!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">AR</div>
                        <div>
                            <h4>Alex Rivera</h4>
                            <p>Photographer</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-content">
                        "The road trip planning feature saved our vacation! We found incredible stops along the way that we would have completely missed otherwise."
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">TP</div>
                        <div>
                            <h4>Taylor Park</h4>
                            <p>Travel Blogger</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
        <div class="container">
            <h2>Ready for Your Next Adventure?</h2>
            <p>Join thousands of explorers discovering new experiences every day</p>
            <button class="btn btn-primary" style="background-color: white; color: var(--primary);">Get Started Today</button>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>G-Bambe</h3>
                    <p>Your gateway to spontaneous adventure and meaningful connections with fellow explorers.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-pinterest"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Explore</h3>
                    <ul class="footer-links">
                        <li><a href="#">Hiking Trails</a></li>
                        <li><a href="#">Camping Sites</a></li>
                        <li><a href="#">Road Trips</a></li>
                        <li><a href="#">National Parks</a></li>
                        <li><a href="#">Hidden Gems</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Events</h3>
                    <ul class="footer-links">
                        <li><a href="#">Concerts</a></li>
                        <li><a href="#">Festivals</a></li>
                        <li><a href="#">Workshops</a></li>
                        <li><a href="#">Sports Events</a></li>
                        <li><a href="#">Community Meetups</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Support</h3>
                    <ul class="footer-links">
                        <li><a href="#">Help Center</a></li>
                        <li><a href="#">Contact Us</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                        <li><a href="#">Community Guidelines</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 G-Bambe. All rights reserved.</p>
            </div>
        </div>
    </footer>
<style>
            :root {
            --primary: #4A90E2;
            --primary-dark: #3A7BC8;
            --secondary: #50C878;
            --accent: #FF6B6B;
            --light: #F8F9FA;
            --dark: #343A40;
            --gray: #6C757D;
            --light-gray: #E9ECEF;
            --border-radius: 12px;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Open Sans', sans-serif;
            color: var(--dark);
            background-color: var(--light);
            line-height: 1.6;
        }

        h1, h2, h3, h4, h5 {
            font-family: 'Poppins', sans-serif;
            font-weight: 600;
            margin-bottom: 1rem;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header Styles */
        header {
            background-color: white;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
        }

        .logo i {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: var(--transition);
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-actions {
            display: flex;
            gap: 1rem;
        }

        .btn {
            padding: 0.6rem 1.2rem;
            border-radius: var(--border-radius);
            font-weight: 500;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            font-family: 'Poppins', sans-serif;
        }

        .btn-primary {
            background-color: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background-color: var(--primary-dark);
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background-color: var(--primary);
            color: white;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 4rem 0;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }

        .search-bar {
            display: flex;
            max-width: 700px;
            margin: 0 auto;
            background: white;
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        .search-bar input {
            flex: 1;
            padding: 1rem;
            border: none;
            outline: none;
            font-size: 1rem;
        }

        .search-bar button {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 0 1.5rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .search-bar button:hover {
            background-color: #ff5252;
        }

        /* Map Section */
        .map-section {
            padding: 3rem 0;
            background-color: white;
        }

        .map-container {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .map-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .map-filters {
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 0.5rem 1rem;
            background-color: var(--light-gray);
            border: none;
            border-radius: 20px;
            cursor: pointer;
            transition: var(--transition);
            font-size: 0.9rem;
        }

        .filter-btn.active {
            background-color: var(--primary);
            color: white;
        }

        .filter-btn:hover:not(.active) {
            background-color: #d1d7dd;
        }

        #map {
            height: 500px;
            width: 100%;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            z-index: 1;
        }

        .map-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 1rem;
        }

        .location-search {
            display: flex;
            gap: 0.5rem;
        }

        .location-search input {
            padding: 0.5rem 1rem;
            border: 1px solid var(--light-gray);
            border-radius: var(--border-radius);
            width: 250px;
        }

        /* Categories Section */
        .section {
            padding: 4rem 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 2.5rem;
        }

        .section-title h2 {
            font-size: 2.2rem;
            color: var(--dark);
        }

        .section-title p {
            color: var(--gray);
            max-width: 600px;
            margin: 0 auto;
        }

        .categories {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .category-card {
            background: white;
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            cursor: pointer;
        }

        .category-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.12);
        }

        .category-icon {
            height: 120px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: white;
        }

        .category-content {
            padding: 1.5rem;
        }

        .category-content h3 {
            margin-bottom: 0.5rem;
        }

        /* Featured Section */
        .featured {
            background-color: var(--light-gray);
        }

        .featured-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.5rem;
        }

        .featured-card {
            background: white;
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            cursor: pointer;
        }

        .featured-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.12);
        }

        .featured-image {
            height: 200px;
            background-size: cover;
            background-position: center;
        }

        .featured-content {
            padding: 1.5rem;
        }

        .featured-content h3 {
            margin-bottom: 0.5rem;
        }

        .featured-meta {
            display: flex;
            justify-content: space-between;
            color: var(--gray);
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .featured-tags {
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
            margin-top: 1rem;
        }

        .tag {
            background-color: var(--light-gray);
            padding: 0.3rem 0.7rem;
            border-radius: 20px;
            font-size: 0.8rem;
        }

        /* How It Works */
        .steps {
            display: flex;
            justify-content: space-between;
            max-width: 900px;
            margin: 0 auto;
            text-align: center;
        }

        .step {
            flex: 1;
            padding: 0 1.5rem;
        }

        .step-number {
            width: 50px;
            height: 50px;
            background-color: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
            font-weight: bold;
            font-size: 1.2rem;
        }

        /* Testimonials */
        .testimonials {
            background-color: var(--light-gray);
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.5rem;
        }

        .testimonial-card {
            background: white;
            border-radius: var(--border-radius);
            padding: 2rem;
            box-shadow: var(--shadow);
        }

        .testimonial-content {
            font-style: italic;
            margin-bottom: 1.5rem;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: var(--light-gray);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: var(--primary);
        }

        /* CTA Section */
        .cta {
            background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
            color: white;
            text-align: center;
            padding: 4rem 0;
        }

        .cta h2 {
            font-size: 2.2rem;
            margin-bottom: 1rem;
        }

        .cta p {
            max-width: 600px;
            margin: 0 auto 2rem;
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 4rem 0 2rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-column h3 {
            color: white;
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: #adb5bd;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: white;
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 36px;
            height: 36px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: var(--transition);
        }

        .social-links a:hover {
            background-color: var(--primary);
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #adb5bd;
            font-size: 0.9rem;
        }

        /* Mobile Responsiveness */
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                gap: 1rem;
            }

            .nav-links {
                gap: 1rem;
            }

            .hero h1 {
                font-size: 2.2rem;
            }

            .steps {
                flex-direction: column;
                gap: 2rem;
            }

            .search-bar {
                flex-direction: column;
            }

            .search-bar input, .search-bar button {
                width: 100%;
            }

            .map-header {
                flex-direction: column;
                align-items: flex-start;
            }

            .map-controls {
                flex-direction: column;
                gap: 1rem;
                align-items: flex-start;
            }

            .location-search input {
                width: 100%;
            }

            #map {
                height: 400px;
            }
        }
</style>