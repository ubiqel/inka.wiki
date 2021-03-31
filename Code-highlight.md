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

Highlighting is done using [highlight.js](https://highlightjs.org). So you can use every [style](https://highlightjs.org/static/demo/) it's supporting.

To change style you need to change `highlight.style` [config option](https://github.com/lazy-void/inka/wiki/Config). As value you should use name of the style file from [highlight.js repo](https://github.com/highlightjs/highlight.js/tree/main/src/styles) without `.css` extension. So for example:
- `agate.css` => `agate`
- `kimbie.dark.css` => `kimbie.dark`
- `qtcreator_dark.css` => `qtcreator_dark`
- `solarized-light.css` => `solarized-light`

Styles are downloaded from the Internet, so you must have an Internet connection to change the style. 