# Midterm report

Name: Soham Patel
Roll number: 26B3318
Improvement option (A, B, C or D): Skipped

<!-- About one page in total, in your own words. Mentioning that AI helped you understand something is fine. -->

## 1. How my tutor answered one doubt

I tested my tutor with the question, "What is a monotonic stack?" Since I did not provide code, the tutor selected the concept route. It searched the notes and returned three relevant sections:

- Monotonic deque for sliding window maximum

- Next greater element, step by step

- Common bugs

I ran it in no model mode, so it listed the retrieved notes instead of generating an explanation using an LLM.These results were useful but I think that if the tutor explains the concept by connecting the notes to a complete answer, then it would be more helpful for the user.


## 2. My improvement and its numbers

I skipped the optional improvement task. One weakness I noticed is that the concept route in no model mode only returns retrieved notes. It does not explain the concept or connect the notes into a complete answer. A possible improvement would be to improve the notes retrieval query and use an LLM to generate an explanation grounded in the retrieved notes, with citations.


## 3. One failure I could not fix

In my tools evaluation, the entry mentors-09 had a syntax error on line 6. The tutor correctly identified the missing colon but could not check the program's logic because the code could not be executed. It shows that the tutor can identify syntax errors, but it cannot verify logical correctness until the syntax errors are fixed. So if there is a syntax as well as a logical error, the tutor can effectively find the syntax error but sometimes misses the logical error because the syntax is wrong. If the syntax would have been correct, the logical errors would probably get caught.


## 4. What I would try next

I would try improving the relevance of the notes returned for concept doubts. I would measure this by checking how often the correct note appears among the top two search results, using the same evaluation questions before and after the change.