# CSS Notes

### DOM:
- The Document Object Model (DOM) is an API for web documents. 
- It represents the structure of an HTML web page as a tree of nodes, where each node corresponds to a part of the document (i.e. an element, an attribute, or text).

### Box Model:

- Core layout engine of web design
- Treats every HTML element as rectangular box
- 4 components of box model:
    1. Content: The innermost core where your text, images, or child elements reside.
    2. Padding: The clear, inner spacing between the content and its border. It inherits the background color of the element.
    3. Border: The structural line wrapping around the padding and content.
    4. Margin: The clear, outer spacing that pushes neighboring elements away. It is entirely transparent and sits outside the element's actual boundaries.

- Direct Comparison 

    | Feature | (Default) | (Recommended)  |
    | --- | --- | --- |
    | Specified Width Applies To | Content area only | Content + Padding + Border  |
    | Adding Padding/Border | Increases total element size | Shrinks content area internally  |
    | Layout Predictability | Difficult; math required | Highly intuitive for responsive designs  |

- Best Practice Implementation:

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

### Diff between inline, inline-block and block elements:

- The difference between inline, inline-block, and block elements is on the way they’re rendered in the web page.

- Inline: Inline elements **don’t have a width or height**. Instead, they don’t start on a new line and take up only the width that’s required (based on their content). Examples: `<span>`, `<a>`.

- Inline-block: Just like inline elements, here the DOM elements do not start on a new line, however, **they do allow you to set a height and width** on them. Example: `<img>`.

- Block: Elements start on a new line, taking up the full width available by default. Their width and height can be set by you. Examples: `<div>`, `<p>`.


### SEO best practices:

- Use Semantic HTML: Use tags like `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, and `<footer>` to provide meaningful structure.

- Proper Heading Hierarchy: Use headings (`<h1>` to `<h6>`) correctly, making sure `<h1>` is used once per page for the main title, followed by `<h2>`, `<h3>`, etc.

- Meta Tags: Include relevant `<meta>` tags, such as description, keywords, and viewport, to provide metadata about the website.

- Alt Attributes on images: Use alt attributes for images to describe the content, improving accessibility and search engine understanding.

- Internal Linking: Make sure to use *internal links to connect content within your web site*, helping search engines crawl and understand the site structure.

- Mobile-Friendly Design: Code your site and CSS with a mobile-first mindset. Ensuring the site is responsive and mobile-friendly to improve user experience and ranking on search engines.

- Fast Loading Times: Try to optimize images, use efficient code, and leverage caching to improve page load speeds. The faster the page loads, the bigger the advantage it’ll have against other similar results on the SERP (Search Engine Result Pages).

### Media Queries:

- Media queries are a feature in CSS that allow Front End developers to apply different styles to a document based on various characteristics of the device or viewport. 

- For example, you can set different styles based on the device’s width, height, orientation, or type.

- Through media queries we can achieve responsive design allowing styles to adapt to different screen sizes and device capabilities.

- Example: 
  ```css
  @media (max-width: 480px) {
    .container {
      flex-direction: column; /* Stack layout vertically */
    }
  }

  /* Traditional Syntax */
  @media (min-width: 481px) and (max-width: 768px) {
    .sidebar {
      display: none; /* Hide sidebar on tablet */
    }
  }

  /* Modern Range Syntax (Cleaner, CSS Level 4+) */
  @media (481px <= width <= 768px) {
    .sidebar {
      display: none;
    }
  }

  /* device orientation */
  @media (orientation: landscape) {
    .hero-banner {
      height: 50vh; /* Shorter banner for wide screen ratios */
    }
  }
  ```