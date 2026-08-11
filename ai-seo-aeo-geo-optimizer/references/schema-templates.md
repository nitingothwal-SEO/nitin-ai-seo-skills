# JSON-LD Schema Templates for AI Extraction

Copy-paste starting points. Fill in real values -- never leave placeholder text in production, and never populate a field with data that doesn't match what's visibly on the page (schema must reflect reality, see "Schema spam" in the main skill).

Validate every template with [Google's Rich Results Test](https://search.google.com/test/rich-results) after implementation -- it renders JavaScript, so it will catch both markup errors and confirm the schema actually reaches the rendered page.

## Article / BlogPosting

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Exact page title, under 110 characters",
  "datePublished": "2026-01-15T09:00:00Z",
  "dateModified": "2026-08-01T09:00:00Z",
  "author": {
    "@type": "Person",
    "name": "Author Name",
    "url": "https://example.com/authors/author-name"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Publisher Name",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "image": "https://example.com/article-hero.jpg",
  "mainEntityOfPage": "https://example.com/article-url"
}
```

## FAQPage

Only use this for genuine, visible Q&A content on the page -- don't manufacture a hidden FAQ block just to hold schema.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Exact question as it appears on the page",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Direct, self-contained answer -- this text is often lifted verbatim into AI answers, so it should read correctly out of context."
      }
    }
  ]
}
```

## HowTo

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to [specific task]",
  "totalTime": "PT30M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "Step 1 short label",
      "text": "Full instruction text for step 1."
    },
    {
      "@type": "HowToStep",
      "name": "Step 2 short label",
      "text": "Full instruction text for step 2."
    }
  ]
}
```

## Product

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product name",
  "description": "Concise, factual product description",
  "brand": {
    "@type": "Brand",
    "name": "Brand name"
  },
  "offers": {
    "@type": "Offer",
    "priceCurrency": "USD",
    "price": "49.00",
    "availability": "https://schema.org/InStock",
    "url": "https://example.com/product-url"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.6",
    "reviewCount": "128"
  }
}
```

Only include `aggregateRating` if the ratings are real and visible on the page -- fabricated or inflated ratings are the single most common cause of manual schema penalties.

## Recipe

```json
{
  "@context": "https://schema.org",
  "@type": "Recipe",
  "name": "Recipe name",
  "author": { "@type": "Person", "name": "Author Name" },
  "datePublished": "2026-01-15",
  "prepTime": "PT15M",
  "cookTime": "PT25M",
  "totalTime": "PT40M",
  "recipeYield": "4 servings",
  "recipeIngredient": [
    "1 lb ingredient one",
    "2 tbsp ingredient two"
  ],
  "recipeInstructions": [
    { "@type": "HowToStep", "text": "First instruction." },
    { "@type": "HowToStep", "text": "Second instruction." }
  ],
  "nutrition": {
    "@type": "NutritionInformation",
    "calories": "320 calories"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "56"
  }
}
```

## Organization (entity disambiguation)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Exact, canonical brand name -- use identically everywhere",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "description": "One or two plain sentences an AI system could lift directly to describe what this organization is and does.",
  "sameAs": [
    "https://www.linkedin.com/company/example",
    "https://twitter.com/example",
    "https://www.crunchbase.com/organization/example",
    "https://en.wikipedia.org/wiki/Example"
  ]
}
```

Only link `sameAs` profiles that are genuinely verified and owned by the entity -- this is a trust/disambiguation signal, and linking to unrelated or unclaimed profiles undermines it.

## Person (author credibility)

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Author Name",
  "jobTitle": "Relevant credential or role",
  "url": "https://example.com/authors/author-name",
  "sameAs": [
    "https://www.linkedin.com/in/author",
    "https://twitter.com/author"
  ],
  "worksFor": {
    "@type": "Organization",
    "name": "Organization Name"
  }
}
```

Use the identical `Person` object (or a consistent reference to the same URL) across every piece of content by this author -- fragmented author identity weakens the E-E-A-T signal this schema is meant to build.
