# geofeeds

[![Catalog](https://github.com/opengeoip/geofeeds/actions/workflows/catalog.yml/badge.svg)](https://github.com/opengeoip/geofeeds/actions/workflows/catalog.yml)
[![Latest](https://img.shields.io/github/v/release/opengeoip/geofeeds?label=catalog)](https://github.com/opengeoip/geofeeds/releases/latest)

The list of IP geolocation feeds ([RFC 8805](https://www.rfc-editor.org/rfc/rfc8805)) that [geoip-builder](https://github.com/opengeoip/geoip-builder) uses.

Every day, the catalog is rebuilt from the latest registry dumps of RIPE NCC, APNIC, AFRINIC and LACNIC and from ARIN's geofeed references, then merged with [`manual.csv`](manual.csv) and with the geofeeds generated from [`operators`](operators). When it changes, a new release is published with `geofeeds.csv`:

```
https://github.com/opengeoip/geofeeds/releases/latest/download/geofeeds.csv
```

## Columns

`geofeeds.csv`:

| Column | Content |
|---|---|
| `url` | the geofeed |
| `network` | the prefix of the registry object referencing it ([RFC 9632](https://www.rfc-editor.org/rfc/rfc9632)), empty for a geofeed from `manual.csv` or `operators` |
| `source` | `afrinic`, `apnic`, `arin`, `lacnic`, `ripencc`, or `manual` |
| `asn` | for a geofeed from `manual.csv` or `operators`, the ASes of its publisher, separated by spaces |

## Adding a geofeed

Geofeeds referenced from a registry object are found automatically. For one that is not, open a pull request adding a line to `manual.csv`, with the geofeed and the ASes of its publisher:

```
https://example.net/geofeed.csv,64500 64501
```

Its entries are only trusted for prefixes announced in BGP by these ASes. List only ASes whose registry records name the publisher of the feed.

## Operators without a geofeed

Some operators publish their address ranges by region but no geofeed, as Oracle Cloud and Microsoft Azure do. Each of them has a definition in [`operators`](operators). Every day, [geofeed-builder](https://github.com/opengeoip/geofeed-builder) turns their range files into geofeeds on the [`feeds`](https://github.com/opengeoip/geofeeds/tree/feeds) branch:

```
https://raw.githubusercontent.com/opengeoip/geofeeds/feeds/oracle.csv
```

They enter the catalog like the geofeeds of `manual.csv`, with the ASes of their definition.

To add an operator, open a pull request with its definition, in the [format geofeed-builder documents](https://github.com/opengeoip/geofeed-builder/blob/main/docs/definitions.md). The CI generates the geofeed from the operator's file before the merge.

A definition says in which country each region of the operator is. When the operator opens a region, its prefixes stay out of the geofeed until the definition has it, and the workflow opens an issue that names it.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE). The catalog is derived from registry data with its own terms of use.
