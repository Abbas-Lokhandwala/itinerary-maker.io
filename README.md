# Itinerary-Maker.io

A responsive travel-planning web app that generates personalized, multi-day itineraries based on destination, travel dates, group size, and transportation preference.

**Backend:** [itinerary-backend](https://github.com/Abbas-Lokhandwala/itinerary-backend)

## Features
- Interactive itinerary builder (destination, dates, adults/children, transport)
- Trending-destination carousel with one-click autofill
- Day-by-day plans with morning / afternoon / evening activities
- Destination imagery and a travel-news section

## Tech stack
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 4, jQuery, Slick Carousel, Datepicker.js
- **Backend:** Node.js + Express (separate repo, linked above)
- **APIs:** OpenAI API for itinerary generation, Unsplash API for destination images
- Base theme: Tooplate Level 2095

## Run locally
Open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```
AI itinerary generation requires the itinerary-backend service to be running.

## Project structure
```
index.html   # Main page
css/         # Bootstrap, datepicker, and theme styles
js/          # jQuery, Bootstrap, carousel, and app logic
img/         # Destination and UI images
```
