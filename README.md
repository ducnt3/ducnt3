# Duc Nguyen Tien

CTO at The Metub Company · part-time MSc student in Data Science, HUST.
Research and writing: [ducnt.dev](https://ducnt.dev)

## Selected Open Source Contributions

- [kunchenguid/no-mistakes#1898](https://github.com/kunchenguid/no-mistakes/pull/1898) (merged, Dec 2026): branch-sync custody recovery for runs that failed before any pipeline step, with regression tests.
- [iamkun/dayjs#3409](https://github.com/iamkun/dayjs/pull/3409) (in review): instance `localeData()` month and weekday names for a given date now use the localeData's locale instead of the date's own, with a regression test. Fixes [#3408](https://github.com/iamkun/dayjs/issues/3408).
- [plotly/plotly.py#5960](https://github.com/plotly/plotly.py/pull/5960) (in review): `px.ecdf` draws the correct step shape when the data is on the y axis, with a regression test. Fixes [#5959](https://github.com/plotly/plotly.py/issues/5959).
- [VictoriaMetrics/VictoriaMetrics#12156](https://github.com/VictoriaMetrics/VictoriaMetrics/pull/12156) (in review): `vm_cache_misses_total` stays monotonic after a cache reset in whole mode, with a regression test. Fixes [#12150](https://github.com/VictoriaMetrics/VictoriaMetrics/issues/12150).
- [gotify/server#1120](https://github.com/gotify/server/pull/1120) (in review): return HTTP 400 instead of a server error when a user is renamed to an existing name, with a regression test. Fixes [#1116](https://github.com/gotify/server/issues/1116).
- [go-sql-driver/mysql#1877](https://github.com/go-sql-driver/mysql/pull/1877) (in review): `interpolateParams` returns `driver.ErrSkip` (falling back to a server-side prepared statement) when the trailing SQL exceeds `maxAllowedPacket`, with a regression test. Fixes [#1876](https://github.com/go-sql-driver/mysql/issues/1876).
