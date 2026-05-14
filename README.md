# Public Suffix Helper

Standalone Qt-based replacement for the old `QUrl::topLevelDomain()` behavior.

This folder is intentionally not wired into RSS Guard yet. It contains:

- `publicsuffix.h/.cpp`: small runtime helper using Qt classes only.
- `publicsuffix_data.h/.cpp`: generated Public Suffix List data.
- `generate_public_suffix_data.py`: generator from raw `public_suffix_list.dat`.

Regenerate data by downloading the current official list:

```bash
py -3 tools/publicsuffix/generate_public_suffix_data.py tools/publicsuffix
```

Or regenerate from an already downloaded file:

```bash
py -3 tools/publicsuffix/generate_public_suffix_data.py tools/publicsuffix --psl path/to/public_suffix_list.dat
```

The generated rules are converted to ACE/punycode. Runtime input is normalized
with `QUrl::toAce()`, which keeps the generated C++ source ASCII-only and avoids
source-encoding surprises.

API notes:

- `PublicSuffix::topLevelDomain("feeds.bbc.co.uk")` returns `.co.uk`.
- `PublicSuffix::registrableDomain("feeds.bbc.co.uk")` returns `bbc.co.uk`.
- `PublicSuffix::isEffectiveTld("co.uk")` returns whether the domain is a public suffix.

The Public Suffix List data is distributed under MPL 2.0; see the source list
from <https://publicsuffix.org/list/public_suffix_list.dat>.
