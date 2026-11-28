# App icon and packaging

## Where the icon comes from

The master art is `packaging/source-icon.ico` (256x256). The script
`packaging/make_icons.py` turns it into:

| File | Used for |
| --- | --- |
| `src/rtpl/data/icons/rtpl_16.png` ... `rtpl_256.png` | Title bar, taskbar, macOS Dock, About box, Linux menus |
| `src/rtpl/data/icons/rtpl.ico` (16-256 px inside) | Windows `.exe` icon and shortcuts |
| `packaging/rtpl.icns` | macOS `.app` bundle |

To change the icon, replace the master (a square PNG of 1024x1024 is best,
256x256 at least) and run:

```bash
uv run --with pillow python packaging/make_icons.py path/to/new-icon.png
```

## Running from source (`uv run rtpl`)

* **Title bar, taskbar, Dock:** the app sets its icon at start-up. On
  Windows it also sets an AppUserModelID, without which the taskbar would
  show Python's icon.
* **About box:** shows the icon.
* **Shortcut:** `uv run rtpl-shortcut` makes one with the icon.
  * Windows: on the Desktop and in the Start menu.
  * Linux: in the applications menu (and on `~/Desktop` if it exists).
  * macOS: not available from source; build the `.app` instead.

  Run it again if you move the project folder.
* **Linux on Wayland** shows the icon only once the `.desktop` file from
  `rtpl-shortcut` is installed, because Wayland ignores window icons.

## Stand-alone apps (PyInstaller)

Build on the OS you are building for (no cross-compiling):

```bash
uv run --with pyinstaller pyinstaller packaging/rtpl.spec --noconfirm
```

| OS | Result | Icon |
| --- | --- | --- |
| Windows | `dist/RetirementTaxPlannerLite/RetirementTaxPlannerLite.exe` | In the `.exe`, so Explorer, shortcuts and the taskbar show it |
| macOS | `dist/RetirementTaxPlannerLite.app` | In the bundle, so Finder, Dock and Launchpad show it |
| Linux | `dist/RetirementTaxPlannerLite/RetirementTaxPlannerLite` | Linux programs carry no icon; `sh packaging/linux/install.sh` installs the build with a menu entry and icons |

### Why the first start is slow

The builds are PyInstaller *one-folder* apps: the program and a few hundred
library files (Python, Qt, matplotlib, NumPy) sit unpacked in one folder,
so nothing is extracted at start-up. The first start after a download is
still several times slower than later ones, for reasons outside the app:

* **Security scanning.** The builds are not code-signed. Windows Defender
  (and SmartScreen, for a downloaded file) checks each new `.exe` and DLL
  the first time it loads, and macOS Gatekeeper and XProtect check a new
  `.app` before it starts ("Verifying..."). The results are remembered, so
  later starts skip this.
* **Cold disk cache.** The first read of every library file comes from the
  disk; later starts find most of them in memory.
* **matplotlib's font list.** On its first run matplotlib scans the
  computer's fonts and saves the list (`fontlist-*.json` in its config
  folder). A computer with many fonts takes longer.

None of this downloads anything or compiles code; the Python code ships
already compiled. Signing the builds would shorten the Windows and macOS
checks but not remove them. The README tells people to expect it.

## File types

Profiles and plans are saved as `.rtpl` files (JSON inside); older `.json`
files still open. The Estimated Quarterly Tax Assistant saves `.eqta` files
(JSON too), which open in its own window. `src/rtpl/app/documents.py` lists
the types the OS should open with the app (`DOCUMENT_TYPES`) and which
window opens each extension; `src/rtpl/app/windows.py` sends each file to
its window.

A double-clicked file reaches the app as a command-line argument on Windows
and Linux, and as a file-open event on macOS. Registration:

| OS | How `.rtpl` and `.eqta` get registered |
| --- | --- |
| Windows | **View > Open .rtpl and .eqta Files With This App** (a checked item that shows whether this copy opens both file types; untick to undo), or `uv run rtpl-shortcut` from source. Both write per-user keys under `HKCU\Software\Classes` (no administrator rights) pointing at the copy of the app they run from; do it again after moving the app. A future installer can write the same keys. |
| macOS | `packaging/rtpl.spec` adds `CFBundleDocumentTypes` and `UTExportedTypeDeclarations` to the bundle's Info.plist; Finder picks them up when the app is in Applications. |
| Linux | `packaging/linux/install.sh` installs `packaging/linux/rtpl-mime.xml` (MIME types `application/x-rtpl` and `application/x-eqta`), the `.desktop` file with its `MimeType` line and `%f`, and makes the app the default with `xdg-mime`. From source, `uv run rtpl-shortcut` or the Help menu item does the same. |

The tests check that the Linux files match `documents.py`.

## Version

The version is set in one place, `__version__` in `src/rtpl/__init__.py`,
as MAJOR.MINOR.PATCH. Everything else reads it from there:

| Where | How it gets the version |
| --- | --- |
| Package metadata (`pip show`) | `pyproject.toml` reads `rtpl.__version__` |
| About box | `rtpl.__version__` |
| Windows `.exe` (Properties > Details) | `packaging/rtpl.spec` writes a version resource |
| macOS `.app` (Get Info) | `packaging/rtpl.spec` writes Info.plist |
| Release tag and download names | `packaging/version.py`, run by the build workflow |

Checks make sure they agree: the tests compare the package metadata with
`__version__`, and the build workflow fails if the metadata, the Windows
version resource or the macOS Info.plist differ from it, or if a hand-made
tag differs from it.

**Raise the version in every pull request that changes the app** (anything
under `src/`, `packaging/` or `pyproject.toml`). The *version-bump* check on
the pull request fails until it is higher than on `main`. Pull requests that
change only docs, tests or examples need no bump.

* PATCH (0.2.0 to 0.2.1): fixes and small changes.
* MINOR (0.2.1 to 0.3.0): new features.
* MAJOR (0.x to 1.0.0): when you decide it is ready for general use.

## Builds on GitHub

The **build apps** workflow builds the apps (macOS only when switched on, see
below), checks that each one starts and carries the right version, and zips them as
`RetirementTaxPlannerLite-<version>-<OS>.zip`. Each zip also holds a copy
of the `examples` folder (sample profiles and plans) next to the app, so
people can try it with File > Open. It runs:

* **On every push to `main`** (so after each merged pull request). The zips
  are on that run's page in the Actions tab, under *Artifacts*, for 30 days.
  You must be signed in to GitHub to download them.
* **Releases happen by themselves when switched on.** When the repository
  variable `AUTO_RELEASE` is `true` and a push to `main` carries a version
  that has no release yet, the workflow also tags that commit `v<version>`
  and publishes a GitHub Release with the three zips, `SHA256SUMS.txt`, a build
  attestation for each zip, and notes that start with how to open the
  builds and then list the merged pull requests. Releases stay for good, and anyone who can see the
  repository can download them. Because every app change raises the version,
  every merged app change then becomes a release.
* On pull requests that change packaging, app code or the examples, and by hand
  (Actions tab, "build apps", "Run workflow"): builds only, no release.

### macOS builds

The repository is public, so GitHub's standard runners, macOS included,
don't use the Actions allowance. Set the repository variable
`MACOS_BUILDS` to `true` and leave it, and every build and release
carries a Mac download next to the Windows and Linux ones.

* **Mac builds every time:** Settings, *Secrets and variables*,
  *Actions*, *Variables* tab, *New repository variable*: name
  `MACOS_BUILDS`, value `true`. It turns on both the Mac build and the
  Mac tests. Delete it or set it to `false` to switch them off.
* **One Mac build while it is off:** Actions tab, *build apps*, *Run
  workflow*, tick "Also build for macOS", *Run workflow*. The zip is on
  that run's page.

Without the variable, releases carry the Windows and Linux downloads
only. (The switch dates from when the repository was private and each
macOS minute counted as ten against the monthly allowance.)

Other savings: draft pull requests skip the app builds (they run once
the pull request is marked ready), and a new push to a pull request
cancels its unfinished runs.

### Automatic releases are off for now

While a larger feature (such as the Estimated Quarterly Tax Assistant) is
merged in parts, pushes to `main` build only and publish no release, so no
half-finished version goes out as a download. Pull requests still raise
the version as usual; the builds are on each run's page as above.

* **Switch automatic releases on:** Settings, *Secrets and variables*,
  *Actions*, *Variables* tab, *New repository variable*: name
  `AUTO_RELEASE`, value `true`. The next push to `main` whose version has
  no release yet publishes one. Delete it or set it to `false` to switch
  them off again.
* **One release while they are off:** push the tag `v<version>` (below).

You can also push a tag `v<version>` yourself, or make a release by hand on
GitHub; the tag must match `__version__`, and the workflow attaches the zips.

### Opening a downloaded build

The builds are not code-signed (see *Code signing* below), so Windows and
macOS warn the first time. Each release's notes repeat these steps; they
come from `.github/release-notes.md`, so change both together.

* **Windows:** unzip, run `RetirementTaxPlannerLite.exe`. If SmartScreen
  says "Windows protected your PC", click *More info*, then *Run anyway*.
  To skip the warning, right-click the zip *before* unzipping it, choose
  *Properties*, tick *Unblock*, and click *OK*.
* **macOS** (Apple Silicon): unzip, open the `RetirementTaxPlannerLite`
  folder, drag the app to Applications (keep the `examples` folder wherever
  you like), and open it. When macOS says it can't check the app, click
  *Done*, go to System Settings, Privacy & Security, scroll down, click
  *Open Anyway*, and confirm with your password. You do this once per
  version. Right-click, *Open* no longer skips the check on macOS 15 and
  later. If macOS instead says the app "is damaged", run
  `xattr -cr /Applications/RetirementTaxPlannerLite.app` in Terminal and
  open it again.
* **Linux** (x86-64): unzip and run
  `RetirementTaxPlannerLite/RetirementTaxPlannerLite`.

On every OS the sample files are in `RetirementTaxPlannerLite/examples`.

### Checking a download

Each release carries `SHA256SUMS.txt`, and each zip has a GitHub build
attestation: a signed record, kept by GitHub, that the file was built from
this repository by the *build apps* workflow, at a given commit. Neither
needs a paid certificate.

* **Checksum:** compare the zip's SHA-256 with its line in
  `SHA256SUMS.txt`.
  * Windows (PowerShell): `Get-FileHash RetirementTaxPlannerLite-<version>-Windows.zip`
  * macOS: `shasum -a 256 RetirementTaxPlannerLite-<version>-macOS.zip`
  * Linux: `sha256sum -c --ignore-missing SHA256SUMS.txt` in the download folder
* **Attestation:** with the [GitHub CLI](https://cli.github.com/), run
  `gh attestation verify <zip> --repo Terncoil/RetirementTaxPlannerLite`.
  The repository's Actions tab, *Attestations*, lists them too.

The checksum shows the file arrived intact; the attestation also shows
where it came from. Builds from the Actions tab (not releases) have
neither.

### Code signing

Not done, on purpose for now (issue #16). The free option for open source
projects (SignPath Foundation) wants older, better-known projects, and
the paid ones show the publisher's legal name. In short:

| Option | Cost | Notes |
| --- | --- | --- |
| Azure Artifact Signing | about $10 a month | Individuals in the US and Canada only; official GitHub Action; signatures stay valid after cancelling |
| Certum Open Source (cloud) | about €49 a year | Non-commercial software only; each signing session needs a code from a phone app, so it suits signing by hand better than CI |
| Apple Developer ID + notarization | $99 a year | Removes the macOS warning; works in CI with Apple's `notarytool` |

Even signed, a new Windows build can show SmartScreen until it has enough
downloads. Signing mainly replaces "Unknown publisher" with a name.

Next steps not done yet: an Intel Mac build, a Windows installer (for example Inno Setup,
which would also make the Start-menu shortcut), macOS code signing and
notarization, and a Linux AppImage or Flatpak.
