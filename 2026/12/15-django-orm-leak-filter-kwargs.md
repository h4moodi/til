# ORM Leaks: When Users Control Django `filter()` Keys

*Web application vulnerabilities & exploitation · 2026-12-15*

## What it is

An ORM leak happens when an API lets the client choose *which field and operator* to filter on, not just the value. In Django, `__` in a lookup key follows relations, so a filter on a harmless model can reach `User.password` through a foreign key. The query is fully parameterized and the sensitive field never appears in the response. The leak is whether rows come back.

## Example

Vulnerable view:

```python
Article.objects.filter(**request.data)   # client controls the keys
```

Oracle check, for a target you are authorized to test:

```json
{"author__password__startswith": "pbkdf2_sha256$"}
{"author__password__startswith": "not-a-hash"}
```

- `author__password`: joins `Article` to `User` and selects the hash column.
- `__startswith`: matches part of a value, so a secret can be confirmed piece by piece.
- Rows for the first request and none for the second confirm the leak (with Django's default hasher). That is enough for a report.

Fix: map public parameter names to fixed lookups.

```python
ALLOWED = {"title": "title__icontains", "author": "author__username"}
lookups = {ALLOWED[k]: v for k, v in request.query_params.items() if k in ALLOWED}
Article.objects.filter(**lookups)        # unknown keys are dropped
```

## When to use it / why it matters

- **Offensive:** look for search endpoints that accept field names or operators (`field__contains`, `filter[x][op]`). Password hashes are the classic target, but reset tokens and API keys are worse because they need no cracking.
- **Gotchas:** hiding the field in the serializer does nothing, because the filter runs in the database. Denylists are fragile: Harbor's (Beego ORM, CVE-2025-30086) took several patches before it settled on an operator allowlist.
- **Related bug:** the same `**user_dict` pattern allowed real SQL injection through the `_connector` key (CVE-2025-64459, fixed in Django 5.2.8, 5.1.14 and 4.2.26). Patching closes that injection, not the ORM leak.
- **Detection:** grep for `filter(**`, `exclude(**`, `get(**` and `Q(**`, or run elttam's Semgrep rules. In logs, alert on parameter names containing `__password` or `__token`, and on long runs of near-identical filter requests.

## Sources

- [elttam: plORMbing your Django ORM](https://www.elttam.com/blog/plormbing-your-django-orm/)
- [elttam: Leaking More Than You Joined For](https://elttam.com/blog/leaking-more-than-you-joined-for)
- [Django security releases, 5 November 2025 (CVE-2025-64459)](https://www.djangoproject.com/weblog/2025/nov/05/security-releases/)
