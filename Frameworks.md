# 🧩 Frameworks

The Gin, Echo, Fiber, and Chi adapters expose `Sitemap`, `SitemapTXT`, `SitemapHTML`, and `SitemapIndex`. Each handler receives a function that builds the document.

```go
import ginadapter "go.rumenx.com/sitemap/adapters/gin"

r.GET("/sitemap.xml", ginadapter.Sitemap(func() *sitemap.Sitemap {
    sm := sitemap.New()
    _ = sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
    return sm
}))
```

Complete servers are in `examples/gin`, `examples/echo`, `examples/fiber`, `examples/chi`, and `examples/nethttp`.
