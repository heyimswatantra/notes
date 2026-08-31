
#### CSS Notes

## Box Model:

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