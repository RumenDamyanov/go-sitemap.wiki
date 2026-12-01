# ⚡ Quick Start

`Add` returns an error. The arguments are the URL, last modification, priority, change frequency, then optional fields.

```go
sm := sitemap.New()

err := sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
if err != nil {
    log.Fatal(err)
}

err = sm.Add("https://example.com/about", time.Now(), 0.8, sitemap.Monthly,
    sitemap.WithImages([]sitemap.Image{{
        URL:   "https://example.com/img/about.jpg",
        Title: "About Us",
    }}),
)

xml, err := sm.XML()
```

`AddItem` takes a `sitemap.Item`. The URL field on that struct is `URL`, not `Loc`.
