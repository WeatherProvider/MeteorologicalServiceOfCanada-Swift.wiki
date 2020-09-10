1. Determine whether to use English or French
2. Get weather observation stations at:
   - English: https://collaboration.cmc.ec.gc.ca/cmc/cmos/public_doc/msc-data/citypage-weather/site_list_en.geojson
   - French: https://collaboration.cmc.ec.gc.ca/cmc/cmos/public_doc/msc-data/citypage-weather/site_list_fr.geojson
3. Determine the nearest observation station.
4. Construct the current condition URL using the province code and station code of the nearest observation station

- URL: `https://dd.weather.gc.ca/citypage_weather/xml/{PROVINCE}/{STATION}_{LANG}.xml`.
- Example: `https://dd.weather.gc.ca/citypage_weather/xml/BC/s0000002_e.xml`.