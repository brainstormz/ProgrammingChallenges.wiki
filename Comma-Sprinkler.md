###  Using brute force approach

* Finalized algorithm

```
- Note: the order of the word does not change and comma always comes after a word. 
Namely, if we find a comma for word X, then we will know that for every i word we need to append comma, 
and for every i+1 word we need to append we comma to i word.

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

* I tried using ArrayList, but algorithm was not efficient. I exceeded the time limit.
```
import java.util.*;

public class CommaSprinkler {
	public static String filteredToken(String token)
	{
		String t = null;
		if (token.charAt(token.length()-1) == ',' || 
				token.charAt(token.length()-1) == '.')
		{
			t = token.substring(0, token.length()-1);
		}
		else 
		{
			t = token;
		}
		return t;
	}	
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		ArrayList<String> tokens = new ArrayList<>();
		HashSet<String> total = new HashSet<String>();
		ArrayList<String> before = new ArrayList<>();	
		ArrayList<String> after = new ArrayList<>();

		while (sc.hasNext()) {

			String input = sc.nextLine();
			StringTokenizer tokenizer = new StringTokenizer(input);
			while (tokenizer.hasMoreTokens()) {
				tokens.add(tokenizer.nextToken());
			}
			while (true) {
				for (int i = 0; i < tokens.size(); i++) {
					String token = tokens.get(i);
					if (token.charAt(token.length() - 1) == ',') {
						if (!total.contains(token)) {
							total.add(token);
							after.add(token);
						}
						if (i + 1 < tokens.size()) {
							String nextToken = tokens.get(i+1);
							if (!total.contains(nextToken)) {
								total.add(nextToken);
								before.add(nextToken);
							}
						}
					}
				}
			
		
				if (before.size() == 0 && after.size() == 0) {
					break;
				}
				for (int i = 0; i < before.size(); i++) {
					for (int j = 0; j < tokens.size(); j++) {
						
						String filteredToken = filteredToken(tokens.get(j));
						String filteredBefore = filteredToken(before.get(i));
						if (filteredToken.equals(filteredBefore)) {
							if (j - 1 >= 0) {
								String t = tokens.get(j-1);
								
								if (t.charAt(t.length() - 1) != ',' && t.charAt(t.length() - 1) != '.') {
									t = t + ",";
									tokens.set(j-1, t);
									
								}
							}
						}
					}
				}
			
				for (int i = 0; i < after.size(); i++)
				{
					for (int j = 0; j < tokens.size(); j++){
						
						String filteredToken = filteredToken(tokens.get(j));
						String filteredAfter = filteredToken(after.get(i));
						if (filteredToken.equals(filteredAfter))
						{
							String t = tokens.get(j);
							if (t.charAt(t.length() -1) != ',' && t.charAt(t.length() - 1) != '.')
							{
								tokens.set(j,t+",");

							}

							
						}
					}
				}
				before.clear();
				after.clear();
			}
			for (int i = 0; i < tokens.size(); i++) {
				System.out.print(tokens.get(i) + " ");
			}
			

		}
	}
}
```
###  Optimization

