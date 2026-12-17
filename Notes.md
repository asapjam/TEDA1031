# TEDA 1031: Python Fundamentals

Google CoLab is a great way to collaborate on python code. in real-time.


# Module 2 - Exploratory Data Analysis (EDA)
## Pandas
Pandas is a library (ie. a bunch of code that somebody else wrote) that is ubiquitously used in the data analytics world to load, clean, analyze, and export data. It is pre-installed into Google Colab and simply needs to be imported using the import command to use it in the Python code.

    import pandas as pd    

Pandas imports data as DataFrames, which are special tables.

    df = pd.read_csv('titanic.csv')

## Dataframes 
Dataframes are essentially Microsoft Excel spreadsheets with superpowers, since they come with methods for accessing and manipulating data built in.

Properties
 - df.shape
 
 
Dataframe Functions
 - df.info()
 - df.describe()
 - df.head()
 - df.tail()

DataFrame Export
    Export the dataframe as a CSV
        df.to_csv('new_titanic.csv')
    Export the dataframe as an Excel file
        df.to_excel('new_titanic.xlsx')

### Querying a Dataframe
.loc[ Row_index , Column_name ]
    Uses named indexes
> Ex.
df.loc[ 3 , 'Name' ]

.iloc[ Row_index , Column_index ]
    Uses a column index, in this example Name is 4th column (So position 3 since we start with 0).
> Ex.
df.iloc[ 3 , 3 ]

Grabbing multiple things at once uses the colon ( : ).

    # Get a range of rows and a single column
    df.loc[3:7, 'Name']

    # Get a single row and a range of columns
    df.loc[50, 'Name':'SibSp']

    # Get a range of rows and a range of columns
    df.loc[3:7, 'Name':'SibSp']

    # Get a range of rows and all columns
    df.loc[3:7, :]

    # Get all rows and a range of columns
    df.loc[:, 'Name':'SibSp']

    # This code gets three specific rows of data with named indexes 4, 12, and 844
    # It only gets the columns 'Name', 'Age', and 'Fare'
    df.loc[[4, 12, 844], ['Name', 'Age', 'Fare']]

Shorthand for grabbing an entire column

    df["Fare"]

Count rows with the .value_counts() function after our query.
You can then get a percentage by passing a normalize=true argument to the value_counts() function.

### Modify Data
Generally hardcoding changes is bad, you should use functions for rounding/data alterations when possible.

Change a single value
>df.loc[1, 'Fare'] = 71.28

Changing entire columns
> df['Fare'] = round(df['Fare'], 2)
df['Embarked'] = df['Embarked'].replace({'S': 'Southampton', 'C': 'Cherbourg', 'Q': 'Queenstown'})

Add a column
    Simply set a column name that doesn't exist yet
>df['Fare Value in 2023'] = df['Fare'] * 30.9329

Delete a column
>df = df.drop(columns=['Cabin'])

Delete a row
> df = df.drop(index=[1, 889]

Sort data
>df = df.sort_values(by='Fare', ascending=False)

### Descriptive Statistics
- Count - Counts how many total observations are in a data set.
- Count unique - Counts how many distinct observations are in a data set.
- Sum - The result of adding up all the values in a data set.
- Average (mean) - Computed by dividing the sum by the count. The average gives an approximation to the center of the data set, although it is heavily affected by outliers (extreme values).
- Median - The middle number after sorting. Approximates the center of a data set and represents a typical observation.
- Percentile - Similar to the median (the median is the 50th percentile) but is the value at the nth percentile in a data set.
- Minimum/maximum - The smallest/largest values in a data set.
- Correlation (R) - Measures the strength and direction of the linear relationship between two numerical variables.

| Descriptive Statistic |       Method       |
|:---------------------:|:------------------:|
|         Count         |    `.count()`     |
|      Count Unique     |   `.nunique()`    |
|          Sum          |      `.sum()`      |
|        Average        |     `.mean()`      |
|        Median         |    `.median()`     |
|  Standard Deviation   |    `.std()`      |
|      Percentile       |   `.quantile(0.25)`    |
|      Correlation      |  `.corr()` |
|        Minimum        |      `.min()`      |
|        Maximum        |      `.max()`      |
|      Count Null Values        |      `.isna().sum()`      |

Note: Correlation requires two selected columns.

Usually it's best to select a single column and perform the function on that isolated column.

### GroupBy and Aggregate

What was the average age of each passenger considering where they embarked from?

    df[['Age', 'Embarked']].groupby('Embarked').mean()

How many people survived and how many people died from each passenger class?

    df[['PassengerId', 'Pclass', 'Survived']].groupby(['Survived', 'Pclass']).count().reset_index()

What is the average age and fare each passnger paid, considering gender and survival?

    df.groupby(['Sex', 'Survived']).agg({'Fare': 'mean', 'Age': 'mean'})

What is the average fare per passenger class?

    df.groupby('Pclass').agg({'Fare': 'mean'})

What is the average, median, and standard deviation of Fare for each Sex of passengers on the Titanic?

    df.groupby('Sex').agg({'Fare': ['mean', 'median', 'std']})

## Module 3 - Conditions and Filtering
Conditions are the if/else statements we are familiar with.

### Filtering
Done fundamentally by using comparison operators.
Essentially filters are saved as new dataframes (which are then assigned to variables) that only include the data you're filtering for.

For example, if you wanted to find all the passengers that were in first-class:
    df['Pclass'] == 1
If you wanted to save this as it's own dataframe:
    first_class = df[df['Pclass'] == 1]
If you then wanted to find the average fare for first-class:
    first_class['Fare'].mean()

Pandas requires you to use symbols to represent "and", "or" and "not"
They are &, |, and ~ respectively.

For example:
    (df['Sex'] == 'male') & (df['Age'] < 30)
    df[~(df['Pclass'] == 1) & (df['Sex'] == 'male')]
    old_survivors = df[(df["Survived"] == 1) & (df["Age"] > 50)]
    old_survivors["Fare"].mean()

## Module 4: Dictionaries, Lists, & Loops

Dictionaries:

    x = {
    "Age" : 3
    "Color" : "Blue"
    }

- .pop("key_name")
  - Removes a key-value pair.
- x["Age"]
  - returns the value 3.

Lists:

    my_list = [1, 2, 3, 'four', 'five']  # list with integers and strings
    empty_list = []  # an empty list
    nested_list = [[1, 2], [3, 4], [5, 6]]  # a list of lists

- .remove("list_entry")
  - Removes the item from the List.
- .append("new_entry")
  - Adds a List entry.
- .pop(0)
  - Removes an item by its index position.

Combined:

    state_1 = {
    'state': 'Utah',
    'precipitation': 3.1,
    'temperature': 79.4
    }
    state_2 = {
        'state': 'Idaho',
        'precipitation': 6.3,
        'temperature': 83.1
    }
    
    state_3 = {
        'state': 'Wyoming',
        'precipitation': 8.0,
        'temperature': 94.4
    }
    
    # Create a list of dictionaries
    states = [state_1, state_2, state_3]
    print(states)

    # Get the temperature of the first state
    states[0]['temperature']

For Loops:

    movies = ['Nacho Libre', 'Jaws', 'Encanto']
    
    for movie in movies:
        print(movie)

In Pandas:

    counter = {} # The counter is a dictionary that will hold all of the programming languages as keys, and the counts of how many times they appeared as values
    
    for i, row in df.iterrows():
        for language in eval(row['LanguageHaveWorkedWith']):
            if language in counter:  # This line checks to see if the language currently being viewed already exists as a key in the counter dictionary
                counter[language] += 1  # Notice that language is not in quotation marks. That is because we want language to represent whatever language is in the data, not the literal word "language"
            else:
                counter[language] = 1

