# PyTables: opening an untrusted .h5 file can run code (CVE-2026-134019, GHSA-3r7g-mq96-7hhc)

**Status checked: 2026-12-16.** The latest PyTables on PyPI is 3.11.1 (2026-03-01). It has no way to switch the risky behaviour off. The opt-out exists only in the unreleased code for 3.12, and even there the risky behaviour stays on by default. Re-check the release status before acting on this note.

## Are you affected?

You are exposed if code that uses PyTables (`tables`) opens `.h5` / HDF5 files that come from somewhere you don't control: user uploads, downloaded datasets, files from partners, shared buckets.

That includes **pandas**: `pandas.read_hdf()` and `pandas.HDFStore` open files through `tables.open_file()` and read node attributes such as `pandas_type` while loading (pandas 3.1.2, `pandas/io/pytables.py`).

Files your own trusted pipeline wrote and nobody else can modify are not the concern.

## What can happen

Per the advisory (Critical, CVSS 9.8): PyTables automatically unpickles certain HDF5 attribute values when they are read. Unpickling can execute code. So a crafted file can run code chosen by its author when your program reads its metadata. Affected versions: `tables` <= 3.12. Patched versions: none listed.

## What to do now (PyTables 3.11.1 and earlier)

1. **Find where it applies.** Search your code for `tables.open_file`, `pd.read_hdf`, `read_hdf(` and `HDFStore` in paths that handle outside files.
2. **Treat outside HDF5 files like code.** Only open them where you would accept running code from the same source.
3. **If you must process outside files, isolate the step.** Run it in a disposable container or sandbox with no credentials or secrets, minimal privileges and no outbound network, and pass only the extracted data out.
4. **Don't rely on "I only read the data arrays".** Loading through pandas reads node attributes as part of normal operation.

## When 3.12 is on PyPI

Turn automatic unpickling off yourself, because the default stays on (the advisory says the default is expected to change in 3.13):

```python
import tables
tables.parameters.ALLOW_PICKLE = False   # for all files opened afterwards
```

or per file:

```python
with tables.open_file(path, "r", allow_pickle=False) as h5:
    ...
```

With pandas, the advisory says you can pass the same option: `pd.read_hdf(path, key, allow_pickle=False)` or `pd.HDFStore(path, allow_pickle=False)`. In pandas 3.1.2 these extra keyword arguments are passed on to `tables.open_file()`, so this works once PyTables 3.12 is installed. With 3.11.1 the option does not exist.

With unpickling off, pickled attributes come back as raw bytes instead of Python objects (PyTables docstring on master). If your own files store Python objects in attributes, test that your code still works, and plan to move those values to plain types.

## Sources

- Advisory: https://github.com/PyTables/PyTables/security/advisories/GHSA-3r7g-mq96-7hhc (dated 2026-10-03 on the advisory page)
- CVE record: https://nvd.nist.gov/vuln/detail/CVE-2026-134019
- Fix commit adding the opt-out: https://github.com/PyTables/PyTables/commit/8ae7154191676c2ab12ba36450972d0be77efde3
- Code read at tag v3.11.1 and on `master` (`tables/attributeset.py`, `tables/parameters.py`, `tables/file.py`): https://github.com/PyTables/PyTables
- pandas source read at v3.1.2 (`pandas/io/pytables.py`): https://github.com/pandas-dev/pandas
- PyPI release history: https://pypi.org/project/tables/#history

This note adds no new vulnerability information. It contains no proof of concept and no crafted file. Not affiliated with PyTables or pandas. No warranty: test before production.
