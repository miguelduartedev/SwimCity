# Data sources and attribution

## City of Helsinki Service Map

SwimCity queries the City of Helsinki Service Map v2 beach catalogue:

```text
https://api.hel.fi/servicemap/v2/unit/?service=731&municipality=helsinki&page_size=100&include=observations
```

The catalogue supplies coordinates, descriptions, photographs where provided, amenities, accessibility text and observations used for water temperature, algae, reported water quality, official notices and lifeguard-season information.

**City of Helsinki Service Map** is the data administrator and must remain credited. The Service Map data is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see the [City's API information](https://www.hel.fi/palvelukarttaws/restpages/index_en.html). The City does not guarantee API accuracy or availability.

The provider normalises records into `SwimmingSpot` objects, rejects records without usable point coordinates and applies a multilingual beach-identity check (`uimaranta`, `badstrand`, or `beach`) to exclude unrelated service entries, such as Cafe Kobben. Observation values are mapped to supported categories and carry their own timestamp, optional expiration and source. Amenity and accessibility information is derived from recognised source text; absent information does not establish that a facility is absent.

The application uses the catalogue provider for live requests, with a ten-minute TanStack Query stale time and one retry. Query cache freshness is separate from the age of an individual observation. Failure is surfaced rather than silently replaced by fixtures.

See [the provider implementation](../services/api/helsinki.ts), [the observation model](../types/swimming.ts) and [condition policy](conditions-and-freshness.md).

## Mapping

The web map uses [Leaflet](https://leafletjs.com/) and React Leaflet with standard [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles and visible in-map attribution. Standard tiles have no SLA; a production launch should choose a tile service appropriate for its traffic and follow the [OpenStreetMap tile usage policy](https://operations.osmfoundation.org/policies/tiles/).

The native map uses React Native Maps and retains the native provider's attribution and legal controls. The iOS showcase includes Apple Maps attribution. Native map content remains subject to its provider's applicable terms; the repository's MIT licence does not grant map-content rights.

## UiRaS

[UiRaS](https://uiras.fvh.io/) is **not integrated into the current data-fetching path**. It remains a possible future temperature fallback, but the prior project audit could not establish an explicit reuse licence appropriate for this use. The current beach-detail source note still mentions a possible UiRaS fallback; the actual provider does not fetch UiRaS. This documentation describes the implemented data path, not that outdated interface copy.

## Photos and edited screenshots

The portfolio showcase contains adapted beach photos and sample observations. See [showcase provenance and photography credits](showcase/README.md) for individual creators, original source links, modifications and applicable licences. Third-party assets are not relicensed under the application's MIT licence.
