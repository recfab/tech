---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.14.1
  kernelspec:
    display_name: 'Python 3.10.6 (''.venv'': poetry)'
    language: python
    name: python3
---

# Pandas (Extended note)

- Python library for data analysis
- "mimics a lot of the functionality of R; so you get the power of R, without the quirks or R."[^1]
- 2D data structure: "Data Frame"
  - can load data into the Frame e.g. using `pandas.read_csv()`
  - display in Jupyter with rich output
  - styled using HTML
  - can access styles using `data_frame.style` property and its member functions

[^1]: <https://app.pluralsight.com/course-player?clipId=5cc18382-2d14-40ce-8098-0419b2d44441>

```python
url = 'https://data.seattle.gov/api/views/2khk-5ukd/rows.csv?accessType=DOWNLOAD'
```

```python
!curl "{url}" -o "../../data/city-of-seattle-wages.csv"
```

```python
import pandas as pd
```

```python
df_wages = pd.read_csv("../../data/city-of-seattle-wages.csv")
```

```python
df_wages
```
