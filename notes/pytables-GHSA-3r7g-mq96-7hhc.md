# PyTables: opening an untrusted .h5 file can run code (CVE-2026-134019, GHSA-3r7g-mq96-7hhc)

**Status checked: 2026-12-29.** PyTables 3.12.0 is on PyPI (released 2026-12-28). It adds a way to switch automatic unpickling off, but it stays **on by default**; the release notes say the default changes in the next version. The advisory lists `tables` <= 3.12 as affected and no patched version. (The OSV entry, last updated 2026-11-30 before 3.12.0 shipped, lists 3.11.1 as the last affected version; because 3.12.0 still unpickles by default, treat it as affected until you turn the setting off.) Upgrading alone does not protect you.

## Are you affected?

You are exposed if code that uses PyTables (`tables`) opens `.h5` / HDF5 files that come from somewhere you don't control: user uploads, downloaded datasets, files from partners, shared buckets.

That includes **pandas**: `pandas.read_hdf()` and `pandas.HDFStore` open files through `tables.open_file()` and read node attributes such as `pandas_type` while loading (pandas 3.1.2, `pandas/io/pytables.py`).

Files your own trusted pipeline wrote and nobody else can modify are not the concern.

## What can happen

Per the advisory (Critical, CVSS 9.8): PyTables automatically unpickles certain HDF5 attribute values when they are read. Unpickling can execute code. So a crafted file can run code chosen by its author when your program reads its metadata.

## What to do

### 1. Upgrade to 3.12.0 and turn automatic unpickling off

```python
import tables
tables.parameters.ALLOW_PICKLE = False   # for all files opened afterwards
```

or per file:

```python
with tables.open_file(path, "r", allow_pickle=False) as h5:
    ...
```

- Set the global value once at process start, before any file is opened. It does not change files that are already open (`tables/parameters.py`, 3.12.0).
- With pandas, the advisory says you can pass the same option: `pd.read_hdf(path, key, allow_pickle=False)` or `pd.HDFStore(path, allow_pickle=False)`. pandas 3.1.2 passes extra keyword arguments on to `tables.open_file()`. The global setting also covers files pandas opens without the argument.
- With unpickling off, pickled attributes come back as raw bytes instead of Python objects, and `ObjectAtom` data cannot be read (`tables/parameters.py`, 3.12.0). If your own files store Python objects in attributes, test that your code still works, and plan to move those values to plain types before the default flips.
- 3.12.0 also makes `copy_file(src, dst, allow_pickle=False)` apply the setting to the source file; before, the source was still read with unpickling on (release notes).

### 2. If you can't upgrade yet (3.11.1 and earlier have no opt-out)

1. **Find where it applies.** Search your code for `tables.open_file`, `pd.read_hdf`, `read_hdf(` and `HDFStore` in paths that handle outside files.
2. **Treat outside HDF5 files like code.** Only open them where you would accept running code from the same source.
3. **Isolate the step.** Run it in a disposable container or sandbox with no credentials or secrets, minimal privileges and no outbound network, and pass only the extracted data out.
4. **Don't rely on "I only read the data arrays".** Loading through pandas reads node attributes as part of normal operation.

## Sources

- Advisory: https://github.com/PyTables/PyTables/security/advisories/GHSA-3r7g-mq96-7hhc (dated 2026-10-03 on the advisory page)
- CVE record: https://nvd.nist.gov/vuln/detail/CVE-2026-134019
- Fix commit adding the opt-out: https://github.com/PyTables/PyTables/commit/8ae7154191676c2ab12ba36450972d0be77efde3
- Code and release notes read at tag v3.12.0 (`tables/parameters.py`, `tables/file.py`, `RELEASE_NOTES.rst`) and v3.11.1: https://github.com/PyTables/PyTables
- pandas source read at v3.1.2 (`pandas/io/pytables.py`): https://github.com/pandas-dev/pandas
- OSV entry: https://osv.dev/vulnerability/GHSA-3r7g-mq96-7hhc
- PyPI release history: https://pypi.org/project/tables/#history

This note adds no new vulnerability information. It contains no proof of concept and no crafted file. Not affiliated with PyTables or pandas. No warranty: test before production.
