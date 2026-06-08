# Bangkok Restaurant Ranking App 🍽

AI-powered restaurant recommendation web app for Bangkok dining areas.

## Live Demo
> Deploy to Vercel to get your URL

## Features
- 🏆 Top 3 recommendations with AI-generated insights
- 📋 Top 10 full ranking list
- 📍 Filter by area: Asok · Siam · Ari · Thonglor · Phrom Phong
- 📊 Data-driven scoring formula
- 📱 Responsive design

## Scoring Formula
```
score = (rating × 18) + (ln(reviewCount + 1) × 4) + (travelConvenience × 2)
```

## Data Source
- 92 restaurants across 5 Bangkok areas
- Collected from Google Maps & Wongnai
- Cleaned and validated in Clean_data.xlsx

## Tech Stack
- Pure HTML + CSS + Vanilla JavaScript
- No backend required
- Deployed via Vercel
