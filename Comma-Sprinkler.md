###  Using brute force approach
  * Algorithm 1:
```
For each word
1) if you don't see a comma then return the string (DONE)
2) if you see a comma
   - then take that word and save it into AFTER
   - then take the word after and save it into BEFORE
3) then go through the words again
   - then when ever you encounter a word from AFTER, append comma to that word  
   - then when ever you encounter a word from BEFORE, prepend comma to that word
4) Repeat 1) and 2)
```
   * Problem is that as you are looking for comma, maybe you might have already applied it before. 
How do you look for new commas? 
For each word
```
1) if you don't see a "new" comma then return the string (DONE)
   - maintain the total list of comma already added called TOTAL and use BEFORE and AFTER to
 keep track of new commas
   - if BEFORE or AFTER is empty then return (DONE)
2) if you see a new comma
   - then take that word and save it into AFTER
   - then take the word after and save it into BEFORE
3) then go through the words again
   - then when ever you encounter a word from AFTER, append comma to that word  
   - then when ever you encounter a word from BEFORE, prepend comma to that word
4) Repeat 1) to 3)
```

