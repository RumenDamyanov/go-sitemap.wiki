# Framework Integration

Learn how to integrate go-sitemap with popular Go web frameworks.

## Table of Contents

- [Standard net/http](#standard-nethttp)
- [Gin Framework](#gin-framework)
- [Echo Framework](#echo-framework)
- [Fiber Framework](#fiber-framework)
- [Chi Router](#chi-router)
- [Custom Integration](#custom-integration)

## Standard net/http

The most basic integration uses the standard library:

```go
package main

import (
    "net/http"
    "time"

    "github.com/rumendamyanov/go-sitemap"
)

func sitemapHandler(w http.ResponseWriter, r *http.Request) {
    sm := sitemap.New()
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)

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

## Gin Framework

Gin provides the most concise integration with adapters:

### Using Adapters (Recommended)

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

    // Simple sitemap
    r.GET("/sitemap.xml", ginadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    // Different formats
    r.GET("/sitemap.txt", ginadapter.SitemapTXT(generateSitemap))
    r.GET("/sitemap.html", ginadapter.SitemapHTML(generateSitemap))

    r.Run(":8080")
}

func generateSitemap() *sitemap.Sitemap {
    sm := sitemap.New()
    // Add your URLs here
    return sm
}
```

### Manual Integration

```go
func customSitemapHandler(c *gin.Context) {
    sm := sitemap.New()

    // Access Gin context for dynamic sitemaps
    userID := c.Param("userID")
    if userID != "" {
        url := fmt.Sprintf("https://example.com/user/%s", userID)
        sm.Add(url, time.Now(), 0.7, sitemap.Weekly)
    }

    xml, err := sm.XML()
    if err != nil {
        c.AbortWithStatus(500)
        return
    }

    c.Header("Content-Type", "application/xml")
    c.Data(200, "application/xml", xml)
}
```

### Middleware Integration

```go
func SitemapMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Log sitemap requests
        if strings.HasSuffix(c.Request.URL.Path, "sitemap.xml") {
            log.Printf("Sitemap requested from IP: %s", c.ClientIP())
        }
        c.Next()
    }
}

func main() {
    r := gin.Default()
    r.Use(SitemapMiddleware())

    r.GET("/sitemap.xml", ginadapter.Sitemap(generateSitemap))
    r.Run(":8080")
}
```

## Echo Framework

Echo integration is similarly straightforward:

### Using Adapters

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

    // Simple sitemap
    e.GET("/sitemap.xml", echoadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    // Different formats
    e.GET("/sitemap.txt", echoadapter.SitemapTXT(generateSitemap))
    e.GET("/sitemap.html", echoadapter.SitemapHTML(generateSitemap))

    e.Start(":8080")
}
```

### Manual Integration

```go
func customSitemapHandler(c echo.Context) error {
    sm := sitemap.New()

    // Access Echo context
    query := c.QueryParam("category")
    if query != "" {
        url := fmt.Sprintf("https://example.com/category/%s", query)
        sm.Add(url, time.Now(), 0.8, sitemap.Weekly)
    }

    xml, err := sm.XML()
    if err != nil {
        return c.NoContent(500)
    }

    return c.Blob(200, "application/xml", xml)
}
```

### Middleware Integration

```go
func SitemapLogger() echo.MiddlewareFunc {
    return echo.MiddlewareFunc(func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            if strings.Contains(c.Request().URL.Path, "sitemap") {
                log.Printf("Sitemap request: %s", c.Request().URL.Path)
            }
            return next(c)
        }
    })
}

func main() {
    e := echo.New()
    e.Use(SitemapLogger())

    e.GET("/sitemap.xml", echoadapter.Sitemap(generateSitemap))
    e.Start(":8080")
}
```

## Fiber Framework

Fiber integration follows the same patterns:

### Using Adapters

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

    // Simple sitemap
    app.Get("/sitemap.xml", fiberadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    // Different formats
    app.Get("/sitemap.txt", fiberadapter.SitemapTXT(generateSitemap))
    app.Get("/sitemap.html", fiberadapter.SitemapHTML(generateSitemap))

    app.Listen(":8080")
}
```

### Manual Integration

```go
func customSitemapHandler(c *fiber.Ctx) error {
    sm := sitemap.New()

    // Access Fiber context
    userAgent := c.Get("User-Agent")
    if strings.Contains(userAgent, "bot") {
        // Add bot-specific URLs
        sm.Add("https://example.com/robots.txt", time.Now(), 0.5, sitemap.Monthly)
    }

    xml, err := sm.XML()
    if err != nil {
        return c.SendStatus(500)
    }

    c.Set("Content-Type", "application/xml")
    return c.Send(xml)
}
```

## Chi Router

Chi works with standard HTTP handlers:

### Using Adapters

```go
package main

import (
    "time"

    "github.com/go-chi/chi/v5"
    "github.com/rumendamyanov/go-sitemap"
    "github.com/rumendamyanov/go-sitemap/adapters/chi"
)

func main() {
    r := chi.NewRouter()

    // Simple sitemap
    r.Get("/sitemap.xml", chiadapter.Sitemap(func() *sitemap.Sitemap {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
        return sm
    }))

    // Different formats
    r.Get("/sitemap.txt", chiadapter.SitemapTXT(generateSitemap))
    r.Get("/sitemap.html", chiadapter.SitemapHTML(generateSitemap))

    http.ListenAndServe(":8080", r)
}
```

### With URL Parameters

```go
func dynamicSitemapHandler(w http.ResponseWriter, r *http.Request) {
    category := chi.URLParam(r, "category")

    sm := sitemap.New()

    // Add category-specific URLs
    if category != "" {
        baseURL := fmt.Sprintf("https://example.com/category/%s", category)
        sm.Add(baseURL, time.Now(), 0.8, sitemap.Weekly)

        // Add sub-pages
        for i := 1; i <= 10; i++ {
            url := fmt.Sprintf("%s/page/%d", baseURL, i)
            sm.Add(url, time.Now(), 0.6, sitemap.Monthly)
        }
    }

    w.Header().Set("Content-Type", "application/xml")
    xml, _ := sm.XML()
    w.Write(xml)
}

func main() {
    r := chi.NewRouter()
    r.Get("/sitemap-{category}.xml", dynamicSitemapHandler)
    http.ListenAndServe(":8080", r)
}
```

## Custom Integration

For frameworks not covered by adapters:

### Generic HTTP Handler

```go
func CreateSitemapHandler(generator func() *sitemap.Sitemap) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        sm := generator()
        if sm == nil {
            http.Error(w, "Failed to generate sitemap", 500)
            return
        }

        // Determine format from Accept header or query param
        format := r.URL.Query().Get("format")
        if format == "" {
            accept := r.Header.Get("Accept")
            switch {
            case strings.Contains(accept, "text/html"):
                format = "html"
            case strings.Contains(accept, "text/plain"):
                format = "txt"
            default:
                format = "xml"
            }
        }

        var data []byte
        var contentType string
        var err error

        switch format {
        case "html":
            data, err = sm.HTML()
            contentType = "text/html"
        case "txt":
            data, err = sm.TXT()
            contentType = "text/plain"
        default:
            data, err = sm.XML()
            contentType = "application/xml"
        }

        if err != nil {
            http.Error(w, err.Error(), 500)
            return
        }

        w.Header().Set("Content-Type", contentType)
        w.Write(data)
    }
}
```

### With Caching

```go
type CachedSitemapHandler struct {
    generator func() *sitemap.Sitemap
    cache     map[string]CacheEntry
    cacheMu   sync.RWMutex
    ttl       time.Duration
}

type CacheEntry struct {
    Data      []byte
    Generated time.Time
}

func NewCachedSitemapHandler(generator func() *sitemap.Sitemap, ttl time.Duration) *CachedSitemapHandler {
    return &CachedSitemapHandler{
        generator: generator,
        cache:     make(map[string]CacheEntry),
        ttl:       ttl,
    }
}

func (h *CachedSitemapHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    format := r.URL.Query().Get("format")
    if format == "" {
        format = "xml"
    }

    cacheKey := fmt.Sprintf("sitemap_%s", format)

    h.cacheMu.RLock()
    entry, exists := h.cache[cacheKey]
    h.cacheMu.RUnlock()

    if exists && time.Since(entry.Generated) < h.ttl {
        w.Header().Set("Content-Type", getContentType(format))
        w.Write(entry.Data)
        return
    }

    // Generate fresh sitemap
    sm := h.generator()
    if sm == nil {
        http.Error(w, "Failed to generate sitemap", 500)
        return
    }

    var data []byte
    var err error

    switch format {
    case "html":
        data, err = sm.HTML()
    case "txt":
        data, err = sm.TXT()
    default:
        data, err = sm.XML()
    }

    if err != nil {
        http.Error(w, err.Error(), 500)
        return
    }

    // Cache the result
    h.cacheMu.Lock()
    h.cache[cacheKey] = CacheEntry{
        Data:      data,
        Generated: time.Now(),
    }
    h.cacheMu.Unlock()

    w.Header().Set("Content-Type", getContentType(format))
    w.Write(data)
}

func getContentType(format string) string {
    switch format {
    case "html":
        return "text/html"
    case "txt":
        return "text/plain"
    default:
        return "application/xml"
    }
}
```

## Best Practices

### 1. Error Handling

Always handle errors gracefully:

```go
func sitemapHandler(c *gin.Context) {
    sm := generateSitemap()

    xml, err := sm.XML()
    if err != nil {
        log.Printf("Failed to generate sitemap: %v", err)
        c.AbortWithStatus(500)
        return
    }

    c.Header("Content-Type", "application/xml")
    c.Data(200, "application/xml", xml)
}
```

### 2. Caching

Cache sitemaps to avoid regenerating on every request:

```go
var (
    sitemapCache []byte
    cacheTime    time.Time
    cacheMu      sync.RWMutex
)

const cacheTTL = 1 * time.Hour

func getCachedSitemap() []byte {
    cacheMu.RLock()
    defer cacheMu.RUnlock()

    if time.Since(cacheTime) > cacheTTL {
        return nil // Cache expired
    }

    return sitemapCache
}

func setCachedSitemap(data []byte) {
    cacheMu.Lock()
    defer cacheMu.Unlock()

    sitemapCache = data
    cacheTime = time.Now()
}
```

### 3. Content Negotiation

Support multiple formats based on request:

```go
func sitemapHandler(c *gin.Context) {
    sm := generateSitemap()

    format := c.Query("format")
    if format == "" {
        // Detect from Accept header
        accept := c.GetHeader("Accept")
        if strings.Contains(accept, "text/html") {
            format = "html"
        } else if strings.Contains(accept, "text/plain") {
            format = "txt"
        } else {
            format = "xml"
        }
    }

    switch format {
    case "html":
        html, _ := sm.HTML()
        c.Data(200, "text/html", html)
    case "txt":
        txt, _ := sm.TXT()
        c.Data(200, "text/plain", txt)
    default:
        xml, _ := sm.XML()
        c.Data(200, "application/xml", xml)
    }
}
```

### 4. Security Headers

Add appropriate security headers:

```go
func sitemapHandler(w http.ResponseWriter, r *http.Request) {
    // Security headers
    w.Header().Set("X-Content-Type-Options", "nosniff")
    w.Header().Set("X-Frame-Options", "DENY")
    w.Header().Set("Cache-Control", "public, max-age=3600")

    sm := generateSitemap()
    xml, _ := sm.XML()

    w.Header().Set("Content-Type", "application/xml")
    w.Write(xml)
}
```

## Next Steps

- [Best Practices](Best-Practices) - Performance tips and recommendations
- [Advanced Usage](Advanced-Usage) - Complex scenarios and optimization
- [Quick Start](Quick-Start) - Get up and running quickly
