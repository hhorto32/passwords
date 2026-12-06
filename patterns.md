# Patterns

[← Back to home](README.md)

## The Dictionary Attack

#### Think about reading through a dictionary - it's a list of words in a certain order. They get typed in and it's a simple boolean - does it match?
#### - **Yes** - if so, you've been hacked.
#### - **No**, the list keeps running. And if you use a common password there's a strong likelihood that no turns into a yes.

## Why This Still Works?

### Which do you think is the most popular password? 
- **password**
- **John1992**
- **@gmail.com**

#### There's a list of common patterns that most of us do because we want to remember our passwords -  we rely on personal (now publically posted information). We use birthdays, birth years, our name, our dog's name, our high school, our religion, our favorite bad words and from this data set, most people used simple number patterns like 12345678 & password. 

##How the Code Worked: 

```python
popular_items_df = (
    df["password"]
    .dropna()
    .astype(str)
    .str.split(",")
    .explode()
    .str.strip()
    .value_counts()
    .rename_axis("password")
    .reset_index(name="count")
)

print(popular_items_df.head(50))
```
About the Code:
After making the data frame, I searched for the column labeled password and then I needed a few different pieces to parse each part of the word:
- *dropna()* - removes any null values
- *astype(str)* - in Pandas, this takes it and makes the column type into a string. 
- *.str.split(",")* - since I had a .csv, I knew each new word ended with a comma  
- *.explode()* - sort of works like a non-aggregated pivot table, where the first row element in a dictionary becomes a column element that sorts the other elements. This can be done row by row or with a concatenation type pattern. 
- *.str.strip()* - this gets rid of any spaces or extra characters so that the next step works. 
- *value_counts* - aggregates how many of the same word are in the new list
- *rename_axis* - originally it didn't have a name
- *reset_index* - this was also to rename the new column of aggegate values since this was being reformatted as a data frame. 
- *print(popular_items_df.head(10))* - I printed the first 50 terms only, because without truncating the data, it crashed jupyter lab, because my data set was large. 

I chose 50 to see what happened and if I could find any repeat patterns - like personal information, password & numbers. Below is a curated list of patterns that I found: 

## Visual connections: 
- Last row of the keyboard: *zxcvbnm*
- First line pattern: *1092938457*
![bargraph_popular](/bargraph/popular.png)
![bargraph_bad](/bargraph/bad.png)

## Personal Information: 
- Using email as a password: *_____@gmail.com*
- Using password as a password: *password*
- First names: *William, Daniel*
- Dates: *19…*
![bargraph_personal](/bargraph/numbers.png)

| password                   | Number |
|----------------------------|---     |
| @gmail.com                 | 6      | 
| cindyescalante55@gmail.com | 3      | 
| 3dmax2121@gmail.com        | 2      | 
| srinu.movva@gmail.com      | 2      |
| ladanguang11@gmail.com     | 2      | 
| rajsingh2010@gmail.com     | 2      | 
| krish.g450@gmail.com       | 2      |  
| hariniganesan@gmail.com    | 2      |  
| treihana8@gmail.com        | 2      | 
| mailtopreethu@gmail.com    | 2      |  
| Total: 4619                |        | 

## Profanity:
![bargraph_swearing](/bargraph/profanity.png)

## Christianity: 
![bargraph_religion](/bargraph/religion.png)

## Animals:
Monkey & Dragon are the most popular passwords involving animals. 
![bargraph_animals](/bargraph/animals.png)

[Next →](test_a_password.md) 
[← Back to home](README.md)
