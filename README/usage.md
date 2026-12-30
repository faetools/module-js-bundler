Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-js-bundler
```

Then load the bundles at the end of each page:

```go-html-template
{{ partial "footer/js" . }}
```

Where a script goes in `assets/` decides who loads it:

| Folder | Loaded by |
| --- | --- |
| `assets/`, `assets/js/` or `assets/js/footer/` | every page |
| `assets/js/myshortcode/` or `assets/js/shortcodes/myshortcode/` | every page, or, where only one page uses the shortcode `myshortcode`, that page alone; nobody where none does |

- Scripts are bundled in the order of their paths. Name a script accordingly where it needs another one first.
- A script whose name ends in `.js.tpl` is a template that gets the site, so it can use its parameters: `const title = '{{ .Title }}';`
- A script whose name starts with `_` is left out.
