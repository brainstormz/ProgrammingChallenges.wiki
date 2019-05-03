###  Using brute force approach

* Finalized algorithm

```
- Note: the order of the word does not change and comma always comes after a word. Namely, if we find a comma for word X, then we will know that for every i word we need to append comma, and for every i+1 word we need to append we comma to i word.

we have 4 data structure
ArrayList tokens // this keeps track of our mutable string result
Hashset total // this keeps track of comma that has already been applied
ArrayList before // for element in the list, we append comma to the previous element
ArrayList after // for element in the list, we append comma to the element

First find the position of word that has comma
1) Tokenize the input
   - please sit spot. sit spot, sit. spot here now here.
   into
   - [ please, sit, spot., sit, spot,, sit., spot, here, now, here. ]
2) For each token
   - if it has a comma, but if it exists in TOTAL (already applied), we skip
   - if it has a comma, but doesn't exist in TOTAL (not applied),
     we add it to TOTAL,    
     we add (ith) word to AFTER, 
     we add (ith + 1) word to BEFORE
     // when added to these data structure it has to be stripped of comma and period
3) if BEFORE and AFTER is empty then we exit because all the comma has been applied
4) else
   - for each pattern in BEFORE
     - if it matches the token then we add a comma to the token before
     // when comparing, the token must be stripped off all comma and period
   - for each pattern in AFTER
     - if it matches the token then we add a comma to the current token
     // when comparing, the token must be stripped off all comma and period



```

