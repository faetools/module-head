Import the module in the site's configuration, and tell it about the site. Everything but `locale` is optional:

```yaml
module:
  imports:
    - path: github.com/faetools/module-head
params:
  logo:
    - logo.jpg
  social:
    - https://www.facebook.com/my-site/
  authors:
    - name: Jane Doe
      description: Jane writes about cats.
      image: Jane Doe.jpeg
      social:
        - https://www.facebook.com/jane-doe/
  googleSiteVerification: abc
languages:
  en:
    params:
      locale: en_US
      description: My awesome website!
```

Then render the head in the site's base layout, in place of the head element:

```go-html-template
<html lang="{{ .Site.Language.Lang }}">
	{{ partial "head" . }}
```

[The example site](exampleSite/config/_default/config.yaml) has more of what an author may have.

### Pages

A page names its author in its front matter, and may have a title and a description for search engines alone:

```yaml
author: Jane Doe
seoTitle: Why Cats Purr, and What It Means
seoDescription: Cats purr when they are happy, and when they are not.
canonicalURL: https://www.example.com/why-cats-purr/
```

### Adding to the head

- `layouts/partials/hooks/head-end.html` of the site ends up last in the head.
- `layouts/partials/head/csp.html` is the place for a Content Security Policy.
