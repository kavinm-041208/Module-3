# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
~~~
def remove(s):
    n = int(input("Enter the index: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    return a

s = input("Enter a string: ")
print("Result:", remove(s))
~~~
## Output
~~~
Enter a string: python
Enter the index: 2
Result: pyhon
~~~

## Result

The program successfully removes the character at the specified index from the given string.
