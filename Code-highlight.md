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

2. The subclause {1::`GROUPING SETS`} of `GROUP BY` clause in *SQL* allows {2::to specify several grouping sets at once, optimizing the query}.

{1::
\```sql
SELECT
    brand,
    segment,
    SUM(quantity)
FROM
    sales
GROUP BY
    GROUPING SETS (
                (brand, segment),
                (brand),
                (segment),
                ()
        );
\```
}

---
```

[[/images/code-highlight.png|highlighted code in card]]
[[/images/code-highlight2.png|another highlighted code in card]]

I had to escape (with `\`) the beginning and end of the `sql` code block, because otherwise I would not be able to put it into the Markdown code block that is on this page. In a real situation, this is not necessary. 

## Changing style

Highlighting is done using [highlight.js](https://highlightjs.org). So you can use whatever [style](https://highlightjs.org/static/demo/) it supports.

The style is applied to the Anki note type, so you can't have different styles for each card.

To change the style, you need to change the `highlight.style` [config option](https://github.com/lazy-void/inka/wiki/Config). The value should be the name of the style file from the [highlight.js repository](https://github.com/highlightjs/highlight.js/tree/main/src/styles) without the `.css` extension. For example:
- `agate.css` => `agate`
- `kimbie.dark.css` => `kimbie.dark`
- `qtcreator_dark.css` => `qtcreator_dark`
- `solarized-light.css` => `solarized-light`

To apply style you need to run `inka collect` command on whatever file/folder you want. Styles are downloaded from the Internet, so you must have a working Internet connection.

## Support for other languages

By default, only those languages that [highlight.js](https://highlightjs.org) considers *common* are supported. If you want highlighting to work on other languages, you must manually [download](https://highlightjs.org/download/) custom `highlight.pack.js` file, rename it to `_hl.pack.js` and place it in your Anki media folder.

## How does it work

As mentioned above, [highlight.js](https://highlightjs.org) is used to highlight code blocks. It consists of two components: a style and a library.

The library is downloaded only once and placed in Anki media folder named `_hl.pack.js`. This library is then referenced by the `Front` and `Back` fields of the Anki note type (the one specified in `anki.note_type` [config option](https://github.com/lazy-void/inka/wiki/Config)). At the end, a short script is added to the same fields to start *coloring* code blocks.

Style downloaded each time [config option](https://github.com/lazy-void/inka/wiki/Config) `highlight.style` is changed and then placed into your note type styling field.
