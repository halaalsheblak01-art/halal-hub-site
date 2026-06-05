# halal-hub-site
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Halal Hub | Premium Discovery Platform</title>
    <style>
        :root {
            --primary: #064e3b; /* Deep Emerald */
            --accent: #b45309; /* Warm Amber/Gold */
            --bg: #f9fafb;
            --card-bg: #ffffff;
            --text-main: #111827;
            --text-muted: #4b5563;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text-main);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background-color: var(--primary);
            color: white;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo-area h1 {
            font-size: 1.5rem;
            letter-spacing: 1px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .logo-area span {
            color: #fbbf24;
        }

        .controls {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        select {
            padding: 0.6rem 1.2rem;
            border-radius: 50px;
            border: 2px solid rgba(255,255,255,0.2);
            background-color: rgba(255,255,255,0.1);
            color: white;
            font-size: 0.9rem;
            outline: none;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        select:focus, select:hover {
            background-color: white;
            color: var(--primary);
            border-color: white;
        }

        select option {
            color: var(--text-main);
            background-color: white;
        }

        /* Hero & Search Controls */
        .hero {
            background: linear-gradient(135deg, #064e3b 0%, #022c22 100%);
            color: white;
            text-align: center;
            padding: 4rem 1rem;
        }

        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .search-container {
            max-width: 600px;
            margin: 2rem auto 0 auto;
            position: relative;
            display: flex;
            background: white;
            border-radius: 50px;
            padding: 5px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }

        .search-container input {
            width: 100%;
            padding: 1rem 1.5rem;
            border: none;
            outline: none;
            font-size: 1rem;
            border-radius: 50px;
        }

        /* Mode Switch Tabs */
        .tabs {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 2rem 0;
        }

        .tab-btn {
            padding: 0.75rem 2rem;
            border: none;
            background: #e5e7eb;
            color: var(--text-muted);
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .tab-btn.active {
            background-color: var(--primary);
            color: white;
            box-shadow: 0 4px 6px -1px rgba(6, 78, 59, 0.3);
        }

        /* Main Display Section */
        main {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem 4rem 2rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 30px;
        }

        /* Cards Design */
        .card {
            background: var(--card-bg);
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border: 1px solid #f3f4f6;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }

        .card-img {
            height: 200px;
            background-size: cover;
            background-position: center;
            position: relative;
        }

        .badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: rgba(255, 255, 255, 0.95);
            color: var(--primary);
            padding: 0.35rem 0.8rem;
            font-weight: 700;
            font-size: 0.75rem;
            border-radius: 50px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            text-transform: uppercase;
        }

        .card-content {
            padding: 1.5rem;
        }

        .card-title {
            font-size: 1.25rem;
            margin-bottom: 0.5rem;
            color: var(--text-main);
        }

        .card-meta {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 1rem;
            display: flex;
            justify-content: space-between;
        }

        .rating {
            color: #f59e0b;
            font-weight: bold;
        }

        .tag-container {
            display: flex;
            gap: 5px;
            flex-wrap: wrap;
        }

        .tag {
            font-size: 0.75rem;
            padding: 0.25rem 0.6rem;
            background: #f3f4f6;
            color: var(--text-muted);
            border-radius: 4px;
        }

        .tag.highlight {
            background: #fef3c7;
            color: var(--accent);
            font-weight: 600;
        }

        /* Empty state styling */
        .no-results {
            text-align: center;
            grid-column: 1 / -1;
            padding: 4rem 1rem;
            color: var(--text-muted);
            font-size: 1.2rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo-area">
            <h1>Halal<span>Hub</span></h1>
        </div>
        <div class="controls">
            <!-- FEATURE 1: Countries Dropdown -->
            <select id="countrySelect" onchange="filterData()">
                <option value="CA">Canada 🇨🇦</option>
                <option value="US">United States 🇺🇸</option>
                <option value="UK">United Kingdom 🇬🇧</option>
            </select>
        </div>
    </header>

    <div class="hero">
        <h2>Find Halal Spaces Near You</h2>
        <p>Verified culinary experiences and prayer amenities across the globe.</p>
        
        <div class="search-container">
            <!-- FEATURE 2: Real-time Search input -->
            <input type="text" id="searchInput" placeholder="Search by city, name, or cuisine..." oninput="filterData()">
        </div>
    </div>

    <div class="tabs">
        <button class="tab-btn active" id="btn-food" onclick="switchMode('food')">Restaurants</button>
        <!-- FEATURE 3: Prayer Rooms Finder Feature Toggle -->
        <button class="tab-btn" id="btn-prayer" onclick="switchMode('prayer')">Prayer Rooms</button>
    </div>

    <main>
        <div class="grid" id="contentGrid">
            <!-- JavaScript inserts items here dynamically -->
        </div>
    </main>

    <script>
        // Database simulation holding properties for all 3 key features
        const database = {
            food: [
                { id: 1, country: 'CA', name: 'The Sultan’s Grill', city: 'Toronto', type: 'Turkish Mediterranean', rating: '4.9', price: '$$', cert: '100% Halal Certified', img: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=600&q=80' },
                { id: 2, country: 'CA', name: 'Burgers & Co.', city: 'Vancouver', type: 'Gourmet Artisanal Burgers', rating: '4.7', price: '$', cert: 'Halal Options Available', img: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=600&q=80' },
                { id: 3, country: 'US', name: 'Zaytinya Bites', city: 'New York', type: 'Lebanese Fusion Street Food', rating: '4.8', price: '$$$', cert: '100% Halal Certified', img: 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=600&q=80' },
                { id: 4, country: 'US', name: 'Ma’s Famous Halal Chinese', city: 'Chicago', type: 'Halal Authentic Chinese', rating: '4.6', price: '$$', cert: 'HMC Verified', img: 'https://images.unsplash.com/photo-1585032226651-759b368d7246?auto=format&fit=crop&w=600&q=80' },
                { id: 5, country: 'UK', name: 'Chai & Tikka Lounge', city: 'London', type: 'Indian Desi Street Food', rating: '4.9', price: '$', cert: 'HMC Verified', img: 'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=600&q=80' },
                { id: 6, country: 'UK', name: 'The Charcoal Pit', city: 'Birmingham', type: 'Steakhouse & Grill', rating: '4.5', price: '$$$', cert: '100% Halal Certified', img: 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=600&q=80' }
            ],
            prayer: [
                { id: 1, country: 'CA', name: 'Downtown Community Musallah', city: 'Toronto', distance: '0.4 km away', amenities: ['Wudu Area', 'Sisters Section', 'Quran Available'], img: 'https://images.unsplash.com/photo-1597935258735-e254c1839188?auto=format&fit=crop&w=600&q=80' },
                { id: 2, country: 'US', name: 'Midtown Prayer Space Room 4B', city: 'New York', distance: '1.2 km away', amenities: ['Prayer Mats Provided', 'Quiet Zone'], img: 'https://images.unsplash.com/photo-1564507592333-c60657eea523?auto=format&fit=crop&w=600&q=80' },
                { id: 3, country: 'UK', name: 'Regents Park Prayer Hub', city: 'London', distance: '0.2 km away', amenities: ['Wudu Area', 'Full Mosque Adjacent', 'Sisters Section'], img: 'https://images.unsplash.com/photo-1542640244-7e672d6cef21?auto=format&fit=crop&w=600&q=80' }
            ]
        };

        let currentMode = 'food'; // Track if looking for restaurants or prayer spaces

        function switchMode(mode) {
            currentMode = mode;
            document.getElementById('btn-food').classList.toggle('active', mode === 'food');
            document.getElementById('btn-prayer').classList.toggle('active', mode === 'prayer');
            
            // Tweak placeholder search text to match contextual mode
            document.getElementById('searchInput').placeholder = mode === 'food' 
                ? "Search by city, name, or cuisine..." 
                : "Search prayer rooms by city or venue name...";
                
            filterData();
        }

        function filterData() {
            const selectedCountry = document.getElementById('countrySelect').value;
            const searchTerms = document.getElementById('searchInput').value.toLowerCase();
            const grid = document.getElementById('contentGrid');
            
            grid.innerHTML = ''; // Fresh render container clear

            // Apply filter logic across fields
            const filteredList = database[currentMode].filter(item => {
                const matchesCountry = item.country === selectedCountry;
                const matchesSearch = item.name.toLowerCase().includes(searchTerms) || 
                                      item.city.toLowerCase().includes(searchTerms) ||
                                      (item.type && item.type.toLowerCase().includes(searchTerms));
                return matchesCountry && matchesSearch;
            });

            if (filteredList.length === 0) {
                grid.innerHTML = `<div class="no-results">No verified results found matching your search options for this region.</div>`;
                return;
            }

            // Build out cards structure dynamically
            filteredList.forEach(item => {
                let cardHTML = '';
                
                if (currentMode === 'food') {
                    cardHTML = `
                        <div class="card">
                            <div class="card-img" style="background-image: url('${item.img}')">
                                <span class="badge">${item.price}</span>
                            </div>
                            <div class="card-content">
                                <h3 class="card-title">${item.name}</h3>
                                <div class="card-meta">
                                    <span>📍 ${item.city}</span>
                                    <span class="rating">★ ${item.rating}</span>
                                </div>
                                <div class="tag-container">
                                    <span class="tag highlight">${item.cert}</span>
                                    <span class="tag">${item.type}</span>
                                </div>
                            </div>
                        </div>
                    `;
                } else {
                    cardHTML = `
                        <div class="card">
                            <div class="card-img" style="background-image: url('${item.img}')">
                                <span class="badge" style="background: var(--primary); color: white;">🕌 Quiet Space</span>
                            </div>
                            <div class="card-content">
                                <h3 class="card-title">${item.name}</h3>
                                <div class="card-meta">
                                    <span>📍 ${item.city}</span>
                                    <span style="color: var(--accent); font-weight:600;">${item.distance}</span>
                                </div>
                                <div class="tag-container">
                                    ${item.amenities.map(amenity => `<span class="tag">${amenity}</span>`).join('')}
                                </div>
                            </div>
                        </div>
                    `;
                }
                grid.innerHTML += cardHTML;
            });
        }

        // Trigger loading display window initialization immediately
        window.onload = filterData;
    </script>
</body>
</html>
