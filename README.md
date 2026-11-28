# 15-Minute City Explorer

A browser-based spatial analysis tool that shows what people can reach within 15 minutes on foot or by bicycle in Malaysian cities.

**Live tool:** https://noradila-vcal.github.io/15min-city/

Part of the **Virtual City Analytics Lab**, GRiSP Research Group, Universiti Teknologi Malaysia.
Developed by Dr. Noradila Rusli.

## What it does

- Click any point on the map to see its 15-minute coverage area, shaded by 0–5, 5–10 and 10–15 minutes along the real street network.
- Choose walking (4.8 km/h), slow walking (3.6 km/h) or cycling (15 km/h).
- Checks 9 daily needs: groceries and markets, eateries, health care, schools and learning, parks and recreation, public transport, places of worship, public services and banking.
- Lists every public amenity and service within reach, with travel times and a Google Maps link to check each route.
- Street network measures: coverage area, pedshed ratio, intersection density and reachable street length.
- Compare several locations side by side.
- Export CSV tables, GeoJSON layers for GIS, and print-ready PNG maps with title, legend, scale bar and north arrow.

## Cities

Kuala Lumpur, Petaling Jaya, Shah Alam, Putrajaya, Cyberjaya, George Town, Ipoh, Johor Bahru, Iskandar Puteri, Skudai (UTM), Melaka, Seremban, Kuantan, Kota Bharu, Kuala Terengganu, Alor Setar, Kota Kinabalu and Kuching. Any other location can be analysed by moving the map.

## Method

Streets, paths and amenities are downloaded live from OpenStreetMap through the Overpass API. Travel time is the shortest path along the street network (Dijkstra's algorithm). The coverage area includes 50 m on either side of each reachable street. All analysis runs in the browser; no data is stored.

Results depend on how complete OpenStreetMap is for the area. Slope, traffic, crossings, shade and footpath quality are not modelled.

## Data credits

Map data © OpenStreetMap contributors (ODbL). Basemaps © Esri and OpenStreetMap contributors. Map library: Leaflet.
