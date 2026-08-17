# AI Declaration
The work was done by AI where I was merely testing theories and guiding it along.
You can say I was a "Forward Deployed Engineer" or a "Prompt Engineer" or a "Vibe C.."
No, not vibe coder, I did catch mistakes and fixed them as I know python.

---

# Building the Debian Package

The repository includes Debian packaging under `debian/`. The instructions below describe how to build the `.deb` package from source on a modern Debian-based system.

The original Debian packaging was written for considerably older versions of Debian, Python, `debhelper`, and `distutils`. A few files therefore need to be modernized before building on current systems.

## Requirements

Install the Debian packaging and Python build dependencies:

```bash
sudo apt update

sudo apt install \
    build-essential \
    devscripts \
    debhelper \
    dh-python \
    python3-all \
    python3-setuptools \
    python3-gi \
    python3-gi-cairo \
    python3-pexpect \
    python3-xdg \
    gir1.2-ayatanaappindicator3-0.1 \
    gir1.2-gtk-3.0 \
    libglib2.0-bin \
    redshift
```

You also need Git if you are cloning the repository:

```bash
sudo apt install git
```

---

## 1. Clone the repository

```bash
git clone https://github.com/xflux-gui/fluxgui.git
cd fluxgui
```

If you are working from an existing checkout, simply enter the repository:

```bash
cd fluxgui
```

---

# 2. Modernize `setup.py`

The original `setup.py` uses parts of `distutils` that are no longer available in modern Python installations.

In particular, the old code used:

```python
import distutils.command.install_data
```

and:

```python
class install_data(distutils.command.install_data.install_data):
```

Modern Python/setuptools installations may fail with errors such as:

```text
ModuleNotFoundError: No module named 'setuptools.command.install_data'
```

The packaging code can be modernized by using the standard-library `setuptools` implementation available on the target system.

> **Note:** The exact import available depends on the setuptools version shipped by the distribution. On the Debian system used for this package, the working approach was to replace the old `distutils` implementation with the appropriate setuptools-compatible installation command.

The custom command also used `distutils.log.info`. This was replaced with Python's standard `logging` module.

The relevant imports became:

```python
from setuptools import setup
from setuptools.command.install_data import install_data as _install_data
import logging
```

and:

```python
class install_data(_install_data):
```

The schema compilation message was changed from:

```python
info("compiling gsettings schemas; set DISABLE_GSCHEMAS_COMPILED env var to disable")
```

to:

```python
logging.info("compiling gsettings schemas; set DISABLE_GSCHEMAS_COMPILED env var to disable")
```

### Why this is necessary

The project predates current Python packaging infrastructure. Modern Python distributions have removed or deprecated several `distutils` interfaces, so the original `setup.py` cannot necessarily be executed unchanged.

---

# 3. Modernize Debian compatibility

The original repository contains:

```text
debian/compat
```

with an old debhelper compatibility level.

Modern Debian packaging should specify the compatibility level through `debhelper-compat` in `debian/control`.

For example:

```text
Build-Depends:
 debhelper-compat (= 13),
 dh-python,
 python3-all,
 ...
```

Remove the obsolete:

```text
debian/compat
```

file.

Otherwise `debhelper` may report:

```text
debhelper compat level specified both in debian/compat and in debian/control
```

---

# 4. Update `debian/rules`

The modernized `debian/rules` can be kept very small:

```make
#!/usr/bin/make -f

%:
	dh $@ --buildsystem=pybuild
```

Make sure it is executable:

```bash
chmod +x debian/rules
```

The important part is:

```text
--buildsystem=pybuild
```

This tells debhelper to use Debian's Python build integration instead of relying on the obsolete packaging infrastructure.

---

# 5. Update Debian dependencies

The package uses Python GTK/GObject bindings, XDG support, `pexpect`, Ayatana AppIndicator and Redshift.

The resulting package dependencies should include the runtime requirements, for example:

```text
Depends:
 dconf-gsettings-backend | gsettings-backend,
 python3-pexpect,
 python3-gi,
 python3-gi-cairo,
 python3-xdg,
 gir1.2-ayatanaappindicator3-0.1,
 gir1.2-gtk-3.0,
 redshift
```

The exact dependency list should be kept in `debian/control`.

`dh_python3`/Debian packaging tools will also add Python-related dependencies where appropriate.

---

# 6. Remove obsolete Debian installation scripts if they are no longer required

The original package contained Debian maintainer scripts for downloading and installing the proprietary/legacy `xflux` binary:

```text
debian/postinst
debian/postrm
```

These scripts downloaded architecture-specific binaries from the old f.lux website during package installation.

If you want to preserve the legacy `xflux` backend, these scripts can remain.

If the project is eventually converted to a Redshift-only implementation, they should be removed and the package should no longer install or download `xflux`.

For the initial package build, the legacy `xflux` binary was retained so that the existing application's xflux backend remained available.

---

# 7. Update the Debian changelog

Before building a Debian package, create a new changelog entry.

For example:

```bash
dch --local +debian1 \
    "Modernize Debian packaging for current Python and remove obsolete xflux installation."
```

This creates an entry similar to:

```text
fluxgui (2.0.1pre+debian1) UNRELEASED; urgency=medium

  * Modernize Debian packaging for current Python and remove obsolete
    xflux installation.

 -- Your Name <your@email.example>  Mon, 17 Aug 2026 19:22:44 +0530
```

### Important

The Debian changelog is strict about formatting.

Every entry needs a valid maintainer trailer:

```text
 -- Name <email>  Date
```

Older versions of this project's changelog contain a placeholder:

```text
<add date here when releasing>
```

That must not be left in an entry that `dpkg-parsechangelog` needs to process.

You can validate the changelog with:

```bash
dpkg-parsechangelog
```

A successful parse confirms that the changelog is syntactically valid.

---

# 8. Build the upstream source tarball

This repository uses:

```text
debian/source/format
```

containing:

```text
3.0 (quilt)
```

With this source format, `dpkg-buildpackage` expects an upstream source archive.

If you cloned the project from Git, create the archive from the repository's `HEAD`:

```bash
git archive \
    --format=tar.gz \
    --prefix=fluxgui-2.0.1pre/ \
    HEAD \
    > ../fluxgui_2.0.1pre.orig.tar.gz
```

The filename is important.

For a source version:

```text
2.0.1pre+debian1
```

the upstream version is:

```text
2.0.1pre
```

so the source archive is:

```text
fluxgui_2.0.1pre.orig.tar.gz
```

### Why this is necessary

Without the upstream archive, `dpkg-buildpackage` may fail with:

```text
dpkg-source: error: can't build with source format '3.0 (quilt)':
no upstream tarball found
```

---

# 9. Build the `.deb`

Once the Debian metadata and source archive are ready:

```bash
dpkg-buildpackage -us -uc
```

The options mean:

* `-us` — do not sign the source package
* `-uc` — do not sign the changes file

For a local build, this is convenient because you don't need a GPG signing key.

A successful build should produce files in the parent directory, including something similar to:

```text
fluxgui_2.0.1pre+debian1_all.deb
```

---

# 10. Verify the package

Check that the package exists:

```bash
ls -lh ../fluxgui_*.deb
```

Inspect the package metadata:

```bash
dpkg-deb -f ../fluxgui_*.deb Package Version Architecture
```

Example:

```text
Package: fluxgui
Version: 2.0.1pre+debian1
Architecture: all
```

The package is architecture-independent because the main application is Python.

---

## Inspect package contents

Use:

```bash
dpkg-deb -c ../fluxgui_*.deb
```

You should see files such as:

```text
/usr/bin/fluxgui
/usr/lib/python3.x/dist-packages/fluxgui/
/usr/share/applications/fluxgui.desktop
/usr/share/glib-2.0/schemas/apps.fluxgui.gschema.xml
/usr/share/icons/
```

The exact Python version in the path depends on the Debian release used for building.

---

## Check dependencies

```bash
dpkg-deb -f ../fluxgui_*.deb Depends
```

This is useful for making sure the package declares its runtime requirements rather than relying on packages that happen to already be installed on the developer's machine.

---

# 11. Install the package

Use `apt` rather than directly using `dpkg`:

```bash
sudo apt install ../fluxgui_2.0.1pre+debian1_all.deb
```

`apt` can resolve missing dependencies automatically.

After installation:

```bash
which fluxgui
```

Expected:

```text
/usr/bin/fluxgui
```

Then launch it:

```bash
fluxgui
```

---

# 12. Testing after a previous manual installation

If you previously installed `fluxgui` using:

```bash
python3 setup.py install --user
```

or another user-local installation method, it can take precedence over the Debian package.

For example:

```text
~/.local/bin/fluxgui
```

may be found before:

```text
/usr/bin/fluxgui
```

Remove the old launcher if necessary:

```bash
rm -f ~/.local/bin/fluxgui
```

You can look for other user-local copies with:

```bash
find ~/.local \
    -iname '*fluxgui*' \
    -o -iname '*f.lux*'
```

If Bash still tries to execute the deleted path, clear its command cache:

```bash
hash -r
```

Then verify:

```bash
which fluxgui
```

It should resolve to:

```text
/usr/bin/fluxgui
```

You can bypass shell lookup completely with:

```bash
/usr/bin/fluxgui
```

---

# 13. Verify the GSettings schema

One of the important differences between the manual installation and the Debian package is that the `.deb` installs the GSettings schema into the system location:

```text
/usr/share/glib-2.0/schemas/apps.fluxgui.gschema.xml
```

You can verify it with:

```bash
ls -l /usr/share/glib-2.0/schemas/apps.fluxgui.gschema.xml
```

The Debian package also triggers GLib schema processing during installation.

This avoids errors such as:

```text
Settings schema 'apps.fluxgui' is not installed
```

which can occur with an incomplete user-local installation.

---

# Troubleshooting

## `debhelper compat level specified both...`

If you see:

```text
debhelper compat level specified both in debian/compat and in debian/control
```

remove:

```text
debian/compat
```

and use:

```text
debhelper-compat (= 13)
```

in `Build-Depends`.

---

## `ModuleNotFoundError: No module named 'setuptools.command.install_data'`

This indicates that the old `setup.py` is using packaging APIs that are no longer present in the installed setuptools version.

Use the modernized `setup.py` described above and rebuild.

---

## `no upstream tarball found`

If you see:

```text
no upstream tarball found at
../fluxgui_2.0.1pre.orig.tar...
```

create the upstream archive:

```bash
git archive \
    --format=tar.gz \
    --prefix=fluxgui-2.0.1pre/ \
    HEAD \
    > ../fluxgui_2.0.1pre.orig.tar.gz
```

Make sure the filename's version matches the upstream version in `debian/changelog`.

---

## `fluxgui` launches an old `~/.local` copy

Check:

```bash
which fluxgui
```

If it points to:

```text
~/.local/bin/fluxgui
```

remove the old user-local launcher:

```bash
rm -f ~/.local/bin/fluxgui
hash -r
```

Then verify:

```bash
which fluxgui
```

---

# Current package

The first locally built Debian package is:

```text
fluxgui_2.0.1pre+debian1_all.deb
```

It is an `Architecture: all` package containing the Python application, desktop integration, icons, GSettings schema, and Debian dependency metadata.

The package was successfully built and installed on **Debian 13 (Trixie)** with Python 3.13.

---

## Packaging notes

This is currently a **locally maintained Debian package**, not an official Debian package.

The Debian packaging in this repository is intended to make the project easier to install on modern Debian-based distributions while retaining compatibility with the existing application.

The package may require further adjustments for distributions with substantially different versions of Python, GTK, GLib, Ayatana AppIndicator, or Redshift.

For distribution to other architectures or distributions, the package should ideally be built natively on the target distribution rather than assuming that a `.deb` built on one Debian release will work everywhere.

---

### Suggested release structure

For GitHub, I'd put the finished file under **Releases → Assets** rather than committing the `.deb` into the repository:

```text
fluxgui/
├── debian/
├── src/
├── setup.py
├── README.md
└── ...
```

and attach:

```text
fluxgui_2.0.1pre+debian1_all.deb
```

to the GitHub release.

That gives you a nice progression:

**source → Debian packaging → reproducible build → `.deb` release asset → user installs with `apt`.**
