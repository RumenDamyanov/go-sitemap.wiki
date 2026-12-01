# 🗂️ Sitemap index

`Index` lists other sitemap files. It does not list page URLs.

```go
idx := sitemap.NewIndex()
if err := idx.Add("https://example.com/sitemap-pages.xml", time.Now()); err != nil {
    log.Fatal(err)
}
body, err := idx.XML()
```

`Add` rejects a location that is not a valid URL.
