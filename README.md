# Fixed Asset Tracker

Android application for RFID-based fixed asset tracking integrated with fixed RFID readers.

## Features
- **Single Scan** — Select asset from spinner, auto-fill metadata, scan & bind EPC tag to asset
- **Multi Scan** — Discover and display all nearby RFID tags with live asset info
- **Lookup** — Real-time detection of tags currently in reader range
- **History** — Full movement history (location + timestamp) for any selected asset

## Tech Stack
Android (Java) · Spring Boot · MySQL · RESTful APIs · RFID/NFC

## Setup
1. Launch app → enter fixed reader IP, port, username, password
2. App connects to reader and begins streaming tag events
