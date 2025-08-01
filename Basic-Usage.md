# Basic Usage

Learn the core functionality of go-sitemap and how to use it effectively.

## Table of Contents

- [Creating a Sitemap](#creating-a-sitemap)
- [Adding URLs](#adding-urls)
- [URL Options](#url-options)
- [Change Frequencies](#change-frequencies)
- [Priority Values](#priority-values)
- [Output Formats](#output-formats)
- [Error Handling](#error-handling)
- [Examples](#examples)

## Creating a Sitemap

```go
import "github.com/rumendamyanov/go-sitemap"

// Create a new sitemap
sm := sitemap.New()

// Create with options
sm := sitemap.NewWithOptions(&sitemap.Options{
    MaxURLs: 50000,
    BaseURL: "https://example.com",
})
```

## Adding URLs

### Simple Add

```go
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)
```

### Add with Options

```go
sm.Add(
    "https://example.com/article",
    time.Now(),
    0.8,
    sitemap.Weekly,
    sitemap.WithTitle("Article Title"),
    sitemap.WithImages([]sitemap.Image{
        {URL: "https://example.com/img.jpg", Title: "Article Image"},
    }),
)
```

### Batch Add

```go
// Add multiple items at once
items := []sitemap.Item{
    {URL: "https://example.com/page1", Priority: 0.8, ChangeFreq: sitemap.Weekly},
    {URL: "https://example.com/page2", Priority: 0.7, ChangeFreq: sitemap.Monthly},
}
sm.AddItems(items)
```

## URL Options

### Images

Add images to your sitemap entries:

```go
images := []sitemap.Image{
    {
        URL:     "https://example.com/image1.jpg",
        Title:   "Product Image",
        Caption: "Our featured product",
    },
    {
        URL:     "https://example.com/image2.jpg",
        Title:   "Gallery Image",
    },
}

sm.Add(
    "https://example.com/product",
    time.Now(),
    0.9,
    sitemap.Weekly,
    sitemap.WithImages(images),
)
```

### Videos

Add video content:

```go
videos := []sitemap.Video{
    {
        Title:       "Product Demo",
        Description: "How to use our product",
        ContentURL:  "https://example.com/video.mp4",
        ThumbnailURL: "https://example.com/thumb.jpg",
        Duration:    300, // seconds
    },
}

sm.Add(
    "https://example.com/demo",
    time.Now(),
    0.8,
    sitemap.Monthly,
    sitemap.WithVideos(videos),
)
```

### Translations

For multilingual sites:

```go
translations := []sitemap.Translation{
    {Language: "en", URL: "https://example.com/page"},
    {Language: "es", URL: "https://example.com/es/page"},
    {Language: "fr", URL: "https://example.com/fr/page"},
}

sm.Add(
    "https://example.com/page",
    time.Now(),
    0.8,
    sitemap.Weekly,
    sitemap.WithTranslations(translations),
)
```

### Google News

For news content:

```go
news := sitemap.GoogleNews{
    SiteName:        "Example News",
    Language:        "en",
    PublicationDate: time.Now(),
    Title:           "Breaking News Article",
    Keywords:        "news, breaking, important",
}

sm.Add(
    "https://example.com/news/article",
    time.Now(),
    0.9,
    sitemap.Daily,
    sitemap.WithGoogleNews(news),
)
```

### Alternates

For mobile or print versions:

```go
alternates := []sitemap.Alternate{
    {Media: "handheld", URL: "https://m.example.com/page"},
    {Media: "print", URL: "https://example.com/page?print=1"},
}

sm.Add(
    "https://example.com/page",
    time.Now(),
    0.7,
    sitemap.Weekly,
    sitemap.WithAlternates(alternates),
)
```

## Change Frequencies

Use predefined constants for change frequencies:

```go
sitemap.Always   // "always"
sitemap.Hourly   // "hourly"
sitemap.Daily    // "daily"
sitemap.Weekly   // "weekly"
sitemap.Monthly  // "monthly"
sitemap.Yearly   // "yearly"
sitemap.Never    // "never"
```

### Usage Examples

```go
// Homepage - updated daily
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)

// Blog posts - updated weekly
sm.Add("https://example.com/blog/post", time.Now(), 0.8, sitemap.Weekly)

// About page - rarely updated
sm.Add("https://example.com/about", time.Now(), 0.5, sitemap.Yearly)

// API documentation - never changes
sm.Add("https://example.com/api/v1/docs", time.Now(), 0.3, sitemap.Never)
```

## Priority Values

Priority should be between 0.0 and 1.0:

```go
// Homepage - highest priority
sm.Add("https://example.com/", time.Now(), 1.0, sitemap.Daily)

// Important product pages
sm.Add("https://example.com/products/featured", time.Now(), 0.9, sitemap.Weekly)

// Regular content
sm.Add("https://example.com/blog/post", time.Now(), 0.7, sitemap.Weekly)

// Less important pages
sm.Add("https://example.com/terms", time.Now(), 0.3, sitemap.Yearly)
```

## Output Formats

### XML Sitemap

Standard XML sitemap format:

```go
xml, err := sm.XML()
if err != nil {
    log.Fatal(err)
}

// Write to file
err = os.WriteFile("sitemap.xml", xml, 0644)
```

### Plain Text

Simple list of URLs:

```go
txt, err := sm.TXT()
if err != nil {
    log.Fatal(err)
}

fmt.Println(string(txt))
// Output:
// https://example.com/
// https://example.com/about
// https://example.com/contact
```

### HTML Format

Human-readable HTML:

```go
html, err := sm.HTML()
if err != nil {
    log.Fatal(err)
}

// Serve as web page
w.Header().Set("Content-Type", "text/html")
w.Write(html)
```

### Google News Sitemap

Specialized format for news:

```go
news, err := sm.GoogleNews()
if err != nil {
    log.Fatal(err)
}
```

### Mobile Sitemap

Optimized for mobile content:

```go
mobile, err := sm.Mobile()
if err != nil {
    log.Fatal(err)
}
```

## Error Handling

Common errors and how to handle them:

### Invalid URLs

```go
err := sm.Add("not-a-valid-url", time.Now(), 1.0, sitemap.Daily)
if err != nil {
    log.Printf("Invalid URL: %v", err)
}
```

### Too Many URLs

```go
// Set limit when creating sitemap
sm := sitemap.NewWithOptions(&sitemap.Options{
    MaxURLs: 50000,
})

// Check if limit reached
if sm.Count() >= 50000 {
    log.Println("URL limit reached")
}
```

### Invalid Priority

```go
// Priority must be between 0.0 and 1.0
err := sm.Add("https://example.com/", time.Now(), 2.0, sitemap.Daily) // Invalid!
if err != nil {
    log.Printf("Invalid priority: %v", err)
}
```

## Examples

### Blog Sitemap

```go
func generateBlogSitemap(posts []BlogPost) *sitemap.Sitemap {
    sm := sitemap.New()

    // Add homepage
    sm.Add("https://blog.example.com/", time.Now(), 1.0, sitemap.Daily)

    // Add categories
    categories := []string{"tech", "design", "business"}
    for _, cat := range categories {
        url := fmt.Sprintf("https://blog.example.com/category/%s", cat)
        sm.Add(url, time.Now(), 0.8, sitemap.Weekly)
    }

    // Add blog posts
    for _, post := range posts {
        var images []sitemap.Image
        if post.FeaturedImage != "" {
            images = append(images, sitemap.Image{
                URL:   post.FeaturedImage,
                Title: post.Title,
            })
        }

        sm.Add(
            post.URL,
            post.UpdatedAt,
            0.7,
            sitemap.Monthly,
            sitemap.WithTitle(post.Title),
            sitemap.WithImages(images),
        )
    }

    return sm
}
```

### E-commerce Sitemap

```go
func generateEcommerceSitemap(products []Product, categories []Category) *sitemap.Sitemap {
    sm := sitemap.New()

    // Homepage
    sm.Add("https://shop.example.com/", time.Now(), 1.0, sitemap.Daily)

    // Categories
    for _, cat := range categories {
        sm.Add(
            cat.URL,
            cat.UpdatedAt,
            0.9,
            sitemap.Weekly,
            sitemap.WithTitle(cat.Name),
        )
    }

    // Products
    for _, product := range products {
        var images []sitemap.Image
        for _, img := range product.Images {
            images = append(images, sitemap.Image{
                URL:   img.URL,
                Title: img.Alt,
            })
        }

        priority := 0.8
        if product.Featured {
            priority = 0.9
        }

        sm.Add(
            product.URL,
            product.UpdatedAt,
            priority,
            sitemap.Weekly,
            sitemap.WithTitle(product.Name),
            sitemap.WithImages(images),
        )
    }

    return sm
}
```

### News Sitemap

```go
func generateNewsSitemap(articles []NewsArticle) *sitemap.Sitemap {
    sm := sitemap.New()

    for _, article := range articles {
        // Only include articles from last 2 days for news sitemap
        if time.Since(article.PublishedAt) > 48*time.Hour {
            continue
        }

        news := sitemap.GoogleNews{
            SiteName:        "Example News",
            Language:        article.Language,
            PublicationDate: article.PublishedAt,
            Title:           article.Title,
            Keywords:        strings.Join(article.Tags, ", "),
        }

        sm.Add(
            article.URL,
            article.UpdatedAt,
            0.9,
            sitemap.Daily,
            sitemap.WithGoogleNews(news),
            sitemap.WithTitle(article.Title),
        )
    }

    return sm
}
```

### Multilingual Sitemap

```go
func generateMultilingualSitemap(pages []Page) *sitemap.Sitemap {
    sm := sitemap.New()

    // Group pages by base URL
    pageGroups := make(map[string][]Page)
    for _, page := range pages {
        baseURL := strings.TrimPrefix(page.URL, "/"+page.Language)
        pageGroups[baseURL] = append(pageGroups[baseURL], page)
    }

    // Add each page with translations
    for _, pages := range pageGroups {
        for _, page := range pages {
            var translations []sitemap.Translation
            for _, p := range pages {
                if p.Language != page.Language {
                    translations = append(translations, sitemap.Translation{
                        Language: p.Language,
                        URL:      p.URL,
                    })
                }
            }

            sm.Add(
                page.URL,
                page.UpdatedAt,
                page.Priority,
                sitemap.Weekly,
                sitemap.WithTitle(page.Title),
                sitemap.WithTranslations(translations),
            )
        }
    }

    return sm
}
```

## Best Practices

1. **URL Validation**: Always use absolute URLs
2. **Priority Scaling**: Use the full 0.0-1.0 range meaningfully
3. **Change Frequency**: Be realistic about how often content changes
4. **Images**: Include relevant images to improve SEO
5. **Lastmod**: Use accurate last modified dates
6. **Limits**: Respect the 50,000 URL limit per sitemap

## Next Steps

- [Advanced Usage](Advanced-Usage) - Complex scenarios and optimization
- [Framework Integration](Framework-Integration) - Deep dive into framework adapters
- [Best Practices](Best-Practices) - Performance tips and recommendations
