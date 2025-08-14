## Guidance for contributors and maintainers.

### Project Structure

`masjid_scraper.py` — main Selenium scraper.

`clean_masjid_data.py` — optional cleaner.

`requirements.txt` — dependencies.

`masjid_data/` — generated CSVs (gitignored).

`masjid_images/` — downloaded images (gitignored).

### Key Components

* Search orchestration for Srinagar queries.

* Parsers for names, addresses, coordinates, amenities.

* Image downloader for first profile image when available.

* Error handling with gentle rate limiting.

### Local Dev Tips

* Use small test runs to avoid rate limits.

* Log errors to a file for debugging.

* Keep Chromedriver version aligned with Chrome updates.