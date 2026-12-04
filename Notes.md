# TEDA 1031: Python Fundamentals

Google CoLab is a great way to collaborate on python code. in real-time.

# Pandas
Pandas is a library (ie. a bunch of code that somebody else wrote) that is ubiquitously used in the data analytics world to load, clean, analyze, and export data. It is pre-installed into Google Colab and simply needs to be imported using the import command to use it in the Python code.

    import pandas as pd    

Pandas imports data as DataFrames, which are special tables.

    df = pd.read_csv('titanic.csv')

## Dataframes 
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

