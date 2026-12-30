# Week 2 Report: Soham Patel(Soham-Ptl)

Copy this file to `reports/week2.md` and fill it in as you finish each task.
Write it yourself, in your own words. Do not paste AI-written text.
It is about your experience, not about being right. Failed attempts are welcome, and so is "I asked AI to explain X".
A few honest lines per question is enough.

## Setup
- Laptop OS (and WSL or Colab?): Mac OS
- Ollama model I used: Qwen3.5 4B

## Task 1: Running code safely
1. What I tried first : Implemented syntax checking, verdict classification, and code execution for Python and C++, then ran the provided pytest tests.
2. What went wrong or confused me: Five Python execution tests failed because of some error i did not know.
3. What I did about it (docs, a friend, AI): My mentor addressed the issue with me and helped me figure out the problem.
4. One thing I understand now: A sandbox must enforce memory, CPU time, and output limits before executing untrusted code. Platform differences can affect how these limits work.

## Task 2: The bug set
1. What I tried first: Created three buggy solutions and one correct solution using different problems and algorithms.
2. What went wrong or confused me: Finding unique bugs that passed sample tests but failed on carefully chosen inputs was challenging.
3. What I did about it (docs, a friend, AI): Used AI to explore bug ideas, manually tested edge cases and ran the bug-set validator.
4. One thing I understand now: Passing sample tests doesn't guarantee correctness; carefully designed edge cases can expose hidden bugs.

## Task 3: The stress tester
1. What I tried first: Implemented random testing that generates small inputs and compares my solution against a brute-force solution.
2. What went wrong or confused me: I was initially confused about how to generate useful test cases and how shrinking helps find a smaller counterexample.
3. What I did about it (docs, a friend, AI): Studied the youtube video's approach of using random generators, different seeds, and brute-force comparison, and used AI to understand how to implement it in Python.
4. One thing I understand now: Stress testing automatically finds cases where two solutions disagree, while shrinking reduces a failing case to make the bug easier to understand.

## Task 4: The speed checker
1. What I tried first: Implemented the functions to measure execution time, calculate the log-log slope, and classify the program's speed.
2. What went wrong or confused me: 2. I was confused about how to estimate time complexity from execution times at different input sizes.
3. What I did about it (docs, a friend, AI): I learned from the Bro Code youtube video about how we describe the big O notation, how the output scales as the input sizes increses and how we link the execution time with it.
4. One thing I understand now: 4. The slope of a log-log plot of input size against execution time can help estimate an algorithm's growth rate.

## Task 5: The tutor's brain
1. What I tried first: Implemented the agent's ability to understand tool requests, execute the requested tools, and generate a final response.
2. What went wrong or confused me: I found it difficult to handle invalid JSON responses and decide what the agent should do when it couldn't understand the model's reply.
3. What I did about it (docs, a friend, AI): Used AI to understand the parsing logic, fixed errors, and tested the agent using pytest.
4. One thing I understand now: An AI agent needs more than a model response; it also needs a way to validate actions, handle errors, and use tool results before giving an answer.

## Task 6: Measuring the tutor
1. What I tried first: Implemented failing-input verification, entry scoring, and the overall evaluation summary.
2. What went wrong or confused me: I was initially unsure how to verify that a reported bug was genuine rather than just trusting the tutor's answer. I also encountered a small typo during testing because of which I also failed some of the pytests.
3. What I did about it (docs, a friend, AI): Used AI to understand the verification logic. Found and fixed the typo, and ran the relevant pytest tests.
4. One thing I understand now: A bug should only count as found when the tutor identifies it and the supplied failing input actually demonstrates that the code is incorrect.
