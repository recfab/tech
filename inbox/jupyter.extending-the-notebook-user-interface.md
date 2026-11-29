---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.14.1
kernelspec:
  display_name: Python
  language: python
  name: python
---

# Extending the Jupyter user interface

We can use the `ipywidgets` library for this.

## Implicit widgets

We can let Jupyter figure out which widget to display automatically, using the `interact` function. ^implicit-widgets

```{code-cell} ipython3
from ipywidgets import interact
```

```{code-cell} ipython3
def succ(val):
    return val + 1

def ident(val):
    return val
```

```{code-cell} ipython3
interact(succ, val=10)
```

We can also pass a tuple of the form `(min, max, step)`

```{code-cell} ipython3
interact(succ, val=(0, 1000, 100))
```

Can also pass a function that takes more arguments to `interact`. Just specify more keyword arguments.

```{code-cell} ipython3
def add(a, b):
  return a +b
```

```{code-cell} ipython3
interact(add, a=10, b=20)
```

### Checkboxes

```{code-cell} ipython3
interact(ident, val=True)
```

### Dropdown lists

```{code-cell} ipython3
interact(ident, val=['small', 'medium', 'large'])
```

```{code-cell} ipython3
choices = {'small': 0, 'medium': 1, 'large': 2}
interact(ident, val=choices)
```

## Explicit widgets

There are 37 widgets. Not all of them can be inferred by Jupyter

### Range sliders

```{code-cell} ipython3
import ipywidgets as widgets
```

```{code-cell} ipython3
interact(ident, val=widgets.IntRangeSlider(min=-50, max=50, value=[-10, 20]))
```

### Color Picker

```{code-cell} ipython3
interact(ident, val=widgets.ColorPicker(value='green'))
```

### Can also use `interact` as a decorator

```{code-cell} ipython3
@interact(a=5, b=10)
def add(a, b):
    return a + b
```

```{code-cell} ipython3
## ipyleaflet
```

```{code-cell} ipython3
from ipyleaflet import Map
```

```{code-cell} ipython3
m = Map(center=[36.1744, -86.7679], zoom=10)
m
```

```{code-cell} ipython3
m.zoom=5
```

```{code-cell} ipython3

```

```{code-cell} ipython3

```
