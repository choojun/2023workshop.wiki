Neural Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the way of adopting developed algorithm (open source) from Python library - **Tensorflow**, i.e. LC, in neural computing
* to manipulate the LC network with Python programming in predicting wealth of a person, who earns more than $50K from their census information

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.3:-LDA-CART-KNN-SVM-RF-NN-%5BR%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.5:-Long-Short-Term-Memory-(LSTM)-NN-%5BPython%5D)

### Requirement: Software and reading
1. VS Code with extension Microsoft Python, see setup details at the section [Setup Python Tensorflow](https://github.com/choojun/2023workshop/wiki/0.1:-Setup-Python-Tensorflow)
2. Read through references as follows.
   * LC on Wikipedia at URL https://en.wikipedia.org/wiki/Linear_classifier
   * LC on YouTube clip at URL https://www.youtube.com/watch?v=qcSEP17uKKY
   * LC on YouTube clip at URL https://www.youtube.com/watch?v=hAnfnc2dWBs
   * LC on YouTube clip at URL https://www.youtube.com/watch?v=zrT2qETJilw

### Step 1: Open file and understand code - with wealth data
1. Find the file predictive_wealth_adultdata.ipynb in the directory nc_with_python.
2. Open the file with the Jupyter Notebook/VS Code. You should see the following lines of code.


<details>
  <summary>
    The Python code.
  </summary>

```

# Define useful functions
import pandas as pd
import numpy as np
import tensorflow as tf
import functools

# Creates a tf feature spec from the dataframe and columns specified.
def create_feature_spec(df, columns=None):
    feature_spec = {}
    if columns == None:
        columns = df.columns.values.tolist()
    for f in columns:
        if df[f].dtype is np.dtype(np.int64):
            feature_spec[f] = tf.io.FixedLenFeature(shape=(), dtype=tf.int64)
        elif df[f].dtype is np.dtype(np.float64):
            feature_spec[f] = tf.io.FixedLenFeature(shape=(), dtype=tf.float32)
        else:
            feature_spec[f] = tf.io.FixedLenFeature(shape=(), dtype=tf.string)
    return feature_spec

# Creates simple numeric and categorical feature columns from a feature spec and a
# list of columns from that spec to use.
#
# NOTE: Models might perform better with some feature engineering such as bucketed
# numeric columns and hash-bucket/embedding columns for categorical features.
def create_feature_columns(columns, feature_spec):
    ret = []
    for col in columns:
        if feature_spec[col].dtype is tf.int64 or feature_spec[col].dtype is tf.float32:
            ret.append(tf.feature_column.numeric_column(col))
        else:
            ret.append(tf.feature_column.indicator_column(
                tf.feature_column.categorical_column_with_vocabulary_list(col, list(df[col].unique()))))
    return ret

# An input function for providing input to a model from tf.Examples
def tfexamples_input_fn(examples, feature_spec, label, mode=tf.estimator.ModeKeys.EVAL,
                       num_epochs=None, 
                       batch_size=64):
    def ex_generator():
        for i in range(len(examples)):
            yield examples[i].SerializeToString()
    dataset = tf.data.Dataset.from_generator(
      ex_generator, tf.dtypes.string, tf.TensorShape([]))
    if mode == tf.estimator.ModeKeys.TRAIN:
        dataset = dataset.shuffle(buffer_size=2 * batch_size + 1)
    dataset = dataset.batch(batch_size)
    dataset = dataset.map(lambda tf_example: parse_tf_example(tf_example, label, feature_spec))
    dataset = dataset.repeat(num_epochs)
    return dataset

# Parses Tf.Example protos into features for the input function.
def parse_tf_example(example_proto, label, feature_spec):
    parsed_features = tf.io.parse_example(serialized=example_proto, features=feature_spec)
    target = parsed_features.pop(label)
    return parsed_features, target

# Converts a dataframe into a list of tf.Example protos.
def df_to_examples(df, columns=None):
    examples = []
    if columns == None:
        columns = df.columns.values.tolist()
    for index, row in df.iterrows():
        example = tf.train.Example()
        for col in columns:
            if df[col].dtype is np.dtype(np.int64):
                example.features.feature[col].int64_list.value.append(int(row[col]))
            elif df[col].dtype is np.dtype(np.float64):
                example.features.feature[col].float_list.value.append(row[col])
            elif row[col] == row[col]:
                example.features.feature[col].bytes_list.value.append(str(row[col]).encode('utf-8'))
        examples.append(example)
    return examples

# Converts a dataframe column into a column of 0's and 1's based on the provided test.
# Used to force label columns to be numeric for binary classification using a TF estimator.
def make_label_column_numeric(df, label_column, test):
  df[label_column] = np.where(test(df[label_column]), 1, 0)

```

</details>


### Step 2: Run and examine outputs
1. Run the Python code with Jupyter Notebook/VS Code (code cell by code cell using Ctrl-Alt-Enter). 
2. You will observe output generated upon each code cell execution. 
3. Examine the outputs of execution. (Please download the file [pdf](https://raw.githubusercontent.com/choojun/2023workshop/master/nc_with_python_sample_output/predictive_wealth_adultdata%20-%20Jupyter%20Notebook.pdf) to view it.)


4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.3:-LDA-CART-KNN-SVM-RF-NN-%5BR%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.5:-Long-Short-Term-Memory-(LSTM)-NN-%5BPython%5D)