# MINE-KAVACH

Fog-visibility safety system for mine vehicles, built for Smart India Hackathon 2026 (NMDC Limited problem statement).

**Status:** In development

## Overview

Dense fog and dust in mines reduce visibility and increase the risk of vehicle accidents. MINE-KAVACH aims to give drivers and control rooms reliable awareness when visibility is poor.

## Architecture

- **Edge compute:** ESP32-S3
- **Vision:** OV7670 camera interface
- **Sensing:** sensor fusion across onboard sensors
- **Communication:** LoRa as a fallback link
- **Dashboard:** Flask backend with a Leaflet.js live map

## Current progress

- Core system is nearly complete, with most modules built and integrated
- A few hardware components are not working reliably yet, and debugging is ongoing

## Planned next

- Complete camera and sensor integration
- Test LoRa fallback communication
- Finish the dashboard and connect live data

## Team

1. Daksh Goyal
2. Shivansh Prakash Srivastava
3. Thahseen NV (GitHub: [@thahseennv](https://github.com/thahseennv))
5. Riya Kumari
6. Saurav Kumar
7. Bharat Kumar
