Task 4: Automation Bias & Overconfidence 
Slide 1: Definition of Automation Bias
What is Automation Bias?

"Automation bias is the human tendency to favor and trust outputs from automated systems over their own observations or primary sources. In emergency medicine, this blind trust can lead first aiders to accept incorrect AI recommendations without double-checking the original medical guidelines."

Slide 2: The Danger of Overconfident AI in Care Settings
Why is overconfident AI dangerous?

"If a medical AI provides a wrong answer with a highly confident tone, a first aider might skip verifying it, delay calling 911, or apply a wrong procedure to a patient. In life-threatening situations, an overconfident AI isn't just a technical bug—it is a fatal risk."

Slide 3: How Our Project Solves This (The Code & Architecture)
(Point 1: No Hallucinations - Task 1)
Code Snippet (from final_pipeline.py):

python
prompt = f"""
STRICTLY FORBID answering from outside knowledge. 
Use ONLY the SOURCE CONTEXT provided below.
"""
Explanation:
We force the AI to rely only on the source. If the source doesn't have the answer, the AI simply cannot invent one. This prevents "Hallucination".

(Point 2: Verifiable Citations - Task 2 & 3)
Code Snippet (from final_pipeline.py):

python
prompt = f"""
Structure your answer EXACTLY as follows:

Recommendation: [Write your concise medical recommendation here]
Excerpt: [Copy the exact sentence from the source verbatim - Do NOT paraphrase]
Citation: Source: [Source Name], Page [Page Number]
"""
Explanation:
We force the system to show the exact original text and the page number. This allows the human first aider to read the source themselves, breaking the cycle of "blind trust" in the AI.

(Point 3: Honest Refusals - Task 5)
Code Snippet (from final_pipeline.py):

python
if check_refusal(question):
    print("\nI am designed strictly to answer emergency medical questions...")
    continue

# And inside the prompt:
"If the source does not contain enough information, reply with:
'Refusal: The provided source does not contain enough information to answer this question.'"
Explanation:
We detect when the AI is unsure. Instead of confidently guessing and risking a patient's life, the AI is programmed to honestly refuse and say "I don't have enough information." This is the safest behavior in medical settings.

Slide 4: Conclusion
Why this matters:

"By combining strict grounding, verifiable citations, and honest refusals, our system acts as a reliable assistant—not an overconfident doctor. We protect human judgment and ensure that every medical decision is backed by a real, verifiable source."


## Evaluation Summary

| Chunk Size | P@3   | P@4   | P@5   |
|------------|-------|-------|-------|
| 300/30     | 0.467 | 0.475 | 0.440 |
| 400/50     | 0.467 | 0.400 | 0.360 |
| **500/75** | **0.500** | **0.450** | **0.400** |

| Embedding Model       | P@3   | P@4   | P@5   | Latency (sec) |
|-----------------------|-------|-------|-------|---------------|
| all-MiniLM-L6-v2      | 0.467 | 0.475 | 0.440 | 0.025         |
| all-mpnet-base-v2     | 0.433 | 0.400 | 0.360 | 0.1275        |