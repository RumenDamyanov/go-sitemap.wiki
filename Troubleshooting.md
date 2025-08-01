# Troubleshooting Guide

Common issues and solutions when using go-sitemap.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Common Errors](#common-errors)
- [Performance Problems](#performance-problems)
- [Framework Integration Issues](#framework-integration-issues)
- [Output Format Issues](#output-format-issues)
- [Memory Issues](#memory-issues)
- [Getting Help](#getting-help)

## Installation Issues

### Module Resolution Problems

**Issue**: `go get` fails or module not found
```bash
go: github.com/rumendamyanov/go-sitemap@latest: module github.com/rumendamyanov/go-sitemap: reading https://proxy.golang.org/github.com/rumendamyanov/go-sitemap/@v/list: 404 Not Found
```

**Solution**: Ensure you're using Go 1.22+ and try:
```bash
go mod tidy
go get -u github.com/rumendamyanov/go-sitemap@latest
```

### Import Path Issues

**Issue**: Cannot import package
```go
import "github.com/rumendamyanov/go-sitemap"  // ❌ Module not found
```

**Solution**: Check your module path and Go version:
```bash
go version  # Should be 1.22+
go mod init your-project
go get github.com/rumendamyanov/go-sitemap
```

## Common Errors

### Invalid URL Error

**Issue**:
```go
sm.Add("invalid-url", time.Now(), 1.0, sitemap.Daily)
// Error: invalid URL
```

**Solution**: Always use absolute URLs with scheme:
```go
sm.Add("https://example.com/page", time.Now(), 1.0, sitemap.Daily) // ✅
```

### Priority Out of Range

**Issue**:
```go
sm.Add("https://example.com/", time.Now(), 1.5, sitemap.Daily)
// Error: priority must be between 0.0 and 1.0
```

**Solution**: Use valid priority range:
```go
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily) // ✅
sm.Add("https://example.com/", time.Now(), 0.8, sitemap.Daily) // ✅
```

### Empty Sitemap

**Issue**: Generated sitemap has no URLs
```go
sm := sitemap.New()
xml, _ := sm.XML()
// Empty sitemap
```

**Solution**: Add URLs before generating:
```go
sm := sitemap.New()
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
xml, _ := sm.XML() // ✅ Contains URLs
```

### Time Zone Issues

**Issue**: Incorrect lastmod dates in output
```go
sm.Add("https://example.com/", time.Now().Local(), 1.0, sitemap.Daily)
// May show wrong timezone
```

**Solution**: Use UTC for consistency:
```go
sm.Add("https://example.com/", time.Now().UTC(), 1.0, sitemap.Daily) // ✅
```

## Performance Problems

### Slow Generation

**Issue**: Sitemap generation takes too long

**Solutions**:

1. **Pre-allocate for known sizes**:
```go
sm := sitemap.NewWithOptions(&sitemap.Options{
    MaxURLs:     expectedCount,
    PreAllocate: true,
})
```

2. **Use batch operations**:
```go
// ❌ Slow - individual adds
for _, url := range urls {
    sm.Add(url, time.Now(), 0.5, sitemap.Weekly)
}

// ✅ Faster - batch add
items := make([]sitemap.Item, len(urls))
for i, url := range urls {
    items[i] = sitemap.Item{URL: url, LastMod: time.Now()}
}
sm.AddItems(items)
```

3. **Use concurrent generation for multiple sitemaps**:
```go
var wg sync.WaitGroup
for i, urlGroup := range urlGroups {
    wg.Add(1)
    go func(urls []string) {
        defer wg.Done()
        generateSitemapForGroup(urls)
    }(urlGroup)
}
wg.Wait()
```

### Memory Usage

**Issue**: High memory consumption with large sitemaps

**Solutions**:

1. **Split large sitemaps**:
```go
const maxURLsPerSitemap = 50000
if urlCount > maxURLsPerSitemap {
    // Use sitemap index instead
    index := sitemap.NewIndex()
    // Create multiple smaller sitemaps
}
```

2. **Use streaming for very large datasets**:
```go
// Generate directly to HTTP response
func streamSitemap(w http.ResponseWriter, urls <-chan URL) error {
    w.Header().Set("Content-Type", "application/xml")
    // Write XML header and stream URLs
}
```

## Framework Integration Issues

### Gin Handler Not Working

**Issue**: Gin handler returns empty response
```go
r.GET("/sitemap.xml", ginadapter.Sitemap(generateSitemap))
// Empty response
```

**Solutions**:

1. **Check generator function**:
```go
func generateSitemap() *sitemap.Sitemap {
    sm := sitemap.New()
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
    return sm // ✅ Don't forget to return
}
```

2. **Verify import paths**:
```go
import (
    "github.com/gin-gonic/gin"
    ginadapter "github.com/rumendamyanov/go-sitemap/adapters/gin" // ✅ Correct import
)
```

### Echo/Fiber Similar Issues

**Issue**: Framework adapter not responding correctly

**Solution**: Follow the same patterns as Gin - ensure proper imports and non-nil returns:

```go
// Echo
import echoadapter "github.com/rumendamyanov/go-sitemap/adapters/echo"

// Fiber
import fiberadapter "github.com/rumendamyanov/go-sitemap/adapters/fiber"
```

### Custom Handler Issues

**Issue**: Manual integration doesn't work
```go
func sitemapHandler(c *gin.Context) {
    sm := sitemap.New()
    xml, _ := sm.XML()
    c.Data(200, "application/xml", xml) // No content
}
```

**Solution**: Add URLs and check errors:
```go
func sitemapHandler(c *gin.Context) {
    sm := sitemap.New()
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily) // ✅ Add URLs

    xml, err := sm.XML()
    if err != nil {
        c.AbortWithStatus(500)
        return
    }

    c.Header("Content-Type", "application/xml") // ✅ Set content type
    c.Data(200, "application/xml", xml)
}
```

## Output Format Issues

### Invalid XML

**Issue**: Generated XML is not valid
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <url>
        <loc>https://example.com/page with spaces</loc>
    </url>
</urlset>
```

**Solution**: URLs are automatically escaped, but ensure proper URL format:
```go
// ✅ Proper URL encoding
sm.Add("https://example.com/page%20with%20spaces", time.Now(), 1.0, sitemap.Daily)

// Or let Go handle it
import "net/url"
u := &url.URL{
    Scheme: "https",
    Host:   "example.com",
    Path:   "/page with spaces",
}
sm.Add(u.String(), time.Now(), 1.0, sitemap.Daily)
```

### Missing Content-Type

**Issue**: Browser doesn't recognize sitemap format

**Solution**: Always set proper content type:
```go
// HTTP handler
w.Header().Set("Content-Type", "application/xml") // ✅

// Gin
c.Header("Content-Type", "application/xml") // ✅

// Using adapters handles this automatically
```

### Large Sitemap Index Issues

**Issue**: Sitemap index not recognized by search engines

**Solution**: Follow proper limits and structure:
```go
index := sitemap.NewIndex()

// ✅ Keep under limits
// - Max 50,000 sitemaps per index
// - Max 50,000 URLs per sitemap
// - Max 50MB uncompressed per file

for i, sm := range sitemaps {
    filename := fmt.Sprintf("sitemap-%d.xml", i)
    sitemapURL := fmt.Sprintf("https://example.com/%s", filename)
    index.Add(sitemapURL, time.Now())
}
```

## Memory Issues

### Out of Memory Errors

**Issue**: Application crashes with large datasets
```
fatal error: runtime: out of memory
```

**Solutions**:

1. **Process in chunks**:
```go
const batchSize = 1000
for i := 0; i < len(urls); i += batchSize {
    end := i + batchSize
    if end > len(urls) {
        end = len(urls)
    }
    processBatch(urls[i:end])
}
```

2. **Use streaming**:
```go
// Stream directly to file/response instead of building in memory
func generateLargeSitemap(urls []string) error {
    file, err := os.Create("sitemap.xml")
    if err != nil {
        return err
    }
    defer file.Close()

    // Write header
    file.WriteString(`<?xml version="1.0" encoding="UTF-8"?>`)
    file.WriteString(`<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`)

    // Stream URLs
    for _, url := range urls {
        entry := fmt.Sprintf(`<url><loc>%s</loc></url>`, url)
        file.WriteString(entry)
    }

    file.WriteString(`</urlset>`)
    return nil
}
```

3. **Force garbage collection**:
```go
// After processing large batches
runtime.GC()
```

### Memory Leaks

**Issue**: Memory usage grows over time

**Solution**: Clear sitemaps after use:
```go
sm := sitemap.New()
// ... add URLs and generate
xml, err := sm.XML()

// Clear for reuse in long-running processes
sm.Clear() // If this method exists
sm = nil   // Let GC handle it
```

## Getting Help

### Before Reporting Issues

1. **Check the basics**:
   - Go version 1.22+
   - Latest version of go-sitemap
   - Proper import paths

2. **Test with minimal example**:
```go
package main

import (
    "fmt"
    "time"
    "github.com/rumendamyanov/go-sitemap"
)

func main() {
    sm := sitemap.New()
    sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
    xml, err := sm.XML()
    if err != nil {
        panic(err)
    }
    fmt.Println(string(xml))
}
```

3. **Check existing issues**: Search [GitHub Issues](https://github.com/rumendamyanov/go-sitemap/issues)

### Reporting Bugs

When creating an issue, include:

- **Go version**: `go version`
- **Package version**: Check your `go.mod`
- **Minimal reproduction code**
- **Expected vs actual behavior**
- **Error messages** (full stack trace)
- **Operating system**

### Getting Support

- 📚 **Documentation**: Start with [Quick Start](Quick-Start) and [Basic Usage](Basic-Usage)
- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/rumendamyanov/go-sitemap/issues)
- 💬 **Questions**: [GitHub Discussions](https://github.com/rumendamyanov/go-sitemap/discussions)
- 📖 **Examples**: Check the [examples/](../blob/master/examples/) directory
- 🔧 **Framework Issues**: See [Framework Integration](Framework-Integration)

### Community Guidelines

- **Search first**: Check if your question has been asked before
- **Be specific**: Provide concrete examples and error messages
- **Be patient**: Maintainers contribute in their free time
- **Be helpful**: Answer questions from other users when you can

---

**Still having issues?** Don't hesitate to create a [GitHub Issue](https://github.com/rumendamyanov/go-sitemap/issues/new) with detailed information about your problem!
