# Duc Nguyen Tien

CTO at The Metub Company · part-time MSc student in Data Science, HUST.
Research and writing: [ducnt.dev](https://ducnt.dev)

## Selected Open Source Contributions

- [openhab/openhab-core#6126](https://github.com/openhab/openhab-core/pull/6126) (merged, Dec 2026): Contact channels with open/closed value mappings no longer throw a `ClassCastException` in `ChannelValueConverterConfig`, with a regression test. Fixes [#6123](https://github.com/openhab/openhab-core/issues/6123).
- [RuoJi6/ARTEX#280](https://github.com/RuoJi6/ARTEX/pull/280) (merged, Dec 2026): the findings evidence ZIP now includes screenshots of task-based findings, with a regression test. Fixes [#279](https://github.com/RuoJi6/ARTEX/issues/279).
- [simonw/sqlite-utils#1036](https://github.com/simonw/sqlite-utils/pull/1036) (merged, Dec 2026): `migrate` and `create-migration` accept migration files that start with a UTF-8 BOM, keeping the BOM and line endings on save, with regression tests.
- [tortoise/tortoise-orm#2451](https://github.com/tortoise/tortoise-orm/pull/2451) (merged, Dec 2026): `DateField` now normalizes datetime values to dates when reading them, with a regression test. Fixes [#2450](https://github.com/tortoise/tortoise-orm/issues/2450).
- [bjarneo/cliamp#796](https://github.com/bjarneo/cliamp/pull/796) (merged, Dec 2026): MPRIS Properties now answer an unknown interface with a named error and message, which stopped playerctld from crashing, with a regression test. Fixes [#792](https://github.com/bjarneo/cliamp/issues/792).

<details>
<summary>16 more (21 in total, also at <a href="https://ducnt.dev/open-source/">ducnt.dev/open-source</a>)</summary>

- [tox-dev/tox#4686](https://github.com/tox-dev/tox/pull/4686) (merged, Dec 2026): tox recreates a virtual environment after it is moved or copied to another directory, so console scripts use the interpreter at the new location, with a regression test. Fixes [#4661](https://github.com/tox-dev/tox/issues/4661).
- [gotify/server#1120](https://github.com/gotify/server/pull/1120) (merged, Dec 2026): return HTTP 400 instead of a server error when a user is renamed to an existing name, with a regression test. Fixes [#1116](https://github.com/gotify/server/issues/1116).
- [kunchenguid/no-mistakes#1898](https://github.com/kunchenguid/no-mistakes/pull/1898) (merged, Dec 2026): branch-sync custody recovery for runs that failed before any pipeline step, with regression tests.
- [mui/material-ui#50090](https://github.com/mui/material-ui/pull/50090) (in review): remove quadratic regex backtracking in the API docs builder's `getComponentImports`, with a regression test. Fixes [#50089](https://github.com/mui/material-ui/issues/50089).
- [odysseus-dev/odysseus#7481](https://github.com/odysseus-dev/odysseus/pull/7481) (in review): treat blank local_start/local_end placeholders as not provided. Fixes [#7480](https://github.com/odysseus-dev/odysseus/issues/7480).
- [iamkun/dayjs#3409](https://github.com/iamkun/dayjs/pull/3409) (in review): instance `localeData()` month and weekday names for a given date now use the localeData's locale instead of the date's own, with a regression test. Fixes [#3408](https://github.com/iamkun/dayjs/issues/3408).
- [harness/harness#3758](https://github.com/harness/harness/pull/3758) (in review): the SSH server now offers the post-quantum hybrid key exchange mlkem768x25519-sha256, with a handshake test. Fixes [#3755](https://github.com/harness/harness/issues/3755).
- [rustfs/rustfs#10508](https://github.com/rustfs/rustfs/pull/10508) (in review): omit scheme-default port from peer target endpoint. Fixes [#10483](https://github.com/rustfs/rustfs/issues/10483).
- [tqdm/tqdm#1986](https://github.com/tqdm/tqdm/pull/1986) (in review): `CallbackIOWrapper` no longer crashes when a nonblocking stream's read returns None, with a regression test. Fixes [#1981](https://github.com/tqdm/tqdm/issues/1981).
- [apache/shardingsphere#40626](https://github.com/apache/shardingsphere/pull/40626) (in review): MOD sharding range routing now trims values with the configured start and stop offsets, as precise routing does, so BETWEEN queries no longer miss rows, with unit tests. Fixes [#40595](https://github.com/apache/shardingsphere/issues/40595).
- [plotly/plotly.py#5960](https://github.com/plotly/plotly.py/pull/5960) (in review): `px.ecdf` draws the correct step shape when the data is on the y axis, with a regression test. Fixes [#5959](https://github.com/plotly/plotly.py/issues/5959).
- [liketrek/TREK#3402](https://github.com/liketrek/TREK/pull/3402) (in review): the trip plan PDF shows each visit's own stay duration instead of the place default, with a regression test. Fixes [#3387](https://github.com/liketrek/TREK/issues/3387).
- [go-sql-driver/mysql#1877](https://github.com/go-sql-driver/mysql/pull/1877) (in review): `interpolateParams` returns `driver.ErrSkip` (falling back to a server-side prepared statement) when the trailing SQL exceeds `maxAllowedPacket`, with a regression test. Fixes [#1876](https://github.com/go-sql-driver/mysql/issues/1876).
- [sympy/sympy#31764](https://github.com/sympy/sympy/pull/31764) (in review): `combsimp` keeps the order of noncommutative factors instead of merging and reordering them, with a regression test. Fixes [#31757](https://github.com/sympy/sympy/issues/31757).
- [youssofal/MTPLX#780](https://github.com/youssofal/MTPLX/pull/780) (in review): honor pack mtp_depth_default over family depth default in serve. Fixes [#776](https://github.com/youssofal/MTPLX/issues/776).
- [ovg-project/kvcached#725](https://github.com/ovg-project/kvcached/pull/725) (in review): reduce the SWA decode gate on every TP rank. Fixes [#702](https://github.com/ovg-project/kvcached/issues/702).

</details>
