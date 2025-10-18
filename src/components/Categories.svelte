<script>
</script>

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


    .logo i {
        color: var(--secondary);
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




    .hero h1 {
        font-size: 2.8rem;
        margin-bottom: 1rem;
    }

    .hero p {
        font-size: 1.2rem;
        max-width: 700px;
        margin: 0 auto 2rem;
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

    .featured-content h3 {
        margin-bottom: 0.5rem;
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