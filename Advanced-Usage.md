# Advanced Usage

Explore advanced features and optimization techniques for go-sitemap.

## Table of Contents

- [Sitemap Index](#sitemap-index)
- [Large Sitemaps](#large-sitemaps)
- [Streaming Generation](#streaming-generation)
- [Custom Templates](#custom-templates)
- [Performance Optimization](#performance-optimization)
- [Memory Management](#memory-management)
- [Advanced Examples](#advanced-examples)

## Sitemap Index

When you have more than 50,000 URLs, use a sitemap index:

```go
package main

import (
    "fmt"
    "time"

    "github.com/rumendamyanov/go-sitemap"
)

func generateSitemapIndex() {
    index := sitemap.NewIndex()

    // Add individual sitemaps
    index.Add("https://example.com/sitemap-products.xml", time.Now())
    index.Add("https://example.com/sitemap-blog.xml", time.Now())
    index.Add("https://example.com/sitemap-news.xml", time.Now())

    // Generate index XML
    xml, err := index.XML()
    if err != nil {
        panic(err)
    }

    fmt.Println(string(xml))
}
```

### Automatic Splitting

Automatically split large sitemaps:

```go
func generateLargeSitemap(urls []string) []*sitemap.Sitemap {
    const maxURLsPerSitemap = 50000
    var sitemaps []*sitemap.Sitemap

    for i := 0; i < len(urls); i += maxURLsPerSitemap {
        sm := sitemap.New()
        end := i + maxURLsPerSitemap
        if end > len(urls) {
            end = len(urls)
        }

        for _, url := range urls[i:end] {
            sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
        }

        sitemaps = append(sitemaps, sm)
    }

    return sitemaps
}
```

## Large Sitemaps

### Memory-Efficient Processing

For very large datasets, process in chunks:

```go
func generateHugeSitemap(db *sql.DB) error {
    const batchSize = 1000
    const maxURLsPerSitemap = 50000

    offset := 0
    sitemapIndex := 0
    currentSitemap := sitemap.New()

    for {
        // Query batch of URLs
        query := `SELECT url, updated_at, priority FROM pages
                  ORDER BY id LIMIT ? OFFSET ?`
        rows, err := db.Query(query, batchSize, offset)
        if err != nil {
            return err
        }

        var rowCount int
        for rows.Next() {
            var url string
            var updatedAt time.Time
            var priority float64

            if err := rows.Scan(&url, &updatedAt, &priority); err != nil {
                continue
            }

            currentSitemap.Add(url, updatedAt, priority, sitemap.Weekly)
            rowCount++

            // Check if sitemap is full
            if currentSitemap.Count() >= maxURLsPerSitemap {
                if err := saveSitemap(currentSitemap, sitemapIndex); err != nil {
                    return err
                }
                sitemapIndex++
                currentSitemap = sitemap.New()
            }
        }
        rows.Close()

        // No more rows
        if rowCount == 0 {
            break
        }

        offset += batchSize
    }

    // Save final sitemap if it has URLs
    if currentSitemap.Count() > 0 {
        return saveSitemap(currentSitemap, sitemapIndex)
    }

    return nil
}

func saveSitemap(sm *sitemap.Sitemap, index int) error {
    xml, err := sm.XML()
    if err != nil {
        return err
    }

    filename := fmt.Sprintf("sitemap-%d.xml", index)
    return os.WriteFile(filename, xml, 0644)
}
```

## Streaming Generation

For real-time sitemap generation without memory buildup:

```go
func streamSitemap(w http.ResponseWriter, urls <-chan URL) error {
    w.Header().Set("Content-Type", "application/xml")

    // Write XML header
    w.Write([]byte(`<?xml version="1.0" encoding="UTF-8"?>`))
    w.Write([]byte(`<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`))

    // Stream URLs
    for url := range urls {
        entry := fmt.Sprintf(`
    <url>
        <loc>%s</loc>
        <lastmod>%s</lastmod>
        <priority>%.1f</priority>
        <changefreq>%s</changefreq>
    </url>`,
            html.EscapeString(url.URL),
            url.LastMod.Format(time.RFC3339),
            url.Priority,
            url.ChangeFreq,
        )

        if _, err := w.Write([]byte(entry)); err != nil {
            return err
        }

        // Flush periodically
        if flusher, ok := w.(http.Flusher); ok {
            flusher.Flush()
        }
    }

    // Write XML footer
    w.Write([]byte(`</urlset>`))
    return nil
}
```

## Custom Templates

Create custom sitemap formats:

```go
type CustomSitemap struct {
    *sitemap.Sitemap
    Theme     string
    Copyright string
}

func (cs *CustomSitemap) HTML() ([]byte, error) {
    tmpl := `<!DOCTYPE html>
<html>
<head>
    <title>{{.Title}} Sitemap</title>
    <style>
        body { font-family: Arial, sans-serif; }
        .url { margin: 10px 0; padding: 10px; border: 1px solid #ddd; }
        .priority { color: #666; }
    </style>
</head>
<body>
    <h1>{{.Title}} Sitemap</h1>
    {{range .URLs}}
    <div class="url">
        <a href="{{.URL}}">{{.URL}}</a>
        <div class="priority">Priority: {{.Priority}}</div>
        <div>Last Modified: {{.LastMod.Format "2006-01-02"}}</div>
    </div>
    {{end}}
    <footer>{{.Copyright}}</footer>
</body>
</html>`

    t, err := template.New("sitemap").Parse(tmpl)
    if err != nil {
        return nil, err
    }

    var buf bytes.Buffer
    err = t.Execute(&buf, struct {
        Title     string
        URLs      []sitemap.Item
        Copyright string
    }{
        Title:     "Custom",
        URLs:      cs.Items(),
        Copyright: cs.Copyright,
    })

    return buf.Bytes(), err
}
```

## Performance Optimization

### Pre-allocation

For known sizes, pre-allocate slices:

```go
func generateOptimizedSitemap(expectedURLs int) *sitemap.Sitemap {
    sm := sitemap.NewWithOptions(&sitemap.Options{
        MaxURLs:     expectedURLs,
        PreAllocate: true,
    })

    // URLs are added to pre-allocated slice
    for i := 0; i < expectedURLs; i++ {
        url := fmt.Sprintf("https://example.com/page-%d", i)
        sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
    }

    return sm
}
```

### Concurrent Generation

Generate sitemaps concurrently:

```go
func generateConcurrentSitemaps(urlGroups [][]string) ([]*sitemap.Sitemap, error) {
    var wg sync.WaitGroup
    sitemaps := make([]*sitemap.Sitemap, len(urlGroups))
    errors := make([]error, len(urlGroups))

    for i, urls := range urlGroups {
        wg.Add(1)
        go func(index int, urls []string) {
            defer wg.Done()

            sm := sitemap.New()
            for _, url := range urls {
                if err := sm.Add(url, time.Now(), 0.5, sitemap.Weekly); err != nil {
                    errors[index] = err
                    return
                }
            }
            sitemaps[index] = sm
        }(i, urls)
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

### Caching

Implement intelligent caching:

```go
type CachedSitemapGenerator struct {
    cache    map[string]CacheEntry
    cacheMu  sync.RWMutex
    ttl      time.Duration
}

type CacheEntry struct {
    Data      []byte
    Generated time.Time
}

func NewCachedGenerator(ttl time.Duration) *CachedSitemapGenerator {
    return &CachedSitemapGenerator{
        cache: make(map[string]CacheEntry),
        ttl:   ttl,
    }
}

func (cg *CachedSitemapGenerator) GetSitemap(key string, generator func() (*sitemap.Sitemap, error)) ([]byte, error) {
    cg.cacheMu.RLock()
    entry, exists := cg.cache[key]
    cg.cacheMu.RUnlock()

    // Check if cached and not expired
    if exists && time.Since(entry.Generated) < cg.ttl {
        return entry.Data, nil
    }

    // Generate new sitemap
    sm, err := generator()
    if err != nil {
        return nil, err
    }

    data, err := sm.XML()
    if err != nil {
        return nil, err
    }

    // Cache the result
    cg.cacheMu.Lock()
    cg.cache[key] = CacheEntry{
        Data:      data,
        Generated: time.Now(),
    }
    cg.cacheMu.Unlock()

    return data, nil
}
```

## Memory Management

### Resource Cleanup

```go
func generateAndCleanup() error {
    sm := sitemap.New()

    // Add lots of URLs
    for i := 0; i < 100000; i++ {
        url := fmt.Sprintf("https://example.com/page-%d", i)
        sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
    }

    // Generate XML
    xml, err := sm.XML()
    if err != nil {
        return err
    }

    // Save to file
    err = os.WriteFile("large-sitemap.xml", xml, 0644)

    // Clear memory (optional, for very large sitemaps)
    sm.Clear()
    runtime.GC()

    return err
}
```

### Memory Monitoring

```go
func generateWithMemoryMonitoring() error {
    var m runtime.MemStats

    sm := sitemap.New()

    for i := 0; i < 50000; i++ {
        url := fmt.Sprintf("https://example.com/page-%d", i)
        sm.Add(url, time.Now(), 0.5, sitemap.Weekly)

        // Check memory usage every 10k URLs
        if i%10000 == 0 {
            runtime.ReadMemStats(&m)
            log.Printf("URLs: %d, Memory: %d MB", i, m.Alloc/1024/1024)

            // Force GC if memory usage is high
            if m.Alloc > 500*1024*1024 { // 500MB
                runtime.GC()
            }
        }
    }

    xml, err := sm.XML()
    if err != nil {
        return err
    }

    return os.WriteFile("sitemap.xml", xml, 0644)
}
```

## Advanced Examples

### Dynamic Sitemap with Database

```go
type DatabaseSitemapGenerator struct {
    db       *sql.DB
    baseURL  string
    cacheDir string
}

func NewDatabaseGenerator(db *sql.DB, baseURL, cacheDir string) *DatabaseSitemapGenerator {
    return &DatabaseSitemapGenerator{
        db:       db,
        baseURL:  baseURL,
        cacheDir: cacheDir,
    }
}

func (dsg *DatabaseSitemapGenerator) GenerateAll() error {
    // Generate main sitemap index
    index := sitemap.NewIndex()

    // Generate category sitemaps
    categories, err := dsg.getCategories()
    if err != nil {
        return err
    }

    for _, category := range categories {
        filename := fmt.Sprintf("sitemap-%s.xml", category.Slug)
        filepath := path.Join(dsg.cacheDir, filename)

        sm, err := dsg.generateCategorySitemap(category)
        if err != nil {
            return err
        }

        xml, err := sm.XML()
        if err != nil {
            return err
        }

        if err := os.WriteFile(filepath, xml, 0644); err != nil {
            return err
        }

        sitemapURL := fmt.Sprintf("%s/%s", dsg.baseURL, filename)
        index.Add(sitemapURL, time.Now())
    }

    // Save index
    indexXML, err := index.XML()
    if err != nil {
        return err
    }

    indexPath := path.Join(dsg.cacheDir, "sitemap.xml")
    return os.WriteFile(indexPath, indexXML, 0644)
}

func (dsg *DatabaseSitemapGenerator) generateCategorySitemap(category Category) (*sitemap.Sitemap, error) {
    sm := sitemap.New()

    // Add category page
    categoryURL := fmt.Sprintf("%s/category/%s", dsg.baseURL, category.Slug)
    sm.Add(categoryURL, category.UpdatedAt, 0.8, sitemap.Weekly,
        sitemap.WithTitle(category.Name),
    )

    // Add products in category
    products, err := dsg.getProductsByCategory(category.ID)
    if err != nil {
        return nil, err
    }

    for _, product := range products {
        var images []sitemap.Image
        for _, img := range product.Images {
            images = append(images, sitemap.Image{
                URL:   fmt.Sprintf("%s%s", dsg.baseURL, img.Path),
                Title: img.Alt,
            })
        }

        productURL := fmt.Sprintf("%s/product/%s", dsg.baseURL, product.Slug)
        sm.Add(productURL, product.UpdatedAt, 0.7, sitemap.Weekly,
            sitemap.WithTitle(product.Name),
            sitemap.WithImages(images),
        )
    }

    return sm, nil
}
```

### Multi-format Generator

```go
type MultiFormatGenerator struct {
    sitemap *sitemap.Sitemap
    config  GeneratorConfig
}

type GeneratorConfig struct {
    OutputDir   string
    BaseURL     string
    Formats     []string // ["xml", "txt", "html", "json"]
    Compression bool
}

func (mfg *MultiFormatGenerator) GenerateAll() error {
    for _, format := range mfg.config.Formats {
        if err := mfg.generateFormat(format); err != nil {
            return fmt.Errorf("failed to generate %s: %w", format, err)
        }
    }
    return nil
}

func (mfg *MultiFormatGenerator) generateFormat(format string) error {
    var data []byte
    var err error
    var contentType string

    switch format {
    case "xml":
        data, err = mfg.sitemap.XML()
        contentType = "application/xml"
    case "txt":
        data, err = mfg.sitemap.TXT()
        contentType = "text/plain"
    case "html":
        data, err = mfg.sitemap.HTML()
        contentType = "text/html"
    case "json":
        data, err = mfg.sitemapToJSON()
        contentType = "application/json"
    default:
        return fmt.Errorf("unsupported format: %s", format)
    }

    if err != nil {
        return err
    }

    filename := fmt.Sprintf("sitemap.%s", format)
    if mfg.config.Compression {
        data, err = mfg.compress(data)
        if err != nil {
            return err
        }
        filename += ".gz"
    }

    filepath := path.Join(mfg.config.OutputDir, filename)
    return os.WriteFile(filepath, data, 0644)
}

func (mfg *MultiFormatGenerator) sitemapToJSON() ([]byte, error) {
    type JSONSitemap struct {
        URLs []map[string]interface{} `json:"urls"`
    }

    var urls []map[string]interface{}
    for _, item := range mfg.sitemap.Items() {
        url := map[string]interface{}{
            "url":        item.URL,
            "lastmod":    item.LastMod,
            "priority":   item.Priority,
            "changefreq": item.ChangeFreq,
        }

        if len(item.Images) > 0 {
            url["images"] = item.Images
        }
        if len(item.Videos) > 0 {
            url["videos"] = item.Videos
        }

        urls = append(urls, url)
    }

    return json.MarshalIndent(JSONSitemap{URLs: urls}, "", "  ")
}

func (mfg *MultiFormatGenerator) compress(data []byte) ([]byte, error) {
    var buf bytes.Buffer
    gw := gzip.NewWriter(&buf)

    if _, err := gw.Write(data); err != nil {
        return nil, err
    }

    if err := gw.Close(); err != nil {
        return nil, err
    }

    return buf.Bytes(), nil
}
```

## Integration Patterns

### Background Processing

```go
type BackgroundSitemapGenerator struct {
    db       *sql.DB
    redis    *redis.Client
    jobs     chan SitemapJob
    workers  int
}

type SitemapJob struct {
    Type     string // "full", "incremental", "category"
    Category string
    Priority int
}

func (bsg *BackgroundSitemapGenerator) Start() {
    bsg.jobs = make(chan SitemapJob, 100)

    // Start workers
    for i := 0; i < bsg.workers; i++ {
        go bsg.worker()
    }

    // Schedule periodic full regeneration
    go bsg.scheduler()
}

func (bsg *BackgroundSitemapGenerator) worker() {
    for job := range bsg.jobs {
        switch job.Type {
        case "full":
            bsg.generateFullSitemap()
        case "incremental":
            bsg.generateIncrementalUpdate()
        case "category":
            bsg.generateCategorySitemap(job.Category)
        }
    }
}

func (bsg *BackgroundSitemapGenerator) scheduler() {
    ticker := time.NewTicker(24 * time.Hour)
    defer ticker.Stop()

    for range ticker.C {
        bsg.jobs <- SitemapJob{Type: "full", Priority: 1}
    }
}

func (bsg *BackgroundSitemapGenerator) QueueUpdate(category string) {
    select {
    case bsg.jobs <- SitemapJob{Type: "category", Category: category, Priority: 2}:
    default:
        log.Println("Job queue full, dropping update")
    }
}
```

## Next Steps

- [Framework Integration](Framework-Integration) - Deep dive into framework adapters
- [Best Practices](Best-Practices) - Performance tips and recommendations
- [Contributing](../blob/master/CONTRIBUTING.md) - Help improve the project
