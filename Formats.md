# 📄 Formats

| Call | Result |
| --- | --- |
| `XML()` | XML sitemap |
| `TXT()` | One URL per line |
| `HTML()` | HTML page |
| `GoogleNews()` | Google News sitemap |
| `Mobile()` | Mobile sitemap |
| `JSON()` | JSON list |

Each call returns `[]byte` and an error.

Images, videos, translations, alternates, and Google News are options on `Add` or fields on `Item`. `WithGoogleNews` takes a `GoogleNews` value with `SiteName`, `Language`, `PublicationDate`, and `Title`.
