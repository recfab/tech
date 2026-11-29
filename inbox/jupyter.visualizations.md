---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: myst
      format_version: 0.13
      jupytext_version: 1.14.1
  kernelspec:
    display_name: 'Python 3.10.6 (''.venv'': poetry)'
    language: python
    name: python3
---
# Jupyter: Visualizations

```{code-cell} ipython3
import matplotlib.pyplot as plt
```

Tell `matplotlib` to display inline in the notebook rather than open in a new window

```{code-cell} ipython3
%matplotlib inline
```

```{code-cell} ipython3
import numpy as np
```

```{code-cell} ipython3
np.random.seed(15975)
```

## Normal Distribution

Select items from a normal, random distribution

```{code-cell} ipython3
SIZE=10000
x = np.random.normal(size=SIZE)
x
```

When displayed as a histogram, there will be a peak in the center i.e. a bell curve

```{code-cell} ipython3
plt.hist(x, bins=50)
```

## Uniform Distribution

```{code-cell} ipython3
y = np.random.normal(size=SIZE)
yu = np.random.uniform(size=SIZE)
```

```{code-cell} ipython3
plt.scatter(x, y)
```

```{code-cell} ipython3
xu = np.random.uniform(size=SIZE)
plt.scatter(xu, yu)
```

## Seaborn

<http://seaborn.pydata.org>

`matplotlib` can be hard to use. Seaborn is built on top osf it and is easier to use.

```{code-cell} ipython3
import seaborn as sns
sns.set_theme(style="ticks")

# Load the example dataset for Anscombe's quartet
df = sns.load_dataset("anscombe")

# Show the results of a linear regression within each dataset
sns.lmplot(x="x", y="y", col="dataset", hue="dataset", data=df,
           col_wrap=2, ci=None, palette="muted", height=4,
           scatter_kws={"s": 50, "alpha": 1})
```

## Showing images

Can show images using markdown, or code

```{code-cell} ipython3
from IPython.display import Image

Image(url='https://picsum.photos/200/300')
```
