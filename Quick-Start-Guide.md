# Quick Start Guide

Get up and running with go-sitemap in minutes!

## Installation

Install the package using Go modules:

```bash
go get github.com/rumendamyanov/go-sitemap
```

## Basic Usage

### 1. Simple Sitemap

Create a basic sitemap with just a few URLs:

```go
package main

import (
    "fmt"
    "time"

    "github.com/rumendamyanov/go-sitemap"
)

func main() {
    // Create a new sitemap
    sm := sitemap.New()

    // Add URLs
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
    sm.Add("https://example.com/about", time.Now(), 0.8, sitemap.Weekly)
    sm.Add("https://example.com/contact", time.Now(), 0.5, sitemap.Monthly)

    // Generate XML
    xml, err := sm.XML()
    if err != nil {
        panic(err)
    }

    fmt.Println(string(xml))
}
```

### 2. HTTP Handler

Use with standard net/http:

```go
package main

import (
    "net/http"
    "time"

    "github.com/rumendamyanov/go-sitemap"
)

func sitemapHandler(w http.ResponseWriter, r *http.Request) {
    sm := sitemap.New()

    // Add your URLs
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
    sm.Add("https://example.com/products", time.Now(), 0.9, sitemap.Weekly)

    // Set content type and render
    w.Header().Set("Content-Type", "application/xml")
    xml, err := sm.XML()
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    w.Write(xml)
}

func main() {
    http.HandleFunc("/sitemap.xml", sitemapHandler)
    http.ListenAndServe(":8080", nil)
}
```

## Framework Integration

### Gin

```go
package main

import (
    "time"

    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-sitemap"
    "github.com/rumendamyanov/go-sitemap/adapters/gin"
)

func main() {
    r := gin.Default()

    r.GET("/sitemap.xml", ginadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    r.Run(":8080")
}
```

### Echo

```go
package main

import (
    "time"

    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-sitemap"
    "github.com/rumendamyanov/go-sitemap/adapters/echo"
)

func main() {
    e := echo.New()

    e.GET("/sitemap.xml", echoadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    e.Start(":8080")
}
```

### Fiber

```go
package main

import (
    "time"

    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-sitemap"
    "github.com/rumendamyanov/go-sitemap/adapters/fiber"
)

func main() {
    app := fiber.New()

    app.Get("/sitemap.xml", fiberadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    app.Listen(":8080")
}
```

## Output Formats

### XML (Standard Sitemap)

```go
xml, err := sm.XML()
```

### Plain Text

```go
txt, err := sm.TXT()
```

### HTML

```go
html, err := sm.HTML()
```

### Google News

```go
news, err := sm.GoogleNews()
```

## Next Steps

- [Basic Usage](Basic-Usage.md) - Learn more about core functionality
- [Advanced Usage](Advanced-Usage.md) - Explore advanced features
- [Framework Integration](Framework-Integration.md) - Deep dive into framework adapters
- [Best Practices](Best-Practices.md) - Performance tips and recommendations

## Common Patterns

### Database Integration

```go
func generateSitemap(db *sql.DB) *sitemap.Sitemap {
    sm := sitemap.New()

    // Add static pages
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
    sm.Add("https://example.com/about", time.Now(), 0.8, sitemap.Monthly)

    // Add dynamic content from database
    rows, err := db.Query("SELECT slug, updated_at FROM articles WHERE published = true")
    if err != nil {
        return sm
    }
    defer rows.Close()

    for rows.Next() {
        var slug string
        var updatedAt time.Time
        if err := rows.Scan(&slug, &updatedAt); err != nil {
            continue
        }

        url := fmt.Sprintf("https://example.com/articles/%s", slug)
        sm.Add(url, updatedAt, 0.7, sitemap.Weekly)
    }

    return sm
}
```

### Caching

```go
func cachedSitemapHandler(cache Cache) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Check cache first
        if cached, ok := cache.Get("sitemap"); ok {
            w.Header().Set("Content-Type", "application/xml")
            w.Write(cached.([]byte))
            return
        }

        // Generate new sitemap
        sm := generateSitemap()
        xml, err := sm.XML()
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }

        // Cache for 1 hour
        cache.Set("sitemap", xml, time.Hour)

        w.Header().Set("Content-Type", "application/xml")
        w.Write(xml)
    }
}
```

## Troubleshooting

### Memory Usage

For large sitemaps (>50,000 URLs), consider:

1. **Pagination**: Split into multiple sitemap files
2. **Streaming**: Process in chunks
3. **Caching**: Cache generated sitemaps

### Performance

- Use `AddItems()` for batch operations
- Pre-allocate slices when possible
- Cache sitemap generation results

### Common Errors

**Invalid URL**: Ensure URLs are absolute and well-formed
```go
// ❌ Invalid
sm.Add("/relative-url", time.Now(), 1.0, sitemap.Daily)

// ✅ Valid
sm.Add("https://example.com/relative-url", time.Now(), 1.0, sitemap.Daily)
```

**Memory exhaustion**: For very large sitemaps, use pagination
```go
// ❌ Memory intensive for 100k+ URLs
for i := 0; i < 100000; i++ {
    sm.Add(fmt.Sprintf("https://example.com/page-%d", i), time.Now(), 0.5, sitemap.Weekly)
}

// ✅ Better approach: Use sitemap index with multiple files
```

## Need Help?

- Check the [Basic Usage](Basic-Usage) guide for more examples
- See [Advanced Usage](Advanced-Usage) for complex scenarios
- Visit the [GitHub Issues](https://github.com/rumendamyanov/go-sitemap/issues) for community support
- Read the [Contributing Guide](../blog/master/CONTRIBUTING) to help improve the project

