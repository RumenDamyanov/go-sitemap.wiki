# go-sitemap Wiki

Welcome to the comprehensive documentation for **go-sitemap** - a powerful, framework-agnostic Go module for generating XML sitemaps, sitemap indexes, and multiple output formats.

## 🚀 Getting Started

New to go-sitemap? Start here:

### [Quick Start Guide](Quick-Start)
Get up and running in minutes with basic examples and installation instructions.

- ✅ Installation via `go get`
- ✅ First sitemap in 5 lines of code
- ✅ HTTP handler integration
- ✅ Multiple output formats

## 📖 Core Documentation

### [Basic Usage](Basic-Usage)
Master the fundamentals of sitemap creation and URL management.

- **Creating Sitemaps**: `sitemap.New()` and options
- **Adding URLs**: Simple and advanced URL addition
- **URL Options**: Priorities, change frequencies, metadata
- **Output Formats**: XML, TXT, HTML, Google News
- **Error Handling**: Best practices for robust code

### [Advanced Usage](Advanced-Usage)
Explore powerful features for complex scenarios and large-scale applications.

- **Sitemap Indexes**: Handle 50,000+ URLs efficiently
- **Large Sitemaps**: Memory-efficient processing techniques
- **Streaming Generation**: Real-time sitemap creation
- **Custom Templates**: Build your own output formats
- **Performance Optimization**: Concurrent generation and caching
- **Memory Management**: Resource cleanup and monitoring

## 🔧 Integration Guides

### [Framework Integration](Framework-Integration)
Learn how to integrate with popular Go web frameworks.

**Supported Frameworks:**
- **Standard net/http** - Basic HTTP handler integration
- **Gin Framework** - Clean adapter-based integration
- **Echo Framework** - Middleware and handler examples
- **Fiber Framework** - Fast HTTP framework integration
- **Chi Router** - Lightweight router integration
- **Custom Integration** - Build your own adapters

## 🎯 Best Practices

### [Best Practices](Best-Practices)
Performance tips, SEO optimization, and production-ready patterns.

- **Performance Optimization**: Pre-allocation, batching, concurrency
- **Memory Management**: Efficient resource usage
- **SEO Best Practices**: Search engine optimization
- **Security Considerations**: Safe URL handling
- **Caching Strategies**: Intelligent caching patterns
- **Testing**: Unit testing your sitemap code

### [Troubleshooting](Troubleshooting)
Common issues and solutions when using go-sitemap.

- **Installation Issues**: Module resolution and import problems
- **Common Errors**: Invalid URLs, priority ranges, empty sitemaps
- **Performance Problems**: Slow generation, memory usage
- **Framework Integration**: Gin, Echo, Fiber adapter issues
- **Output Format Issues**: Invalid XML, content types
- **Getting Help**: Bug reporting and community support

## 🔍 Quick Reference

### Key Features

| Feature | Description | Wiki Section |
|---------|-------------|--------------|
| **Multiple Formats** | XML, TXT, HTML, Google News | [Basic Usage](Basic-Usage.md#output-formats) |
| **Rich Content** | Images, videos, translations | [Basic Usage](Basic-Usage.md#url-options) |
| **Framework Adapters** | Gin, Echo, Fiber, Chi support | [Framework Integration](Framework-Integration.md) |
| **Large Sitemaps** | Handle millions of URLs | [Advanced Usage](Advanced-Usage.md#large-sitemaps) |
| **Sitemap Index** | Automatic splitting for 50k+ URLs | [Advanced Usage](Advanced-Usage.md#sitemap-index) |
| **Streaming** | Memory-efficient generation | [Advanced Usage](Advanced-Usage.md#streaming-generation) |
| **Caching** | Built-in caching strategies | [Best Practices](Best-Practices.md#caching-strategies) |

### Common Use Cases

| Use Case | Recommended Reading |
|----------|-------------------|
| **Simple website sitemap** | [Quick Start](Quick-Start.md) → [Basic Usage](Basic-Usage.md) |
| **E-commerce with images** | [Basic Usage](Basic-Usage.md#url-options) |
| **News website** | [Basic Usage](Basic-Usage.md#google-news-format) |
| **Large site (50k+ pages)** | [Advanced Usage](Advanced-Usage.md#large-sitemaps) |
| **Multi-language site** | [Basic Usage](Basic-Usage.md#translations) |
| **High-traffic production** | [Best Practices](Best-Practices.md) → [Advanced Usage](Advanced-Usage.md#performance-optimization) |
| **Framework integration issues** | [Framework Integration](Framework-Integration.md) → [Troubleshooting](Troubleshooting.md) |
| **Performance problems** | [Troubleshooting](Troubleshooting.md#performance-problems) → [Best Practices](Best-Practices.md) |

## 📋 Quick Examples

### Simple Sitemap
```go
sm := sitemap.New()
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
xml, _ := sm.XML()
```

### With Images
```go
sm.Add("https://example.com/product", time.Now(), 0.8, sitemap.Weekly,
    sitemap.WithImages([]sitemap.Image{
        {URL: "https://example.com/img.jpg", Title: "Product Image"},
    }),
)
```

### Framework Integration (Gin)
```go
import "github.com/rumendamyanov/go-sitemap/adapters/gin"

router.GET("/sitemap.xml", gin_adapter.Sitemap(sm))
```

### Multiple Formats
```go
xml, _ := sm.XML()        // Standard XML sitemap
txt, _ := sm.TXT()        // Plain text URL list
html, _ := sm.HTML()      // HTML page
news, _ := sm.GoogleNews() // Google News format
```

## 🛠️ Development Resources

### Repository Structure
```
go-sitemap/
├── README.md           # Main project documentation
├── sitemap.go          # Core library code
├── adapters/           # Framework adapters
│   ├── gin/
│   ├── echo/
│   └── fiber/
├── examples/           # Working examples
├── wiki/              # This documentation
└── tests/             # Comprehensive test suite
```

### Contributing
- [Contributing Guidelines](../blob/master/CONTRIBUTING.md)
- [Security Policy](../blob/master/SECURITY.md)
- [Code of Conduct](../blob/master/CODE_OF_CONDUCT.md)

### Support
- [GitHub Issues](https://github.com/rumendamyanov/go-sitemap/issues) - Bug reports and feature requests
- [GitHub Discussions](https://github.com/rumendamyanov/go-sitemap/discussions) - Questions and community support

## 📈 Project Status

- ✅ **Production Ready** - Used in production environments
- ✅ **High Test Coverage** - 87%+ code coverage with comprehensive tests
- ✅ **CI/CD Pipeline** - Automated testing and quality checks
- ✅ **Go 1.22+** - Modern Go features and best practices
- ✅ **Framework Agnostic** - Works with any Go web framework

## 🔗 External Resources

- [Sitemaps.org Protocol](https://www.sitemaps.org/) - Official sitemap specification
- [Google Search Console](https://search.google.com/search-console/) - Submit your sitemaps
- [Google News Sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap) - News-specific sitemap format

---

**Happy Coding!** 🎉

If you find this project helpful, please consider ⭐ starring the repository and sharing it with others!

