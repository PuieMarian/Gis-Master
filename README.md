# GIS Master's Map

Interactive map of the Romanian university centres that offer a master's programme in GIS.
Click a marker, or pick a university from the list, to see the programme, address, number of
students, year, student score and a link to the faculty. The colour of each marker follows the score
(teal = lower, gold = higher, grey = no score).

Built with [OpenLayers](https://openlayers.org/) and [Vite](https://vite.dev/).

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
```

```bash
npm run build      # static site in dist/ (works from any sub-folder)
npm run preview    # serve dist/ locally
npm test           # validates the data file
```

The `dist/` folder is plain static files, so it can be hosted on GitHub Pages, Netlify or any web server.

## Edit the data

All universities live in `public/data/universities.geojson` (standard GeoJSON, coordinates in
longitude/latitude). Add a feature with these properties and it appears on the map and in the list:

| property | type | note |
| --- | --- | --- |
| `id` | string | unique, no spaces |
| `university`, `faculty`, `address`, `programme` | string | |
| `students`, `year` | integer | |
| `score` | number or `null` | 0 to 10, `null` when there is no score |
| `url` | string | must start with `https://` |
| `logo` | string, optional | must start with `https://`; hidden if it fails to load |

Run `npm test` after editing to catch mistakes such as a missing field or a point outside Romania.

## What changed from the first version

- The map now builds and runs on current Node and OpenLayers. The old project used Parcel 1 and a
  `package.json` with about 500 transitive packages listed as direct dependencies.
- Data moved out of the code into a GeoJSON file, in longitude/latitude instead of pre-projected coordinates.
- The popup is built with DOM text nodes, so no HTML from the data is ever injected. The old popup had a broken
  `<img src` tag and a stray `</a></a>`.
- The "zoom to extent" button now zooms to the universities (the old extent was passed through a projection call by mistake).
- Fixed a typo in a programme name ("Panificare" to "Planificare") and the `http://` logo that browsers block on https pages.
- Added a searchable, sortable list, a basemap switcher (OpenStreetMap, Esri topographic, Esri imagery),
  an optional graticule, a score legend and a phone layout.
- Removed the world-countries layer that depended on the public `ahocevar.com` demo GeoServer, which is not meant for production use.
