## getPark
 - **input** 
   - Park Code (site_name) - e.g. CUMBBASO
   - `curl http://localhost:4242/server/getPark/\?code\="CUMBBASO"`
 - **returns**
   - 'id': `CUMBBASO` - String,
   - 'siteName': `Cumberland Basin (South)` - String,
   - 'geoPoint': `[51.44592039409253,-2.6235669247424855]` - Array,
   - 'geoShape': `{"type": "MultiPolygon", "coordinates":[[[[]]]]}` - Object