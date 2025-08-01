# Best Practices

Performance tips and recommendations for using go-sitemap effectively.

## Table of Contents

- [Performance Optimization](#performance-optimization)
- [Memory Management](#memory-management)
- [SEO Best Practices](#seo-best-practices)
- [Security Considerations](#security-considerations)
- [Caching Strategies](#caching-strategies)
- [Error Handling](#error-handling)
- [Testing](#testing)

## Performance Optimization

### 1. Pre-allocate Slices

When you know the approximate number of URLs:

```go
func generateLargeSitemap(urlCount int) *sitemap.Sitemap {
    opts := &sitemap.Options{
        MaxURLs:     urlCount,
        PreAllocate: true, // Pre-allocate slice capacity
    }

    sm := sitemap.NewWithOptions(opts)

    // Add URLs...
    return sm
}
```

### 2. Batch Operations

Use `AddItems()` for bulk operations:

```go
// ❌ Slower - individual adds
for _, url := range urls {
    sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
}

// ✅ Faster - batch add
items := make([]sitemap.Item, len(urls))
for i, url := range urls {
    items[i] = sitemap.Item{
        URL:        url,
        LastMod:    time.Now(),
        Priority:   0.5,
        ChangeFreq: sitemap.Weekly,
    }
}
sm.AddItems(items)
```

### 3. Concurrent Generation

For multiple sitemaps, generate concurrently:

```go
func generateSitemapsConcurrently(categories []string) ([]*sitemap.Sitemap, error) {
    var wg sync.WaitGroup
    sitemaps := make([]*sitemap.Sitemap, len(categories))
    errors := make([]error, len(categories))

    for i, category := range categories {
        wg.Add(1)
        go func(index int, cat string) {
            defer wg.Done()

            sm, err := generateCategorySitemap(cat)
            if err != nil {
                errors[index] = err
                return
            }
            sitemaps[index] = sm
        }(i, category)
    }

    wg.Wait()

    // Check for errors
    for _, err := range errors {
        if err != nil {
            return nil, err
        }
    }

    return sitemaps, nil
}
```

### 4. Efficient Database Queries

Optimize database queries for sitemap generation:

```go
func generateSitemapFromDB(db *sql.DB) (*sitemap.Sitemap, error) {
    // ❌ Inefficient - N+1 queries
    // rows, _ := db.Query("SELECT id FROM pages")
    // for rows.Next() {
    //     var id int
    //     rows.Scan(&id)
    //     page := getPageDetails(id) // Separate query for each page
    // }

    // ✅ Efficient - single query with all data
    query := `
        SELECT url, updated_at, priority, title, image_url
        FROM pages
        WHERE published = true
        ORDER BY priority DESC, updated_at DESC
    `

    rows, err := db.Query(query)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    sm := sitemap.New()
    for rows.Next() {
        var url, title, imageURL string
        var updatedAt time.Time
        var priority float64

        err := rows.Scan(&url, &updatedAt, &priority, &title, &imageURL)
        if err != nil {
            continue
        }

        var images []sitemap.Image
        if imageURL != "" {
            images = append(images, sitemap.Image{
                URL:   imageURL,
                Title: title,
            })
        }

        sm.Add(url, updatedAt, priority, sitemap.Weekly,
            sitemap.WithTitle(title),
            sitemap.WithImages(images),
        )
    }

    return sm, nil
}
```

## Memory Management

### 1. Large Sitemaps

For sitemaps with many URLs, consider splitting:

```go
const MaxURLsPerSitemap = 50000

func generateLargeSitemap(urls []string) ([]*sitemap.Sitemap, error) {
    var sitemaps []*sitemap.Sitemap

    for i := 0; i < len(urls); i += MaxURLsPerSitemap {
        end := i + MaxURLsPerSitemap
        if end > len(urls) {
            end = len(urls)
        }

        sm := sitemap.New()
        for _, url := range urls[i:end] {
            sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
        }

        sitemaps = append(sitemaps, sm)
    }

    return sitemaps, nil
}
```

### 2. Memory Cleanup

Clear sitemaps after processing:

```go
func processSitemap(sm *sitemap.Sitemap) error {
    // Generate XML
    xml, err := sm.XML()
    if err != nil {
        return err
    }

    // Save to file
    err = os.WriteFile("sitemap.xml", xml, 0644)

    // Clear memory for large sitemaps
    sm.Clear()

    return err
}
```

### 3. Streaming for Very Large Datasets

For extremely large datasets, consider streaming:

```go
func streamSitemapGeneration(w io.Writer, urlChan <-chan string) error {
    w.Write([]byte(`<?xml version="1.0" encoding="UTF-8"?>`))
    w.Write([]byte(`<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`))

    for url := range urlChan {
        entry := fmt.Sprintf(`
    <url>
        <loc>%s</loc>
        <lastmod>%s</lastmod>
        <changefreq>weekly</changefreq>
        <priority>0.5</priority>
    </url>`, html.EscapeString(url), time.Now().Format(time.RFC3339))

        w.Write([]byte(entry))
    }

    w.Write([]byte(`</urlset>`))
    return nil
}
```

## SEO Best Practices

### 1. Proper URL Structure

```go
// ✅ Good URL structure
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
sm.Add("https://example.com/products/", time.Now(), 0.9, sitemap.Weekly)
sm.Add("https://example.com/products/category/electronics", time.Now(), 0.8, sitemap.Weekly)

// ❌ Avoid query parameters and fragments
// sm.Add("https://example.com/products?category=electronics&sort=price#top", ...)
```

### 2. Meaningful Priorities

Use priority values strategically:

```go
func addPageWithSEOPriority(sm *sitemap.Sitemap, url, pageType string) {
    var priority float64
    var changeFreq sitemap.ChangeFreq

    switch pageType {
    case "homepage":
        priority = 1.0
        changeFreq = sitemap.Daily
    case "category":
        priority = 0.9
        changeFreq = sitemap.Weekly
    case "product":
        priority = 0.8
        changeFreq = sitemap.Weekly
    case "blog_post":
        priority = 0.7
        changeFreq = sitemap.Monthly
    case "static_page":
        priority = 0.5
        changeFreq = sitemap.Yearly
    default:
        priority = 0.5
        changeFreq = sitemap.Monthly
    }

    sm.Add(url, time.Now(), priority, changeFreq)
}
```

### 3. Accurate Last Modified Dates

```go
func addPageWithAccurateDate(sm *sitemap.Sitemap, page Page) {
    // Use actual last modified date, not current time
    lastMod := page.UpdatedAt
    if lastMod.IsZero() {
        lastMod = page.CreatedAt
    }

    sm.Add(page.URL, lastMod, page.Priority, sitemap.Weekly,
        sitemap.WithTitle(page.Title),
    )
}
```

### 4. Include Rich Media

```go
func addProductWithMedia(sm *sitemap.Sitemap, product Product) {
    var images []sitemap.Image
    for _, img := range product.Images {
        images = append(images, sitemap.Image{
            URL:     img.URL,
            Title:   img.Title,
            Caption: img.Description,
        })
    }

    var videos []sitemap.Video
    if product.VideoURL != "" {
        videos = append(videos, sitemap.Video{
            ThumbnailURL: product.VideoThumbnail,
            Title:        "Product Demo: " + product.Name,
            Description:  product.VideoDescription,
            ContentURL:   product.VideoURL,
            Duration:     product.VideoDuration,
        })
    }

    sm.Add(product.URL, product.UpdatedAt, 0.8, sitemap.Weekly,
        sitemap.WithTitle(product.Name),
        sitemap.WithImages(images),
        sitemap.WithVideos(videos),
    )
}
```

## Security Considerations

### 1. Input Validation

Always validate URLs before adding:

```go
func addURLSafely(sm *sitemap.Sitemap, rawURL string) error {
    // Parse and validate URL
    u, err := url.Parse(rawURL)
    if err != nil {
        return fmt.Errorf("invalid URL: %w", err)
    }

    // Check scheme
    if u.Scheme != "https" && u.Scheme != "http" {
        return fmt.Errorf("invalid scheme: %s", u.Scheme)
    }

    // Check if URL is absolute
    if !u.IsAbs() {
        return fmt.Errorf("URL must be absolute: %s", rawURL)
    }

    // Optional: Check domain whitelist
    allowedDomains := []string{"example.com", "www.example.com"}
    if !contains(allowedDomains, u.Host) {
        return fmt.Errorf("domain not allowed: %s", u.Host)
    }

    return sm.Add(rawURL, time.Now(), 0.5, sitemap.Weekly)
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if s == item {
            return true
        }
    }
    return false
}
```

### 2. Rate Limiting

Implement rate limiting for sitemap endpoints:

```go
func rateLimitedSitemapHandler(limiter *rate.Limiter) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        if !limiter.Allow() {
            http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
            return
        }

        // Generate sitemap...
    }
}
```

### 3. Access Control

Restrict access if needed:

```go
func secureSitemapHandler(w http.ResponseWriter, r *http.Request) {
    // Check IP whitelist for admin sitemaps
    clientIP := getClientIP(r)
    if !isAllowedIP(clientIP) {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }

    // Generate sitemap...
}
```

## Caching Strategies

### 1. In-Memory Caching

```go
type SitemapCache struct {
    data      map[string]CacheEntry
    mu        sync.RWMutex
    ttl       time.Duration
    maxSize   int
}

type CacheEntry struct {
    Data      []byte
    Generated time.Time
}

func (c *SitemapCache) Get(key string) ([]byte, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()

    entry, exists := c.data[key]
    if !exists || time.Since(entry.Generated) > c.ttl {
        return nil, false
    }

    return entry.Data, true
}

func (c *SitemapCache) Set(key string, data []byte) {
    c.mu.Lock()
    defer c.mu.Unlock()

    // Simple eviction: remove oldest if at capacity
    if len(c.data) >= c.maxSize {
        var oldestKey string
        var oldestTime time.Time

        for k, v := range c.data {
            if oldestTime.IsZero() || v.Generated.Before(oldestTime) {
                oldestKey = k
                oldestTime = v.Generated
            }
        }

        if oldestKey != "" {
            delete(c.data, oldestKey)
        }
    }

    c.data[key] = CacheEntry{
        Data:      data,
        Generated: time.Now(),
    }
}
```

### 2. Redis Caching

```go
func generateCachedSitemap(redisClient *redis.Client, key string, generator func() *sitemap.Sitemap) ([]byte, error) {
    // Try to get from cache
    cached, err := redisClient.Get(key).Bytes()
    if err == nil {
        return cached, nil
    }

    // Generate new sitemap
    sm := generator()
    xml, err := sm.XML()
    if err != nil {
        return nil, err
    }

    // Cache for 1 hour
    redisClient.Set(key, xml, time.Hour)

    return xml, nil
}
```

### 3. File-based Caching

```go
func generateCachedSitemapFile(filename string, ttl time.Duration, generator func() *sitemap.Sitemap) ([]byte, error) {
    // Check if cached file exists and is recent
    if info, err := os.Stat(filename); err == nil {
        if time.Since(info.ModTime()) < ttl {
            return os.ReadFile(filename)
        }
    }

    // Generate new sitemap
    sm := generator()
    xml, err := sm.XML()
    if err != nil {
        return nil, err
    }

    // Save to file
    err = os.WriteFile(filename, xml, 0644)
    if err != nil {
        return nil, err
    }

    return xml, nil
}
```

## Error Handling

### 1. Graceful Degradation

```go
func generateSitemapWithFallback(db *sql.DB) *sitemap.Sitemap {
    sm := sitemap.New()

    // Always add essential pages
    essentialPages := []string{
        "https://example.com/",
        "https://example.com/about",
        "https://example.com/contact",
    }

    for _, url := range essentialPages {
        sm.Add(url, time.Now(), 0.8, sitemap.Monthly)
    }

    // Try to add dynamic content
    if db != nil {
        if err := addDynamicContent(sm, db); err != nil {
            log.Printf("Failed to add dynamic content: %v", err)
            // Continue with essential pages only
        }
    }

    return sm
}
```

### 2. Validation and Recovery

```go
func addURLWithValidation(sm *sitemap.Sitemap, rawURL string, priority float64) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Recovered from panic while adding URL %s: %v", rawURL, r)
        }
    }()

    if err := sm.Add(rawURL, time.Now(), priority, sitemap.Weekly); err != nil {
        log.Printf("Failed to add URL %s: %v", rawURL, err)
    }
}
```

## Testing

### 1. Unit Tests

```go
func TestSitemapGeneration(t *testing.T) {
    sm := sitemap.New()

    testCases := []struct {
        url        string
        priority   float64
        expectError bool
    }{
        {"https://example.com/", 1.0, false},
        {"invalid-url", 1.0, true},
        {"https://example.com/page", 2.0, true}, // Invalid priority
    }

    for _, tc := range testCases {
        err := sm.Add(tc.url, time.Now(), tc.priority, sitemap.Daily)

        if tc.expectError && err == nil {
            t.Errorf("Expected error for URL %s", tc.url)
        }

        if !tc.expectError && err != nil {
            t.Errorf("Unexpected error for URL %s: %v", tc.url, err)
        }
    }
}
```

### 2. Integration Tests

```go
func TestSitemapHTTPHandler(t *testing.T) {
    handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        sm := sitemap.New()
        sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)

        xml, _ := sm.XML()
        w.Header().Set("Content-Type", "application/xml")
        w.Write(xml)
    })

    req := httptest.NewRequest("GET", "/sitemap.xml", nil)
    rec := httptest.NewRecorder()

    handler.ServeHTTP(rec, req)

    if rec.Code != http.StatusOK {
        t.Errorf("Expected status 200, got %d", rec.Code)
    }

    if !strings.Contains(rec.Body.String(), "https://example.com/") {
        t.Error("Response should contain the URL")
    }
}
```

### 3. Performance Tests

```go
func BenchmarkSitemapGeneration(b *testing.B) {
    for i := 0; i < b.N; i++ {
        sm := sitemap.New()

        for j := 0; j < 1000; j++ {
            url := fmt.Sprintf("https://example.com/page-%d", j)
            sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
        }

        sm.XML()
    }
}
```

## Monitoring and Metrics

### 1. Performance Monitoring

```go
func monitoredSitemapHandler(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    defer func() {
        duration := time.Since(start)
        log.Printf("Sitemap generation took %v", duration)

        // Record metrics (using your preferred metrics library)
        // metrics.RecordSitemapGenerationTime(duration)
    }()

    sm := generateSitemap()
    xml, _ := sm.XML()

    w.Header().Set("Content-Type", "application/xml")
    w.Write(xml)
}
```

### 2. Error Tracking

```go
func sitemapHandlerWithErrorTracking(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Panic in sitemap handler: %v", r)
            // Send to error tracking service
            // errorTracker.ReportPanic(r)
            http.Error(w, "Internal Server Error", 500)
        }
    }()

    sm, err := generateSitemap()
    if err != nil {
        log.Printf("Failed to generate sitemap: %v", err)
        // errorTracker.ReportError(err)
        http.Error(w, "Failed to generate sitemap", 500)
        return
    }

    xml, err := sm.XML()
    if err != nil {
        log.Printf("Failed to serialize sitemap: %v", err)
        // errorTracker.ReportError(err)
        http.Error(w, "Failed to serialize sitemap", 500)
        return
    }

    w.Header().Set("Content-Type", "application/xml")
    w.Write(xml)
}
```

## Next Steps

- [Advanced Usage](Advanced-Usage) - Complex scenarios and optimization
- [Framework Integration](Framework-Integration) - Deep dive into framework adapters
- [Quick Start](Quick-Start) - Get up and running quickly
