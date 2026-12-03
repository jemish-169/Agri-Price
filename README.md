# Agri-price

## Features

### Android App

- **Offline-first architecture**: Reduces network calls by caching market and crop data locally using Room database.
- **Home**: Shows recently sold prices for selected markets and crops.
- **Crop**: Selecting a crop shows markets with min/max prices of last sold in each market.
- **Market**: Selecting a market displays all sold crops with min/max prices of last updated date.
- **Date filtering**: Users can view data of past 100 days in both crop and market sections.
- **Price trend graph**: Users can visualize min and max price trends for a selected crop in a selected market using graphs for the last 7, 30, 60, and 100 days.
- **Settings**: Users can reselect their preferences and switch the app theme.

### Backend & Database

- **Data pipeline**: A Python script periodically collects crop pricing data from public sources, processes it, and pushes it to Supabase.
- **Centralized storage**: Supabase acts as the single source of truth for all crop names, market names, and price entries.
- **Data handling**: Only the latest 100 days of data are retained, and unused crop or market records are automatically removed.

## Technology Stack

- **Android-App**:
  - **Android (Kotlin)** – Native Android development using Jetpack Compose  
  - **Jetpack Compose** – Declarative UI toolkit for clean, efficient layouts  
  - **Coroutines** – Managing background tasks smoothly  
  - **Koin** – Lightweight Dependency injection  
  - **MVVM + Clean Architecture** – Ensures a scalable, maintainable, and test-friendly codebase  
  - **Material Design** – Follows Google’s UI/UX guidelines for intuitive design  
  - **Animations** – Enhances user experience with meaningful transitions and effects
  - **Room Database** – For offline first approach and serving cached data on failure
  - **Navigation-3** – Navigation between modules with Back-stack ownership
  - **Jetpack-DataStore** – Flow based user preference saving

- **Backend**:
  - **Python** – Getting data from public data-sources and updating database

- **Database & Cloud**:
  - **Supabase** – Backend-as-a-service for Database, Single source of truth  

## Screenshots


<table>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_01.webp" width="250" alt="Agri Price Google Play screenshot 1"/></td>
    <td align="center"><img src="assets/play-store/screenshot_02.webp" width="250" alt="Agri Price Google Play screenshot 2"/></td>
    <td align="center"><img src="assets/play-store/screenshot_03.webp" width="250" alt="Agri Price Google Play screenshot 3"/></td>
    <td align="center"><img src="assets/play-store/screenshot_04.webp" width="250" alt="Agri Price Google Play screenshot 4"/></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_05.webp" width="250" alt="Agri Price Google Play screenshot 5"/></td>
    <td align="center"><img src="assets/play-store/screenshot_06.webp" width="250" alt="Agri Price Google Play screenshot 6"/></td>
    <td align="center"><img src="assets/play-store/screenshot_07.webp" width="250" alt="Agri Price Google Play screenshot 7"/></td>
  </tr>
</table>
