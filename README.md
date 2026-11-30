# tzf-swift: a fast timezone finder for Swift

[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fringsaturn%2Ftzf-swift%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/ringsaturn/tzf-swift)
[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fringsaturn%2Ftzf-swift%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/ringsaturn/tzf-swift)
[![Swift](https://github.com/ringsaturn/tzf-swift/actions/workflows/ci.yml/badge.svg)](https://github.com/ringsaturn/tzf-swift/actions/workflows/ci.yml)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fringsaturn%2Ftzf-swift.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fringsaturn%2Ftzf-swift?ref=badge_shield)
![GitHub Tag](https://img.shields.io/github/v/tag/ringsaturn/tzf-swift)

> [!NOTE]
>
> This package ships simplified polygon data, so it is not entirely accurate
> around the border, but the error is small and bounded: every simplified
> boundary stays within ~111 m of the full-precision border. See
> [Accuracy](#accuracy) for measured numbers.

## Usage

Add the dependency to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/ringsaturn/tzf-swift.git", from: "{latest_version}")
]
```

Then add something like this:

<!-- demo-main:start -->
```swift
import Foundation
import tzf

let finder = try DefaultFinder()

let timezone = try finder.getTimezone(lng: 116.3833, lat: 39.9167)
print("Beijing timezone:", timezone)

let timezones = try finder.getTimezones(lng: 87.5703, lat: 43.8146)
print("Multiple possible timezones:", timezones)

print("Data version:", finder.dataVersion())

if let macauGeoJSON = finder.getTimezoneGeoJSON(timezoneName: "Asia/Macau") {
  print("Asia/Macau features:", macauGeoJSON.features.count)
  print(try macauGeoJSON.toJSONString(pretty: false))
}

// Low-memory alternative: query the .tzb bytes in place.
let embedded = try EmbeddedFinder()
print("Embedded finder:", try embedded.getTimezone(lng: 139.6917, lat: 35.6895))
```
<!-- demo-main:end -->

Output:

<!-- demo-output:start -->
```txt
Beijing timezone: Asia/Shanghai
Multiple possible timezones: ["Asia/Shanghai", "Asia/Urumqi"]
Data version: 2026f
Asia/Macau features: 1
{"features":[{"geometry":{"coordinates":[[[[113.54696,22.13802],[113.54697,22.13...
Embedded finder: Asia/Tokyo
```
<!-- demo-output:end -->

## Finders

Since v2 the package is protobuf-free: the data source is the TZF embedded
binary format (`.tzb`) shipped by [tzf-dist], and two finder types consume it.
Both conform to the `F` protocol and return identical results over the same
file.

| Finder           | Mechanism                                                                | Load   | Resident memory | `getTimezone` | `getTimezones` |
| ---------------- | ------------------------------------------------------------------------ | -----: | --------------: | ------------: | -------------: |
| `DefaultFinder`  | expands `lite.tzb` into int32 polygons at load; FUZZY preindex fast path | ~15 ms |          ~40 MB |       ~100 ns |        ~340 ns |
| `EmbeddedFinder` | queries the `lite.tzb` bytes in place, no geometry expansion             |  ~3 ms |           ~8 MB |       ~190 ns |        ~440 ns |

Query latencies are per-call means over the world-cities dataset (~154k
points) in sequential order; resident memory is the process footprint added
by building the finder (Apple M3 Max, `2026f`). See
[Performance](#performance) for the benchmark-harness numbers.

- `getTimezone` is fuzzy-first: a preindex tile resolves most queries with no
  point-in-polygon work.
- `getTimezones` runs the polygon scan in every finder and is the call to use
  when a point can belong to more than one timezone. Results are sorted
  lexicographically, and a point exactly on a shared border belongs to every
  touching timezone.
- Both finders accept caller-owned bytes through `init(tzb:)`, which is how
  the full-precision dataset is loaded (see below). `.tzm` memory images are
  Go-only and are rejected with `TZFError.unsupportedProfile`.

### Full precision

The package bundles only `lite.tzb`. The full-precision `full.tzb` (~15 MB, no
simplification error) is published as an asset on every [tzf-dist release].
Download it from the latest release; replace `v0.0.2026-f` below with the
latest tag:

```bash
curl -LO https://github.com/ringsaturn/tzf-dist/releases/download/v0.0.2026-f/full.tzb
```

The latest tzf-dist release carries the same timezone data version as the
latest tzf-swift release, so `dataVersion()` on both finders agrees. If you pin
an older tzf-swift, download the tzf-dist release whose tag matches its
`dataVersion()` (for example `2026f` → `v0.0.2026-f`, or its newest
`-fixN` re-release if one exists).

Load it with `EmbeddedFinder` over memory-mapped bytes. The finder queries the
file in place, so the process only pays for the pages it touches:

```swift
import Foundation
import tzf

let data = try Data(
  contentsOf: URL(fileURLWithPath: "/path/to/full.tzb"),
  options: .alwaysMapped
)
let finder = try EmbeddedFinder(tzb: data)
print(try finder.getTimezone(lng: 116.3833, lat: 39.9167))  // Asia/Shanghai
print(finder.dataVersion())  // 2026f
```

`DefaultFinder(tzb:)` accepts the same file and has the lowest latency, but it
expands every polygon into memory:

| Dataset + finder                     |   Load | Resident memory | `getTimezone` | `getTimezones` |
| ------------------------------------ | -----: | --------------: | ------------: | -------------: |
| `full.tzb` + `EmbeddedFinder` (mmap) |  ~9 ms |         ~0.3 MB |       ~185 ns |        ~410 ns |
| `full.tzb` + `DefaultFinder`         | ~51 ms |         ~195 MB |       ~133 ns |        ~425 ns |
| `lite.tzb` + `DefaultFinder`         | ~15 ms |          ~40 MB |       ~100 ns |        ~340 ns |

Measured the same way as the table above.

### Migrating from v1

| v1                                    | v2                                                                  |
| ------------------------------------- | ------------------------------------------------------------------- |
| `DefaultFinder()`                     | unchanged; now backed by `lite.tzb`                                  |
| `Finder()`                            | `DefaultFinder()` (polygon-exact queries via `getTimezones`)         |
| `PreindexFinder()`                    | removed; the preindex is the fast path inside every finder           |
| `FinderError.noTimezoneFound`         | `TZFError.noTimezoneFound`                                          |
| `dataVersion()` → `"2026a/2026a"`     | one dataset version, e.g. `"2026f"`                                 |
| `getTimezones` order                  | now sorted lexicographically                                        |
| preindex tile GeoJSON on `PreindexFinder` | `toPreindexGeoJSON()` / `getTimezonePreindexGeoJSON(timezoneName:)` on every finder |

## Accuracy

tzf-swift bundles the topology-simplified dataset from [tzf-dist]
(`lite.tzb`). For zero simplification error, load `full.tzb` instead; see
[Full precision](#full-precision).

The Douglas-Peucker simplification uses an epsilon of 0.001 degrees, which caps
boundary displacement at roughly 111 m by construction. Measured against the
full-precision 2026c dataset with tzf's `internal/cmd/borderchange` (spherical
model, certified via Lipschitz interval subdivision):

| Metric                                            |                        Result |
| ------------------------------------------------- | ----------------------------: |
| Certified maximum boundary displacement           |    111.2 m (+1.0 m tolerance) |
| Boundary length displaced more than 100 m         |                         0.41% |
| Boundary length displaced more than 500 m         |                            0% |
| Total mis-assigned area                           | 16,828 km² (~0.003% of Earth) |
| Mis-assigned area within 100 m of the true border |                         92.8% |

In other words, only queries that land within ~111 m of a timezone border can
ever differ from the full-precision result, and most of that band is far
narrower. If your use case is sensitive inside that band, load
[`full.tzb`](#full-precision), or use [`ringsaturn/tzf`][tzf] (Go) or
[`ringsaturn/tzf-rs`][tzf-rs] (Rust).

More details: [BORDER_CHANGE.md][border_change] in `ringsaturn/tzf`.

[tzf-dist]: https://github.com/ringsaturn/tzf-dist
[tzf-dist release]: https://github.com/ringsaturn/tzf-dist/releases
[tzf]: https://github.com/ringsaturn/tzf
[tzf-rs]: https://github.com/ringsaturn/tzf-rs
[border_change]: https://github.com/ringsaturn/tzf/blob/main/BORDER_CHANGE.md

## Performance

Just like tzf packages in Go/Rust/Python, the Swift version is also fast, and
designed for server-side high-performance use cases.

Hardware: MacBook Pro with Apple M3 Max. The throughput rows include the
harness's own per-iteration cost (a random city draw plus string-to-double
parsing, ~160 ns); `(init)` rows build one finder from the bundled `lite.tzb`.

Benchmark Summary:

| Implementation                          | Test Scale | Execution Time (ms) | Success Rate | Operations per Second (op/sec) | Time per Op | Memory Usage (Peak MB) | Instructions |
| --------------------------------------- | ---------- | ------------------- | ------------ | ------------------------------ | ----------- | ---------------------- | ------------ |
| `TZF.DefaultFinder`                     | 1,000,000  | 256                 | 100%         | ~3,906,250                     | 256 ns      | 209                    | ~2.7 G       |
| `TZF.DefaultFinder.getTimezones`        | 1,000,000  | 728                 | 100%         | ~1,373,626                     | 728 ns      | 207                    | ~6.0 G       |
| `TZF.EmbeddedFinder`                    | 1,000,000  | 386                 | 100%         | ~2,590,673                     | 386 ns      | 170                    | ~4.1 G       |
| `TZF.DefaultFinder (init)`              | per load   | 17.000              | 100%         | ~58                            | 17.0 ms     | 77                     | ~0.5 G       |
| `TZF.EmbeddedFinder (init)`             | per load   | 2.367               | 100%         | ~422                           | 2.4 ms      | 25                     | ~0.0 G       |
| `LatLongToTimezone`                     | 100,000    | 20                  | 100%         | ~5,000,000                     | 200 ns      | 171                    | ~0.2 G       |
| `SwiftTimeZoneLookup.simple`            | 10,000     | 2,382               | 100%         | ~4,198                         | 238.2 μs    | 170                    | 38 G         |
| `SwiftTimeZoneLookup.lookup`            | 10,000     | 2,344               | 100%         | ~4,266                         | 234.4 μs    | 170                    | 37 G         |

Full benchmark results can be viewed in [benchmark_baseline.txt](./benchmark_baseline.txt).

### Run Benchmarks

Benchmarks are isolated in the `Benchmarks` subpackage so the main package stays
compatible with Swift 6.0 while benchmark tooling can use newer SwiftPM
features.

```bash
make bench
# or:
cd Benchmarks && swift package benchmark --target TimezoneFinderBenchmarks
```

## Related Projects

See [Project tzf](https://project-tzf.ringsaturn.me/docs/getting-started/) for
more information.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file
for details.

The data is licensed under [ODbL-1.0 license](./LICENSE_DATA), which compiled
from <https://github.com/evansiroky/timezone-boundary-builder>

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fringsaturn%2Ftzf-swift.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fringsaturn%2Ftzf-swift?ref=badge_large)
