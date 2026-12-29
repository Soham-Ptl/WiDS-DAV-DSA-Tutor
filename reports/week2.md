# Week 2 Report: Soham Patel(Soham-Ptl)

Copy this file to `reports/week2.md` and fill it in as you finish each task.
Write it yourself, in your own words. Do not paste AI-written text.
It is about your experience, not about being right. Failed attempts are welcome, and so is "I asked AI to explain X".
A few honest lines per question is enough.

## Setup
- Laptop OS (and WSL or Colab?): Mac OS
- Ollama model I used:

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
1. What I tried first:
2. What went wrong or confused me:
3. What I did about it (docs, a friend, AI):
4. One thing I understand now:

## Task 5: The tutor's brain
1. What I tried first:
2. What went wrong or confused me:
3. What I did about it (docs, a friend, AI):
4. One thing I understand now:

## Task 6: Measuring the tutor
1. What I tried first:
2. What went wrong or confused me:
3. What I did about it (docs, a friend, AI):
4. One thing I understand now:
