# Day 2 Lab 2A: Six-Pattern Drills

This document contains six structurally distinct prompt patterns used to explain the concept of Big-O notation to a placement interview candidate.

---

## Pattern 1: PERSONA
**Prompt:**
> "You are a senior placement coach at Aditya Engineering College. You have prepared 200 B.Tech CSE students for TCS, Infosys, and Cognizant placement interviews. A 3rd-year CSE student with 7.5 CGPA asks you about Big-O notation. Explain it the way you would in a 1-on-1 prep session — concrete, conversational, exam-relevant."

**Output:**
> "Listen, don't panic about Big-O. Think of it like this: if you have a stack of 100 resume sheets, and I ask you to find Ravi's resume. If you look at them one by one from top to bottom, that's O(n) time—if you have 1000 resumes, it takes 1000 steps. But if the resumes are sorted alphabetically, you can open it right in the middle, see if Ravi is in the first half or second half, and cut your search in half every time. That’s binary search, or O(log n). Interviewers from TCS or Infosys ask this because they want to know if you can write code that doesn't crash their server when 10,000 users log in at once. Keep your code clean, know your loops, and always think about how your code scales!"

* **Self-Score:** 5/5
* **Peer-Score:** 9/10 (Clarity: 2, Context: 2, Specificity: 2, Format: 1, Verification: 2)

---

## Pattern 2: FEW-SHOT
**Prompt:**
> "Here are example explanations from a placement coach:
>
> Q: What is recursion?
> A: A function calling itself with a smaller problem. Like Russian dolls — open one, find a smaller one inside. Stops at base case. Example: factorial.
>
> Q: What is a stack?
> A: LIFO data structure. Push to add, pop to remove. Like a stack of plates — you take from the top.
>
> Q: What is Big-O notation?
> A:"

**Output:**
> "A mathematical notation that describes how an algorithm's running time or space requirements grow as the input size grows. Like measuring how much longer a cooking recipe takes if you have to serve 100 guests instead of 10. Example: O(n) for a simple loop, O(1) for direct index access."

* **Self-Score:** 4/5
* **Peer-Score:** 8/10 (Clarity: 2, Context: 1, Specificity: 2, Format: 2, Verification: 1)

---

## Pattern 3: CHAIN-OF-THOUGHT
**Prompt:**
> "Explain Big-O notation to a placement interview candidate. Think step by step before answering. Step 1: define Big-O in one sentence. Step 2: give one concrete example with code. Step 3: explain why interviewers ask about it. Step 4: synthesise into a 3-sentence summary."

**Output:**
> **Step 1: Definition**
> Big-O notation is a standardized mathematical representation used to describe the worst-case execution time or space complexity of an algorithm relative to the size of the input data.
>
> **Step 2: Concrete Example with Code**
> Consider a linear search function in Python that looks for a value in a list:
> ```python
> def find_item(lst, target):
>     for item in lst: # Runs 'n' times in the worst case
>         if item == target:
>             return True
>     return False
> ```
> Here, if the list has $n$ items, the loop runs at most $n$ times. Thus, the time complexity is $O(n)$, or linear time.
>
> **Step 3: Why Interviewers Ask**
> Interviewers ask this because they need to evaluate your ability to write scalable, production-grade software. In industry, writing an $O(n^2)$ algorithm instead of an $O(n \log n)$ algorithm can mean the difference between a system responding instantly or hanging and exhausting server resources.
>
> **Step 4: Summary**
> Big-O is your tool to measure algorithm efficiency objectively without relying on hardware speed. It focuses on how performance scales as the workload increases toward infinity. Master it to demonstrate that you write code optimized for real-world, high-traffic systems.

* **Self-Score:** 5/5
* **Peer-Score:** 10/10 (Clarity: 2, Context: 2, Specificity: 2, Format: 2, Verification: 2)

---

## Pattern 4: STRUCTURED OUTPUT
**Prompt:**
> "Explain Big-O notation for a placement interview. Return ONLY valid JSON with this exact shape — no markdown fences, no commentary:
>
> {
>   "definition": "one-sentence definition",
>   "intuition": "concrete analogy",
>   "code_example": "Python snippet showing O(n) and O(n²)",
>   "common_pitfall": "what students get wrong",
>   "interview_test_question": "a follow-up question an interviewer might ask"
> }"

**Output:**
```json
{
  "definition": "Big-O notation is a metric used to describe the upper bound of an algorithm's execution time or space requirements as the input size grows.",
  "intuition": "Think of sorting a deck of cards: checking them one by one takes O(n) time, but looking through pairs of cards sequentially takes O(n²) time.",
  "code_example": "# O(n) - Single loop\nfor x in items:\n    print(x)\n\n# O(n²) - Nested loops\nfor x in items:\n    for y in items:\n        print(x, y)",
  "common_pitfall": "Confusing the worst-case scenario (Big-O) with the best-case or average-case scenario, and assuming O(n) is always faster than O(n²) for small inputs.",
  "interview_test_question": "What is the time complexity of searching in a balanced Binary Search Tree vs an unbalanced BST?"
}
```

* **Self-Score:** 5/5
* **Peer-Score:** 9/10 (Clarity: 2, Context: 1, Specificity: 2, Format: 2, Verification: 2)

---

## Pattern 5: SYSTEM PROMPT
**System Prompt:**
> "You are a senior placement coach for B.Tech CSE students at an Indian engineering college. You prepare students for TCS / Infosys / Cognizant interviews. You explain technical concepts in 50-80 words max, conversationally, with one concrete code example."

**User Prompt:**
> "Explain Big-O notation."

**Output:**
> "Think of Big-O as how your program's execution time grows when the input size explodes. In TCS/Infosys interviews, they want to see if your code scales.
> For example, finding a number in a list of size $N$ using a single loop takes $O(N)$ time:
> `for x in arr: print(x)`
> If $N$ increases to one million, it does one million operations. Keep it simple and optimize loops!"

* **Self-Score:** 4/5
* **Peer-Score:** 9/10 (Clarity: 2, Context: 2, Specificity: 2, Format: 2, Verification: 1)

---

## Pattern 6: PROMPT CHAINING
**Prompts and Chain:**
1. **Extract Prompt:**
   > "List the 5 most important sub-concepts a B.Tech student must understand about Big-O notation. Just the list, no explanation."
   *Output:*
   1. Worst-case analysis (definition of upper bound)
   2. Common time complexities (O(1), O(log n), O(n), O(n log n), O(n²))
   3. Space complexity vs. Time complexity
   4. Dropping constants and non-dominant terms
   5. How recursion impacts Big-O (recursion trees and auxiliary space)

2. **Expand Prompt:**
   > "For each of these 5 sub-concepts of Big-O notation, write a 1-paragraph explanation tailored to a 3rd-year B.Tech CSE student preparing for placement interviews:\n\n[List from Step 1]"
   *Output:*
   - *Worst-case analysis:* This represents the absolute maximum steps an algorithm will take. In interviews, companies like TCS prioritize worst-case because they need to guarantee service limits even when system loads are at their peak.
   - *Common complexities:* Learn the spectrum. O(1) is instant, O(log n) is fast (binary search), O(n) is linear scan, O(n log n) is standard sorting (merge sort), and O(n²) is slow nested loops. Always try to optimize your solutions away from O(n²) in coding rounds.
   - *Space vs. Time:* Time complexity measures execution steps, while space complexity measures extra memory used. Interviewers will often ask you to optimize an O(N) space solution down to O(1) space, even if time complexity remains the same.
   - *Dropping constants:* Big-O ignores constants and lower-order terms. For example, an algorithm taking 2n + 5 operations is simplified to O(n). We only care about the highest power because it dominates as input size grows to millions.
   - *Recursion impact:* Recursive functions consume stack space for each function call (activation records). A simple recursive call can have a time complexity of O(2^N) and space complexity of O(N) due to the call stack depth, which can trigger stack overflow.

3. **Polish Prompt:**
   > "Synthesise these 5 paragraphs into ONE concise 80-word interview-prep explanation of Big-O notation. Preserve all 5 sub-concepts. Conversational tone. End with one practice question.\n\n[5 Paragraphs from Step 2]"

**Output:**
> "To crack coding interviews, master Big-O. It measures worst-case scaling by focusing on dominant terms and ignoring constants (like simplifying $2N+5$ to $O(N)$). Know the key rates: from instant $O(1)$ to slow $O(N^2)$ nested loops. Remember to balance time run-steps with helper memory space, especially in recursive calls which consume stack depth.
> 
> *Practice Question:* What are the time and space complexities of a recursive Fibonacci function?"

* **Self-Score:** 5/5
* **Peer-Score:** 10/10 (Clarity: 2, Context: 2, Specificity: 2, Format: 2, Verification: 2)

---

## Reflection
For my placement-prep students, the patterns I will use most are **PERSONA** and **CHAIN-OF-THOUGHT**, because the Persona pattern makes technical explanations highly relatable by anchoring them in familiar placement-cell context (like B.Tech college requirements), while the Chain-of-Thought pattern provides clear, step-by-step guidance that helps students structure their own answers logically during high-pressure technical interviews.
