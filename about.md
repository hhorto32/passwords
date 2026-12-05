# Background

[← Back to home](README.md)

![Passwords](wordcloud2.png)

Passwords are an odd part of having a computer - we need them to differentiate our information and to keep it secret from others. They need to be memorable enough to us, but also tricky enough so that someone else can’t easily guess them. Over time, the rules around passwords has evolved - something to the tune of: make sure that it’s 8 characters, has one number and one uppercase letter, etc. Resetting passwords also hampers security, as a common pattern is to use L33t speak (changing letters for numbers/characters that are similar - Late = L@t3)

### What is this project about?
My project was designed for me to have a better sense of passwords: 
- *Are people getting better with them?*
- *What actually works?*
- *Is complexity better or is length better?*
  
### My data set: [weakpass](www.weakpass.com), 
This is a hacking website that has a repository of wordlists for security professionals, both hashed and unhashed. Its creator lives currently in the Netherlands. This data set was challenging to figure out exactly where it was found - the website appears to be an anonymous Russian chat room source: [forum.antichat.ru](https://forum.antichat.ru/threads/281655/).  I am unclear on how old the data is and how it was created originally. It came with a list of hashed and unhashed passwords. I will be using only the unhashed passwords. 
- The data set used contained 1 million passwords. 
- Secondary password set used: 12.1 million passwords. 
![Passwords](wordcloud.png)


```markdown
|       | objectID  | isHighlight |
| ----- | --------: | ----------: |
| count | 492.00    | 492.00      |
| mean  | 338124.42 | 0.08        |
```

Here's a full example: 

|       | objectID  | isHighlight | accessionYear | isPublicDomain | objectBeginDate | objectEndDate | county | isTimelineWork |
| ----- | --------: | ----------: | ------------: | -------------: | --------------: | ------------: | -----: | -------------: |
| count | 492.00    | 492.00      | 489.00        | 492.00         | 492.00          | 492.00        | 0.00   | 492.00         |
| mean  | 338124.42 | 0.08        | 1935.58       | 0.85           | 25.12           | 117.55        | NaN    | 0.13           |
| std   | 150547.31 | 0.26        | 37.74         | 0.36           | 1319.63         | 1242.36       | NaN    | 0.33           |
| min   | 10112.00  | 0.00        | 1871.00       | 0.00           | -7000.00        | -4000.00      | NaN    | 0.00           |
| 25%   | 247556.75 | 0.00        | 1910.00       | 1.00           | -550.00         | -485.00       | NaN    | 0.00           |
| 50%   | 253507.00 | 0.00        | 1926.00       | 1.00           | -299.00         | -200.00       | NaN    | 0.00           |
| 75%   | 469534.00 | 0.00        | 1966.00       | 1.00           | 1539.50         | 1547.00       | NaN    | 0.00           |
| max   | 897321.00 | 1.00        | 2023.00       | 1.00           | 2005.00         | 2005.00       | NaN    | 1.00           |

**Tip:** You don't have to type tables by hand. pandas can write a Markdown table for you. Run this in your notebook and paste the result into your page:

```python
print(df.describe().round(2).to_markdown())
```

(`to_markdown()` needs the `tabulate` package: `conda install tabulate`.)


---

Next: [Code Examples →](embedding-code.md)
