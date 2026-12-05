# Sakina · سكينة

A simple home screen for Fire TV and Android TV, in English and Arabic.

- Clock, Gregorian and Hijri date
- Local weather and 7-day forecast, found automatically from the internet (or enter a city or ZIP code)
- Prayer times, the adhan at each prayer, and a short reminder 10 minutes before
- No apps on the screen until you add the ones you want
- Everything fades after 15 seconds, leaving the picture and the time left to the next prayer
- The idle screen also shows the weather and, if you turn them on, stocks, crypto and news headlines
- Stays on screen: the Fire TV screensaver does not take over (can be turned off in Settings)

Android 7.1 (Fire OS 6) or newer. [Download Sakina.apk](https://github.com/KalloudaR/sakina/releases/latest/download/Sakina.apk) · Downloader code **5206078**

## What it connects to

To find your approximate location it asks ipwho.is, geojs.io and ipapi.co, which see your IP address. Weather and
city search come from open-meteo.com. Stocks (Yahoo Finance, or CNBC), crypto (CoinGecko, or Coinbase) and news (BBC,
Al Jazeera or NPR) are off until you turn them on in Settings; nothing is asked of those services before that.
Every 6 hours or so it asks GitHub (api.github.com) whether a newer Sakina is out, and asks you before installing it.
Nothing else is sent, and there are no accounts, ads or tracking.
On the Fire TV, the Amazon home screen keeps the Home button.

## Credits

- Background: "Mosque of the Prophet Muhammad at night" by Wajahat Mahmood, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), cropped, from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mosque_of_the_Prophet_Muhammad_at_night.jpg)
- Adhan recording shared by KalloudaR
- Amiri Quran font, SIL Open Font License 1.1
- Weather data by [Open-Meteo.com](https://open-meteo.com/), CC BY 4.0
- Inspired by glass-tv-home and CleanYourTV (MIT, Copyright (c) 2026 Gathin); the daily verse list comes from that project. Its license is in THIRD-PARTY-LICENSE.txt
