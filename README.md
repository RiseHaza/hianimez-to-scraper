[Hianimez To Scraper](https://apify.com/giovannibiancia/hianimez-to-scraper?fpr=data)

# HiAnime Scraper - Extract Anime Data from HiAnime.to

[![Apify](https://img.shields.io/badge/Apify-Actor-00D4FF)](https://apify.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-blue)](https://www.python.org/)

**Powerful anime data scraper for HiAnime.to**. Extract comprehensive anime information including titles, episodes, ratings, genres, studios, and more. Perfect for building anime databases, analytics platforms, and recommendation systems.

## 💡 Before you run this scraper

[![](https://images.apifyusercontent.com/uycI7bm4MtL-seHwfCrSCWOSk3loaT8XUmj4zeG4rQI/w:1800/cb:1/aHR0cHM6Ly9iYW5hbmFsaXR5Y3MuY29tL2JhbmFuYV90aGlua2luZy5wbmc.webp)](https://bananalitycs.com/datasets?utm_actor=hianime)

Some datasets like this one are already available **ready-to-use** on
  [**bananalitycs.com**](https://bananalitycs.com/datasets?utm_actor=hianime) — download instantly or request custom delivery.

[![](https://img.shields.io/badge/🗂️%20Browse%20Datasets-bananalitycs.com-4CAF50?style=for-the-badge)](https://bananalitycs.com/datasets?utm_actor=hianime)
   
  [![](https://img.shields.io/badge/🤝%20Done%20For%20You-Custom%20Delivery-6C63FF?style=for-the-badge)](https://bananalitycs.com/done-for-you?utm_actor=hianime)

## 🚀 Quick Start

### Run on Apify Console

1. Open [Apify Console](https://console.apify.com/)
2. Search for "HiAnime Scraper"
3. Configure your filters
4. Click "Start" to begin scraping

### Example Input

```
{
  "query": "demon slayer",
  "anime_type": ["TV"],
  "status": ["Finished Airing"],
  "genres": ["Action", "Fantasy"],
  "start_date": "2024-01-01",
  "end_date": "2024-12-31"
}
```

## 📥 What Data You Get

Each anime includes detailed information:

```
{
  "url": "https://hianime.to/villainess-level-99",
  "title": "Villainess Level 99",
  "japanese_title": "悪役令嬢レベル99",
  "poster": "https://cdn.example.com/poster.jpg",
  "description": "Full anime synopsis...",
  "type": "TV",
  "episodes": "12",
  "status": "Finished Airing",
  "aired": "Jan 9, 2024 to Mar 26, 2024",
  "premiered": "Winter 2024",
  "duration": "23m",
  "quality": "HD",
  "rating": "PG-13",
  "mal_score": "7.27",
  "genres": ["Fantasy", "Romance", "Isekai"],
  "studios": ["Jumondo"],
  "producers": ["Kadokawa", "Tokyo MX"]
}
```

## 🎯 Filter Options

### Anime Type

Movie, TV, OVA, ONA, Special, Music

### Status

Finished Airing, Currently Airing, Not yet aired

### Rating

G, PG, PG-13, R, R+, Rx

### Score Range

(1) Appalling to (8) Very Good

### Season

Spring, Summer, Fall, Winter

### Language

SUB, DUB, SUB & DUB

### 40+ Genres

Action, Adventure, Comedy, Drama, Fantasy, Horror, Isekai, Romance, Sci-Fi, and more

### Date Filters

Filter by release date range (YYYY-MM-DD format)

## ✨ Features

- **🔍 Advanced Filtering** - 8+ filter parameters for precise results
- **📊 Complete Data** - Scrapes full anime details from detail pages
- **🔄 Automatic Pagination** - Handles multiple result pages automatically
- **⚡ Fast & Reliable** - Efficient scraping with error handling
- **💾 Structured Output** - Clean JSON format ready for databases
- **🎬 Rich Metadata** - MAL scores, studios, producers, genres, and more

## 📖 How It Works

1. **Filter Setup** - Configure search filters (type, genre, date, etc.)
2. **URL Collection** - Gathers all anime URLs from filter pages
3. **Detail Scraping** - Visits each anime page to extract complete data
4. **Data Output** - Returns structured JSON for all anime found

## 💡 Use Cases

### Anime Database

Build comprehensive anime catalogs with metadata for websites and apps

### Recommendation Engine

Collect training data for ML-based anime recommendation systems

### Market Analysis

Analyze anime trends, popular genres, and seasonal patterns

### Content Aggregation

Aggregate anime listings for comparison or streaming platforms