# Usage

## Step-by-step running instructions and outputs.

## Run Scraper

_bash_

`python masjid_scraper.py`

## What it does:

Opens Google Maps, searches Srinagar masjids, extracts name, address (if available), latitude, longitude, amenities, and downloads a profile image when present.

Saves timestamped CSVs to `masjid_data/` and images to `masjid_images/`

Example outputs:

`masjid_data/srinagar_masjids_comprehensive_YYYYMMDD_HHMMSS.csv`

`masjid_images/<Masjid_Name>.jpg`