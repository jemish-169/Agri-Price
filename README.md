# Agri Price

Compare crop prices across Gujarat’s market yards. Pick a crop to see where it sold and at what price, or open a market to see the day’s low and high prices for each crop.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Get_the_app-202124?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.elite.agriprice)

## Finding a market

Allow location access during setup to see nearby yards and their distances. You can also choose markets from the full list if you prefer to keep location access off. Home shows the latest reported prices for the crops and markets you follow.

## Price history

- Choose a date from the past 100 days to check prices for a crop or market.
- Open a crop at a particular yard to compare its minimum and maximum prices over 7, 30, 60 or 100 days.
- Revisit previously loaded prices offline. Check the sale date to see how recent a price is.

## Where the prices come from

A Python job collects published market prices and writes them to Supabase. The database keeps the latest 100 days of records. The Android app saves recent results in Room so they remain available between updates.

```mermaid
flowchart LR
    A[Market reports] --> B[Python import] --> C[Supabase]
    C --> D[Price repository]
    D <--> E[Room cache]
    D --> F[ViewModel] --> G[Market and crop screens]
```

## Android development

The app uses Kotlin, Jetpack Compose and Navigation 3. ViewModels manage screen state, Koin supplies dependencies and DataStore saves preferences. AdMob serves native ads with a banner fallback.

## Testing and performance

Tests cover market selection, price formatting and database upgrades. Jetpack Macrobenchmark measures startup, scrolling on Home and opening a detail screen.

| Area | Tools |
| --- | --- |
| Screen tests | Roborazzi captures screenshots on Robolectric for visual comparisons. |
| Test coverage | Kover reports which code the tests exercise. |
| Startup and scrolling | Baseline Profiles precompile frequently used code. JankStats flags slow frames in debug builds. |
| Debugging | LeakCanary detects memory leaks. Chucker also lets developers inspect network requests in debug builds. |
| Production monitoring | Firebase Crashlytics records crashes and handled errors. Firebase Performance Monitoring measures startup and network request times. |

## Screenshots

<table><tr>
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
