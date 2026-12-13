# rsdk.dev

The rsdk.dev blog website

## Code blocks in blog posts

Add a [supported language](https://vitepress.dev/guide/markdown#syntax-highlighting-in-code-blocks)
after the opening backticks for syntax highlighting. The window shows the
language by default. Add a filename in brackets to show it instead:

````markdown
```ts [playwright.config.ts]
const browserName: string = 'chromium'
```
````

Leave the language out for plain text or commands that do not need highlighting.

Long lines wrap inside the window without adding line breaks to copied code.
Blocks with explicit line numbers scroll horizontally to keep the numbers aligned.
