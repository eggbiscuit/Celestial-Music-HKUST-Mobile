# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**28星宿天体音乐生成器 (28 Mansions Celestial Music Generator)** - A cross-disciplinary system that combines traditional Chinese astronomy (28 Mansions, Twelve Zodiac Signs, Solar Terms) with modern AI music generation. The system calculates astronomical positions based on time/location input and generates music reflecting traditional Five Elements (五行) theory and seasonal characteristics.

## Development Commands

### Starting the Server
```bash
uvicorn backend_app:app --reload
# Server runs on http://localhost:8000
```

### API Documentation
- Interactive API docs: http://localhost:8000/docs
- Health check: http://localhost:8000/api/health

### Testing
```bash
pytest
```

### Code Quality
```bash
# Format code
black .

# Lint code
flake8
```

## Architecture Overview

### Core Flow (3 Processing Modes)

The system uses **solar longitude (太阳黄经)** as the central astronomical parameter, calculated via Astropy, then branches into three modes:

1. **Music Generation Mode** (`mode=music`):
   - Solar longitude → Match 12 Zodiac Signs (十二星次) → Determine Solar Term (节气) → Generate music prompt → Call external music API

2. **Mansions Display Mode** (`mode=mansions`):
   - Solar longitude → Match 12 Zodiac Signs → Retrieve associated 28 Mansions (二十八星宿)

3. **Visualization Mode** (`mode=visualization`):
   - Solar longitude → Prepare data for Three.js rendering of ecliptic/zodiac signs/mansions

### Module Structure

**`backend_app.py`** - FastAPI application with three main endpoints:
- `/api/mansion` - Unified endpoint supporting all three modes
- `/api/astronomy/calculate` - Calculate astronomical data for given time/location
- `/api/generate_music` & `/api/music/generate` - Music generation endpoints

**`modules/astronomy.py`** - Astronomical calculations:
- `get_sun_position()` - Calculates solar ecliptic longitude using Astropy
- `match_zodiac_sign_interval()` - Maps longitude to one of 12 zodiac signs (玄枵, 娵訾, etc.)
- `determine_solar_term()` - Determines precise solar term based on longitude (uses standard 15° intervals)
- `TWELVE_ZODIAC_SIGNS` - Maps each zodiac sign to longitude range, solar terms, and associated mansions
- Lunar-to-solar calendar conversion via `zhdate` library

**`modules/wuxing.py`** - Five Elements mapping:
- Maps 28 mansions to elements: Wood (东青龙), Fire (南朱雀), Metal (西白虎), Water (北玄武)

**`modules/mapping.py`** - Element-to-music parameter mapping:
- `ELEMENT_MUSIC_MAP` - Maps each element to instruments, modes, moods, tempo ranges
- `get_solar_term_music_config()` - Returns Traditional Chinese Orchestra + Pentatonic configuration

**`modules/generation.py`** - External music API integration:
- Calls `https://yue-inst.ngrok.app/generate` with prompt/duration/style
- Handles timeouts, retries, and error responses
- Returns download URLs for generated music

### Frontend Pages

- `static/time-selector.html` - Sundial-style time selection interface
- `static/location-selector.html` - 3D Earth for location selection
- `static/sphere.html` / `static/solar.html` - Solar term music visualization
- `static/starmap.html` - 28 Mansions star map visualization
- `static/stellarium_web_engine.html` - Stellarium integration for astronomical visualization

## Key Technical Details

### Astronomical Calculations
- Uses **Astropy** for precise solar position calculations in geocentric true ecliptic coordinates
- Solar longitude (0-360°) is the primary calculation output
- Supports both lunar (农历) and solar (公历) calendar input via `zhdate` library
- Time handling: Input time → Optional lunar-to-solar conversion → UTC timestamp → Astropy calculation

### 12 Zodiac Signs System
The system divides the ecliptic into 12 unequal segments (星次), each associated with:
- Longitude range (e.g., 玄枵: 300-330°)
- Two solar terms (e.g., 小寒/大寒)
- Related mansions from the 28 Mansions system

### Solar Terms Precision
`determine_solar_term()` provides **descriptive** output like "春分后期" (late Spring Equinox) or "接近清明" (approaching Qingming), not just discrete term names. This is based on precise distance calculations from standard 24 solar term longitudes.

### Music Generation
- Default configuration: "Traditional Chinese Orchestra" + "Pentatonic" mode
- Duration customizable (15-180 seconds, default 45s)
- Prompts include solar term characteristics, zodiac influence, and duration specifications
- External API may timeout for longer durations; retry logic implemented

## Data Models

### TimeSelection
```python
{
    "year": int,
    "month": int,
    "day": int,
    "hour": int,
    "is_lunar": bool  # Triggers lunar-to-solar conversion
}
```

### LocationSelection
```python
{
    "latitude": float,
    "longitude": float,
    "address": str (optional)
}
```

## Important Implementation Notes

### When modifying astronomical calculations:
- Always use Astropy's `geocentrictrueecliptic` coordinate system for solar longitude
- Be careful with 0/360° boundary crossing in zodiac sign matching (see `match_zodiac_sign_interval()`)
- Solar term determination uses precise longitude, not just zodiac sign ranges

### When modifying music generation:
- External music API is at `https://yue-inst.ngrok.app` - this may change or be unavailable
- Timeout is set to 120 seconds; longer durations may require adjustment
- Music prompts should follow format: `{style}, {solar term characteristics}, {duration} seconds duration`

### When adding new endpoints:
- Use consistent response format with `success`, `timestamp`, and mode-specific data
- Include both new field names and legacy compatibility fields (e.g., `mansion`, `element`)
- Add comprehensive logging with emoji prefixes for readability (🚀 ☀️ 🌟 🎵 etc.)

## Frontend-Backend Integration

The frontend expects specific response fields:
- `sun_ecliptic_lon` or `ecliptic_longitude` - Solar longitude in degrees
- `zodiac_sign` - One of the 12 zodiac sign names
- `solar_term` - Descriptive solar term string
- `mansions_in_zodiac` - Array of mansion names
- `music_prompt` - Generated prompt for music API (music mode only)

## Dependencies

Critical dependencies:
- **astropy** 5.3.4 - All astronomical calculations
- **fastapi** 0.104.1 - Web framework
- **zhdate** (implicit) - Lunar calendar conversion
- **requests** 2.31.0 - External music API calls

External service dependency:
- Music generation API: `https://yue-inst.ngrok.app/generate`
