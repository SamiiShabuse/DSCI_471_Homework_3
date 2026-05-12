# Q1 

```python
from tensorflow.keras import layers, optimizers
```

# Q2

```python
data.shape
```

THe total nubmer of records is 2428

# Q3

```python

data.head(5)

data.tail(5)
```

```python
data[data["date"] == "2021-05-18"]["close"].iloc[0]
```

The closing stock price on 2021-05-18 is 2059.31

# Q4

```python
days_oneYear = 22 * 12 
```

The number of trading days in 1 year is 264

# Q5

```python
idx = 3
```

The value assigned to variable `idx` is 3, which indicates the `close` price column in the DataFrame `data`
