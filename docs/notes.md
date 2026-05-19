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

# Q9

did on notebook need to fill in
I used my_learn_rate as 0.001
and I used myoptimizer as Adam

# Q10 

did on notebook need to fill in
```python
model.compile(optimizer=my_optimizer,
              loss=keras.losses.MeanSquaredError()
              ) 
```

# Q11

The function name is np.array()

# Q12

there are 2142 records/samples generated in the training record set to form (together with the label set) a training dataset later

# Q13 

 what i wrote is pastDays_trainSet = np.reshape(pastDays_trainSet, (pastDays_trainSet.shape[0], pastDaysRange, 1)) to reshape `pastDays_trainSet`

# Q14

The code I write to replace the 2nd and 4th ???s is fit and epochs, because model.fit() trains the model and epochs=epochs_count tells Keras how many full passes through the training dataset to run.

# Q15

The model has 51,301 trainable parameters, found from model.summary(). The larger total shown includes optimizer parameters from Adam, but the trainable neural network parameters are 51,301.

# Q16 

I generated 242 records/samples in pastDays_testSet. This is because the test set has 264 days, and each sample uses the previous 22 days to predict the next day, so 264 - 22 = 242.

# Q17

dataset_test = dataset_test.batch(test_batch_size)

# Q18

model.evaluate(dataset_test)

# Q19

The function name for the second ??? is predict, because model.predict(pastDays_testSet) uses the trained model to generate predicted stock prices from the test input records.