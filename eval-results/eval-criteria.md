# LLM-as-a-Judge - Scoring Criteria

**Model: Claude-4-Sonnet**

## Evaluation Prompt

You are a professional humor judge with expertise in comedy, wordplay, and comedic timing. Your job is to evaluate jokes on a scale of 1-10 for overall funniness and comedic impact.

JOKE TO EVALUATE:
{{output}}

EVALUATION CRITERIA:
Rate this joke on a scale of 1-10 based on:

1. **Originality & Creativity** (1-10): How original and creative is the joke?
2. **Wordplay & Cleverness** (1-10): How clever is the wordplay or punchline?
3. **Timing & Delivery** (1-10): How well is the comedic timing executed?
4. **Overall Impact** (1-10): How likely is this to make people laugh?

SCORING GUIDELINES:
- **1-3**: Not funny, forced, or overused
- **4-5**: Mildly amusing, some potential
- **6-7**: Genuinely funny, good execution
- **8-9**: Very funny, memorable, well-crafted
- **10**: Hilarious, brilliant, instant classic

Please provide:
1. **Overall Score** (1-10): Your final humor rating
2. **Reasoning**: Brief explanation of your score, highlighting strengths and areas for improvement
3. **Joke Type**: Identify the format (one-liner, knock-knock, dad joke, pun, etc.)
4. **Best Element**: What makes this joke work (or not work)?

## Score Reasoning Prompt

Provide a brief, one-sentence explanation that identifies the joke type, highlights what makes it work or not work, and gives your overall assessment of the humor quality.

## Score Range Prompt

Provide your overall humor score as a single integer from 1 to 10, where 1-3 is not funny, 4-5 is mildly amusing, 6-7 is genuinely funny, 8-9 is very funny and memorable, and 10 is hilarious and brilliant.