Markdown code blocks are styled when card is added to Anki. For example:

```markdown
---

1. How to create a parameterized decorator in *Python*?

> You have to wrap the decorator function inside another function that will take arguments and return a decorator: 
>
> ```python
> def check_non_negative(index):
>     def validator(f):
>         def wrap(*args, **kwargs):
>             if args[index] < 0:
>                 raise ValueError(
>                     f'Argument {index} must be non-negative'
>                 )
>             return f(*args, **kwargs)
>         return wrap
>     return validator
> 
> @check_non_negative(1)
> def create_list(value, size):
>     return [value] * size
> ```

---
```

[[/images/code-highlight.png|highlighted code in card]]

## Changing style

Highlighting is done using [highlight.js](https://highlightjs.org). So you can use whatever [style](https://highlightjs.org/static/demo/) it supports.

To change the style, you need to change the `highlight.style` [config option](https://github.com/lazy-void/inka/wiki/Config). The value should be the name of the style file from the [highlight.js repository](https://github.com/highlightjs/highlight.js/tree/main/src/styles) without the `.css` extension. For example:
- `agate.css` => `agate`
- `kimbie.dark.css` => `kimbie.dark`
- `qtcreator_dark.css` => `qtcreator_dark`
- `solarized-light.css` => `solarized-light`

Styles are downloaded from the Internet, so you must have an Internet connection to change the style.

## Support for other languages

By default, only those languages that **highlight.js** considers *common* are supported. If you want highlighting to work on other languages, you must manually [download](https://highlightjs.org/download/) custom `highlight.pack.js` file, rename it to `_hl.pack.js` and place it in your Anki media folder.