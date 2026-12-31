# TechSEO TLD List

**Homepage: [techseo.com/tlds](https://techseo.com/tlds)**

This repository is an opinionated, best-effort list of top-level domains (TLDs) and the second-level domains (SLDs) below them, based on different signals from the registries. An SLD is a name set aside by a registry for registrations below the name, such as `co.uk` or `com.au`. The list makes it possible to split a hostname into the subdomain(s), the domain label and the ending.

Registries change their rules at any time, and some publish more than others. Where the signals disagree, the list takes a position. The list is reviewed regularly, and corrections are welcome.

## Files

| File | Content |
|---|---|
| `tlds.json` | all TLDs with type, country, SLDs and the status of each name |
| `tlds.txt` | the same names, one per line, without the status. Lines starting with `#` are comments |

Names are stored in lowercase ASCII, so internationalized names appear in punycode. The `unicode` field in `tlds.json` holds the readable form.

## Format of tlds.json

```json
{
  "tld": "ad",
  "unicode": "ad",
  "type": "cctld",
  "round": null,
  "country": "ad",
  "slds": [
    {"domain": "ad", "unicode": "ad", "status": "verified"}
  ]
}
```

These objects are in the `tlds` array. The top of the file also holds `source` and `license` for the credit line, and `updated` with the date of the last build.

**type** has one of four values:

| Type | Meaning | Example |
|---|---|---|
| `gtld` | generic TLD, and `arpa` | `com` |
| `geotld` | TLD for a city, region or culture in one country | `paris` |
| `cctld` | country code TLD | `nl` |
| `itld` | country TLD in another script | `ಭಾರತ` |

**round** is the year of the ICANN application round for a `gtld` or `geotld`, such as `2012` for `app` and `paris`. The value is `null` for older TLDs such as `com`, and for country TLDs.

**country** is the two-letter country code. The value is `null` for `gtld`.

**status** has one of two values:

- `verified`: the signals are strong enough to treat the name as an SLD.
- `pending_verification`: in the list for now, with the review still open. These names are sometimes removed later.

## The TLD itself

The TLD is part of its own `slds` list when names are registered directly under the TLD. `uk` is there, because `example.uk` is a normal registration. `il` is missing from its own list, because registrations under `.il` only take place in SLDs such as `co.il`.

## Deeper levels

Some registries define endings with three or more parts, such as `k12.ca.us` for schools in California. These names are in the `slds` list as well, because they work in the same way as an SLD.

A hostname therefore sometimes matches several names in the list. The longest match is the right one:

| Hostname | Ending | Registered domain |
|---|---|---|
| `www.example.com` | `com` | `example.com` |
| `www.example.co.uk` | `co.uk` | `example.co.uk` |
| `www.example.k12.ca.us` | `k12.ca.us` | `example.k12.ca.us` |

A minimal version in Python:

```python
from pathlib import Path

LINES = Path("tlds.txt").read_text(encoding="utf-8").splitlines()
ENDINGS = {line for line in LINES if not line.startswith("#")}


def registered_domain(hostname: str) -> str | None:
    """Return the registered domain, or None without a known ending."""
    labels = hostname.lower().rstrip(".").split(".")
    for i in range(len(labels)):
        if ".".join(labels[i:]) in ENDINGS:
            return ".".join(labels[i - 1:]) if i else None
    return None
```

## Difference from the Public Suffix List

The Public Suffix List is a separate project with another purpose. The [Public Suffix List](https://publicsuffix.org/) tells browsers where cookies and sites are separated. This list answers another question: which names has a registry set aside as an SLD? The two lists overlap, and differ in these points:

- **The list covers registry names only.** Names such as `github.io` and `blogspot.com` are ordinary domains of a company with customers below them.
- **Names below a private domain belong to that domain.** `it.com` is an ordinary `.com` domain, even though names below `it.com` are for sale.
- **Closed SLDs stay in.** A name reserved for a government or no longer open for registration is still an SLD.
- **Every name is written out.** Every rule is a plain name, ready to match.
- **For `.us`, only names in use are included, with a few exceptions such as `fed.us`.** The state, city and school structure allows many more names than the ones in use.

## Corrections

Corrections and missing names are welcome as an [issue](https://github.com/fili/techseo-tlds/issues/new/choose). A link to a registry page or an official document is the fastest way to a correction.

## License

The list is available under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). Commercial use and changes are allowed, as long as the source is credited. This line is enough:

> [TechSEO TLD List](https://techseo.com/tlds), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

A changed version also needs a note about the changes.

Despite best efforts, data may be incomplete and errors may occur. The list comes without any warranty, and use is at your own risk. See also the full [disclaimer](https://fili.com/d).
