Markdown code blocks are styled when card is added to Anki. It looks like this:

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

