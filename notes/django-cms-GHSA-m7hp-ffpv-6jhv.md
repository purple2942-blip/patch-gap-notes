# django-cms: permission cache shows other sites' page tree (GHSA-m7hp-ffpv-6jhv)

**Status checked: 2026-12-16.** The advisory names 5.2.0 as the patched version, but 5.2.0 is not on PyPI (and not tagged on GitHub) yet. The fix is merged on `main`. This note covers what you can do in the meantime. Re-check the release status before acting on it.

## Are you affected?

You are affected only if **all** of these are true:

- You run django-cms **4.0.0 or later, below 5.2.0** (advisory). The latest PyPI releases on 2026-12-16 are 5.1.3 (2026-09-23) and 5.0.13 (2026-09-24), and both still have the old code.
- `CMS_PERMISSION = True` in your settings.
- One django-cms database serves **more than one site** (more than one `django.contrib.sites` Site).

Single-site installs, and installs with `CMS_PERMISSION = False`, are not affected (advisory).

## What can happen

Per the advisory: a logged-in staff user who has page permissions on one site can see other sites' page titles, slugs, URLs and tree structure in the page tree, the page changelist and page-link autocomplete. It is a read-only leak of page metadata. It does not let the user change pages. Severity: Moderate (CVSS 4.3).

## Why it happens

In django-cms 5.1.3, `cms/cache/permissions.py` builds the permission cache key from the cache prefix, the user id and the permission name (`get_cache_key`, lines 10-12). The site is not part of the key, but the cached value is computed for one site. So a value computed for site A is reused on site B. The fix (commit `450c700`) adds the site to the key.

## Stop-gap until a fixed release ships

### Option 1: turn the permission cache off (closes the gap)

```python
# settings.py
CMS_CACHE_DURATIONS = {
    'menus': 60 * 60,      # keep your current value
    'content': 60,         # keep your current value
    'permissions': 0,      # 0 = don't cache permissions
}
```

Why this works:

- `set_permission_cache` passes `CMS_CACHE_DURATIONS['permissions']` as the cache timeout (`cms/cache/permissions.py`, lines 45-46 in 5.1.3).
- Django's cache docs: "A `timeout` of `0` won't cache the value."
- `get_cache_durations()` (`cms/utils/conf.py`, 5.1.3) returns your setting as a whole, with no merge with defaults. So set all three keys. If you already set `menus` or `content`, keep your values.

Things to know:

- **Clear the cache once after deploying.** Entries stored before the change stay readable until they expire (default 1 hour). Flush the cache backend django-cms uses, or allow that time to pass.
- **Cost:** permissions are computed on every admin request, so expect more database queries in the admin. Front-end page caching is not changed.
- **Check on staging first.** A custom cache backend may treat a timeout of 0 differently from Django's built-in backends.

### Option 2: what the advisory itself suggests

- Reduce `CMS_CACHE_DURATIONS['permissions']`. This shortens the window but does not close it.
- Use a `GlobalPagePermission` scoped to the right sites instead of per-page permissions. Global permissions do not go through this cache.

### When 5.2.0 ships

Upgrade, then you can restore your old `permissions` duration. The fix changes the cache helpers to take the site as an argument (on `main`: `get_cache_key(user, site, key)`), so custom code that calls them directly with the old signature needs updating.

## Sources

- Advisory: https://github.com/django-cms/django-cms/security/advisories/GHSA-m7hp-ffpv-6jhv (published 2026-09-24 on the advisory page)
- Fix commit: https://github.com/django-cms/django-cms/commit/450c700e3beafbe00fec53654beb97c60babc0cc
- Code read at tags 5.1.3, 5.0.13 and 4.1.9, and on `main`: https://github.com/django-cms/django-cms
- PyPI release history: https://pypi.org/project/django-cms/#history
- Django cache timeout semantics: https://docs.djangoproject.com/en/5.2/topics/cache/

This note adds no new vulnerability information. It contains no reproduction steps. Not affiliated with the django-cms project. No warranty: test on staging before production.
