# Conditions, freshness and limitations

SwimCity calculates summaries from available City of Helsinki information. These are **not official swimming-safety classifications**. Neither an absence of reported algae nor a recent observation proves swimming is safe. Always consult current municipal guidance and notices.

## Condition precedence

The [domain rules](../features/swimming-spots/domain.ts) evaluate current signals in this order:

1. **Avoid:** current explicit avoidance notice, abundant or very abundant algae, or poor water quality.
2. **Caution:** current caution notice, a small algae amount, or satisfactory water quality.
3. **Good:** current favourable quality evidence (good or excellent) and current algae evidence of none, without an overriding warning.
4. **Unknown:** remaining cases, including insufficient current evidence.

The provider may infer a `good` quality estimate when a usable reported quality category is missing and an algae observation reports none or a small amount. It carries the algae observation's timestamp, expiry and provenance, and is flagged as inferred. The detail screen labels it **Good (based on algae)** rather than an official laboratory water-quality result. A current small algae amount still produces caution. Stale or expired inferred signals do not qualify as current for the condition summary.

## Freshness and expiration

| Age | Age label |
| --- | --- |
| 0–24 hours (inclusive) | Fresh |
| More than 24 hours through 72 hours (inclusive) | Aging |
| More than 72 hours | Stale |
| No observation | Missing |

The current-signal check excludes expired, stale or missing observations. Favourable observations remain eligible through 72 hours; age alone does not turn a favourable condition into caution. The current-temperature map helper also excludes expired or stale measurements and displays a neutral marker with a dash if there is no current temperature.

**Presentation limitation:** the list cards, map preview and beach-detail fields can show raw source values even when those values have aged or expired; the warmest selector also sorts using raw reported temperatures. The list's update label uses the newest available signal and does not establish the age of every other measurement. Detail fields show individual age labels, but those labels alone do not account for expiration. Official notices can remain visible in detail even when they no longer influence the calculated summary. Treat raw readings as historical observations unless their current validity is established. These are existing implementation limitations, not changes introduced by this documentation.

## Seasonality and map presentation

City monitoring and lifeguard service are seasonal. The app's map presentation switches to status colours from June through August and uses a temperature colour scale during the remaining months. A seasonal notice can be dismissed for the current off-season. Missing observations are not automatically treated as an API failure.

Lifeguard dates and hours are extracted only from recognisable City notices. When a season cannot be parsed, the app requests that people check City information rather than claiming that a lifeguard is available. Outside the parsed season it displays that service is not currently in season.

## Fixtures and errors

The default provider fetches the municipal catalogue. `EXPO_PUBLIC_SWIMCITY_DATA_MODE=fixtures` explicitly selects development data; fixture records include a `fixture` source. The live path never silently falls back to fixtures. Loading, error and empty states are distinct from unavailable observations, and an empty normalised live catalogue is treated as an error.

The edited README showcase uses illustrative summer data and is not a live feed. See [image provenance](showcase/README.md).

## Related implementation

- [Domain rules](../features/swimming-spots/domain.ts)
- [Map presentation](../features/swimming-spots/mapPresentation.ts)
- [Selectors](../features/swimming-spots/selectors.ts)
- [City provider](../services/api/helsinki.ts)
- [Domain tests](../__tests__/domain.test.ts)
- [Map presentation tests](../__tests__/mapPresentation.test.ts)
