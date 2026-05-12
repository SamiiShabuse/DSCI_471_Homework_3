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

# Q6

```python
## data splitted for training
data_train = data.iloc[0 : days_total-days_oneYear, idx:idx+1].values #???

## data splitted for test
data_test  = data.iloc[days_total-days_oneYear : , idx:idx+1].values  #???
```

The code I write to replace the first ??? in the above code line is: days_total-days_oneYear and the code I write to replace the second ??? in the above code line is: idx and idx+1

# Q7

```python
    layers.SimpleRNN(80, activation='tanh', return_sequences=True), # ???     
```

The code line I developed to construct the first RNN layer according to the requirements in the comment is: layers.SimpleRNN(80, activation='tanh', return_sequences=True),

# Q8 

```python
  layers.Dense(units=1)      # ???
```

The code I should put in place of the ??? in the above code line is: layers.Dense(units=1) to apply a `full-connected` output layer with a unit that can predict the price of next day
