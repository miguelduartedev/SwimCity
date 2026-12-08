<p align="center">
  <img src="assets/icon.png" width="104" height="104" alt="SwimCity app icon" />
</p>

<h1 align="center">SwimCity</h1>
<p align="center"><em>Find your next swimming spot.</em></p>
<p align="center">Discover Helsinki's beaches, compare available swimming conditions and explore the coastline with municipal open data.</p>
<p align="center">React Native · Expo · TypeScript · TanStack Query · Zustand</p>
<p align="center"><strong><a href="https://swimcity-web.vercel.app/">Explore Helsinki beaches →</a></strong><br /><sub>Web application · iOS and Android development targets</sub></p>

<p align="center"><strong>Illustrative summer conditions — not live observations</strong></p>
<p align="center">
  <a href="docs/showcase/explore.webp"><img src="docs/showcase/explore.webp" width="30%" alt="Explore map of Helsinki with illustrative water temperatures and a temperature legend" /></a>
  <a href="docs/showcase/list.webp"><img src="docs/showcase/list.webp" width="30%" alt="Beach comparison list with sample temperatures, algae observations and update times" /></a>
  <a href="docs/showcase/details.webp"><img src="docs/showcase/details.webp" width="30%" alt="Mustikkamaa beach details with sample observations, directions and a save action" /></a>
</p>
<p align="center"><sub>Discover · Compare · Investigate<br />Edited portfolio captures with sample data. <a href="docs/showcase/README.md">Image credits and original captures</a>.</sub></p>

> SwimCity is a personal project, not an official safety service. Its calculated condition summaries do not establish that swimming is safe. Always consult current municipal guidance and local notices.

## Why SwimCity?

I built SwimCity to make it easier to find swimming spots around Helsinki, check water temperatures and see when algae was last reported.

It brings the city's open data into one place, with native maps on mobile, Leaflet on the web and directions to beaches. The project also explores how incomplete, seasonal public data can be presented clearly in a useful everyday application.

## The swimming experience

| | |
| --- | --- |
| **Discover** | Explore interactive maps and searchable beach listings. Request your location when you want to find nearby spots. |
| **Compare** | Sort beaches by reported temperature, distance or calculated conditions; see water-quality and algae observations where available. |
| **Know before you go** | View beach photos, available facilities, accessibility information, lifeguard-season details, notices and directions. |
| **Make it yours** | Save favourite beaches locally, with system-aware light and dark appearance and clear loading, empty and error states. |

## Working with real-world open data

Municipal observations are not continuous, and Helsinki's monitoring is seasonal. SwimCity keeps the source and timestamp of individual signals, distinguishes missing measurements from request failures and calculates condition summaries using the available evidence.

The freshness model used for condition calculations and current map temperatures is:

| Observation age | Freshness |
| --- | --- |
| Up to 24 hours | Fresh |
| More than 24 hours through 72 hours | Aging |
| More than 72 hours | Stale |
| No observation | Missing |

Expired signals do not qualify as current in these calculations. Some list and detail fields can still display older source readings, so their values should not be assumed to be current. A recent timestamp is not a safety guarantee.

The calculated categories are **Good**, **Caution**, **Avoid** and **Unknown**. Adverse current signals take precedence; insufficient evidence does not justify a favourable classification. An algae-based quality estimate is explicitly distinguished from reported water quality and is not a laboratory measurement.

During June–August the map uses condition-based marker colours; outside that period it uses a water-temperature scale. The development fixture mode is explicit and never silently replaces live results.

[Read the condition and freshness policy, including known limitations](docs/conditions-and-freshness.md) · [Data sources and attribution](docs/data-sources.md)

## Design and engineering

SwimCity shares its navigation, components and domain logic across mobile and web, while using a renderer appropriate to each platform. The interface uses deep navy, aquatic teal, semantic status colours and textual labels rather than relying on colour alone.

```mermaid
flowchart TD
    API["Helsinki Service Map API"] --> Provider["Catalogue provider & normalisation"]
    Provider --> Query["TanStack Query"]
    Query --> Model["Shared SwimmingSpot model"]
    Model --> Domain["Conditions · freshness · search · sorting"]
    Domain --> UI["Shared Expo Router screens"]
    UI --> Native["Native map · React Native Maps"]
    UI --> Web["Web map · React Leaflet"]
    Local["Zustand + AsyncStorage"] --> UI
```

| Engineering decision | Approach |
| --- | --- |
| External data | Normalise municipal records into a shared `SwimmingSpot` model, keeping observation provenance and timestamps. |
| Cross-platform maps | Native and web implementations share the same map interface and marker-presentation rules. |
| Deterministic domain logic | Isolate condition precedence, freshness, distance calculations and selectors from rendering. |
| Server and local state | TanStack Query manages beach requests; Zustand and AsyncStorage persist favourites and seasonal notice preferences. |
| Extensibility | Catalogue and conditions-provider contracts provide a starting point for future city integrations. Helsinki is the only implemented city. |
| Accessibility | Textual marker descriptions, accessible control labels and contrast-aware marker text. |

The source is organised into [Expo Router screens](app), [shared components](components), [domain logic](features/swimming-spots), [API services](services/api), [state stores](stores), [types](types) and [theme tokens](theme).

## Current scope

SwimCity targets iOS, Android and web. The web deployment is linked above; native development uses Expo. Standalone Android distribution requires additional Google Maps configuration. Helsinki is the current supported city; further cities and Finnish/Swedish interface localisation are potential future work.

## Getting started

Use Node.js 22.13 or newer on the Node 22 LTS line (or another version supported by the locked React Native/Metro dependencies), with npm. The app uses Expo SDK 57 and React Native 0.86.

```sh
npm ci
npm start
```

Use a compatible Expo Go client, or start a specific platform:

```sh
npm run ios
npm run android
npm run web
```

For standalone Android builds, configure a restricted Google Maps SDK key outside the repository. See [Expo SDK 57 documentation](https://docs.expo.dev/versions/v57.0.0/).

For explicit offline development with sample observations (not current measurements):

```sh
EXPO_PUBLIC_SWIMCITY_DATA_MODE=fixtures npm start
```

## Testing

```sh
npm run typecheck
npm test
```

The Jest suite covers condition precedence, freshness, map presentation, selectors, Service Map normalisation, image fallbacks, navigation, status labels, favourite controls and seasonal notice behaviour. See [tests](__tests__).

## Documentation and credits

- [Data sources and attribution](docs/data-sources.md) — Helsinki Service Map, mapping providers and potential integrations.
- [Conditions and freshness](docs/conditions-and-freshness.md) — decision rules, seasonal behaviour, fixture separation and known limitations.
- [Showcase provenance and original captures](docs/showcase/README.md) — edited portfolio images, sample-data disclosures and photographic credits.

Municipal data administrator: [City of Helsinki Service Map](https://www.hel.fi/palvelukarttaws/restpages/index_en.html) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Web map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Native map attribution is retained in the captures.

Application source code is licensed under the [MIT licence](LICENSE). Third-party data, photography, maps and other assets retain their respective terms; see the linked attribution documents.
