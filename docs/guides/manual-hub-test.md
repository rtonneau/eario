# Testing the hub by hand with the example dashboards

Run `eario-hub` with `hello-dashboard`, `data-explorer` and `signal-lab`
installed in a throwaway hub directory, and drive each one in the browser.
At the end you have seen every hub action work: list, start, open, stop,
Stop all, Quit hub, re-attach, uninstall, and an update check against the
real GitHub.

Walked through on 14 December 2026 · Windows 11, Rust 1.99.1, Node.js 25.6.1,
Git Bash, `main` at `f14751e`.

## Before you start

- A checkout with `frontend/node_modules` present (`cargo xtask setup` once).
- Allow 15 to 25 minutes for the release build on a clean `target/`.
- Use a throwaway hub directory so your own hub
  (`%APPDATA%\eario\config\hub`) stays untouched. This guide uses
  `target/manual-hub`.

## Steps

### 1. Build the frontend and the release executables

```bash
cargo xtask frontend
CARGO_BUILD_JOBS=4 cargo build --release -p eario-hub -p data-explorer -p signal-lab -p hello-dashboard
```

**✅ You should see:** `target/release/` holds `eario-hub.exe`,
`data-explorer.exe`, `signal-lab.exe` and `hello-dashboard.exe`.
**⚠️ If not:** if a tool limits commands to 10 minutes, the build gets cut
off. Run it again; cargo keeps what it already compiled.

### 2. Install the examples into a throwaway hub

```bash
export EARIO_HUB_DIR="$PWD/target/manual-hub"
mkdir -p "$EARIO_HUB_DIR"
for e in hello-dashboard data-explorer signal-lab; do
  target/release/$e.exe --eario-install --yes
done
```

**✅ You should see:** three `Installed …` lines, for `hello-eario`
(version unknown), `data-explorer` 0.2.0 and `signal-lab` 0.2.0.
**⚠️ If not:** check that `EARIO_HUB_DIR` is exported in the same shell.

### 3. Start the hub

```bash
target/release/eario-hub.exe
```

**✅ You should see:** `The Eario hub is running at http://127.0.0.1:<port>/#token=…`,
and the browser opens on it (open the address by hand otherwise).
**⚠️ If not:** another hub already runs on this directory; use the address
it printed.

### 4. List, start, open and stop

In the hub, click **Start** then **Open** on each dashboard, then **Stop**
on Hello, Eario.

**✅ You should see:** each dashboard goes from *stopped* to *starting* to
*running*; **Open** shows it in its own tab; after **Stop**, Hello, Eario is
back to *stopped*.
**⚠️ If not:** a *failed* dashboard shows its last log lines; the full log is
in `target/manual-hub/logs/<slug>.log`.

### 5. data-explorer

Import `fixtures/csv/measurements.csv`, page the table, look at the chart and
statistics, set a filter; import `fixtures/excel/samples.xlsx` and switch
worksheets; import `fixtures/csv/malformed.csv` and
`fixtures/excel/not-a-workbook.xlsx`; switch themes.

**✅ You should see:** the filter changes the table, chart and statistics; each
worksheet loads; the two bad files give an alert naming the file, and the app
keeps running; both themes are readable.
**⚠️ If not:** paste the alert text.

### 6. signal-lab

On the first page import `fixtures/csv/time-series.csv` (columns `time`,
`signal`), then change the window slider and the bin count; on the second page
import `fixtures/csv/groups.csv` and change the category.

**✅ You should see:** the smoothed chart, histogram and group summary update
after each change.
**⚠️ If not:** importing a file without a `signal` column into the time-series
slot is expected to show *"the table has no column `signal`"*; that is the
computation error path, not a bug.

### 7. hello-dashboard

**Start** and **Open** Hello, Eario.

**✅ You should see:** a simple page; the hub shows its version as *unknown*
(the example does not call `Dashboard::version`).

### 8. Stop all

With two or more dashboards running, click **Stop all** (above the list).

**✅ You should see:** every dashboard goes to *stopped*; the hub keeps running.

### 9. Quit the hub, then re-attach

1. **Start** Data Explorer and Signal Lab again.
2. Click **Quit hub** in the header (not **Stop all**) and confirm
   *"Quit the hub? The dashboards that are running keep running."*
3. Start the hub again (step 3) and open its new address.

**✅ You should see:** after quitting, the terminal prints `The Eario hub
stopped. Dashboards it started keep running.` and the dashboard tabs keep
working; the new hub lists both as *running* without restarting them, and
Signal Lab still holds the data loaded before.
**⚠️ If not:** if every dashboard stopped and the hub kept running, **Stop all**
was clicked instead of **Quit hub**.

### 10. Uninstall

Click **Uninstall** on Hello, Eario and confirm.

**✅ You should see:** it leaves the list, `target/manual-hub/bin/hello-eario`
and its `registry.json` entry are gone.

### 11. Catalogs and GitHub

Look at the default catalog `rtonneau/eario-catalog`, try an install from it
and from **Install from GitHub** (`rtonneau/eario`, slug `data-explorer`),
then **Check now**.

**✅ You should see:** the update check records in
`target/manual-hub/updates.json` the latest Eario release (`0.2.0` on the day of
this run) with no error. Until a release signed with the Eario key exists, an
install from GitHub must end with a clear message and install nothing.
**⚠️ If not:** a network or rate-limit message is a finding to record in
`docs/project-status.md`.

## Check that it works

```bash
ls target/manual-hub/bin target/manual-hub/run
cat target/manual-hub/updates.json
```

`bin/` holds the dashboards still installed, `run/` one file per running
dashboard, and `updates.json` an entry for the hub with `"error": null`.

## Notes

- Clean up: **Stop all**, **Quit hub**, then delete `target/manual-hub`.
- Run of 14 December 2026: every step passed. The browser checks were made by
  the maintainer; the file checks above confirmed steps 4, 8, 9, 10 and 11.
  Installing from the real GitHub could not succeed yet, since no signed
  release existed.
- signal-lab logs the `no column signal` warning about five times per bad
  import, once per dependent component.
- Not covered here: `cargo xtask check` and `cargo xtask e2e`; the real
  install, update and self-update, which need a signed release (see
  [What only the maintainer can do](../development/guide.md#what-only-the-maintainer-can-do)).

## Sources

- [README.md](../../README.md), section Hub.
- [docs/development/guide.md](../development/guide.md): `EARIO_HUB_DIR`, the
  release steps.
- `frontend/src/lib/components/HubView.svelte`: button labels **Quit hub** and
  **Stop all**.
