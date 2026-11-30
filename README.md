# llm-sentiment-prompt-study
A qualitative study of six LLM sentiment-analysis runs across a customer complaint, a photography tutorial, and a cricket celebration. Compares how prompt wording, roles, and temperature affect labels and explanations.

# How Do Prompts Shape LLM Sentiment Analysis?

Can a language model distinguish an encouraging writing style from a positive opinion? This project explores that question through six sentiment-analysis runs on three texts. A fitness-centre complaint and a celebratory cricket post express clear attitudes. A photography tutorial presents a harder case because advice can sound enthusiastic even when its main purpose is to instruct.

## Experiment design

Each text was analysed twice in a Hugging Face Space. The task stayed the same across all six runs: identify the overall sentiment and explain it using evidence from the text.

| Input | Strategy 1 | Strategy 2 |
| --- | --- | --- |
| Fitness-centre complaint letter | Direct prompt, technical analyst role, temperature 0.3 | Role-based prompt, creative assistant role, temperature 0.5 |
| Travel photography tutorial on composition | Direct prompt, no assigned role, temperature 0.2 | Combined prompt, technical analyst role, temperature 0.4 |
| Virat Kohli’s Instagram caption celebrating India’s women’s cricket World Cup victory | Chain-of-thought prompt, no assigned role, temperature 0.3 | Chain-of-thought prompt, technical analyst role, temperature 0.4 |

The qualitative evaluation considered five questions. Did the label match the author’s reading? Did the response capture mixed emotions? Did it cite relevant evidence? Did the explanation fit the whole text? Did it stay focused on sentiment or drift into summarising the content?

## Findings

| Input | What the comparison showed |
| --- | --- |
| Complaint letter | Both runs identified strongly negative sentiment. The direct response gave a concise justification. The role-based response connected the writer’s frustration to specific concerns about service, staff conduct, and value for money. |
| Photography tutorial | The direct output called the tutorial “overwhelmingly positive and encouraging.” The combined output identified neutral elements in individual passages but still concluded that the overall outlook was positive. The assignment report interpreted the second run as neutral with positive undertones. This difference matters when comparing the model’s recorded conclusion with the evaluator’s reading. |
| Cricket caption | Both runs identified strong positive sentiment. The explanations grounded that judgment in congratulations, praise for the team, expressions of national pride, and hopes for future players. Changing the role and temperature left the overall label stable in this pair. |

The clearest difference emerged in the tutorial. A model can correctly recognise encouragement in individual sentences and still overstate how much sentiment the document expresses as a whole.

## Project documents

- **25209399_LMM_Assignment 1.docx** — Research question, document selection, experiment design, evaluation criteria, and interpretation of the results.
- **Strategies results.docx** — Recorded responses for all six runs, labelled by document and strategy. Use this file to check the model’s wording against the report’s interpretation.

## Limitations

This is an exploratory study of three texts, with one recorded response per configuration and one evaluator’s expected labels. Prompt wording, role, and temperature changed together in several comparisons, so an observed difference cannot be attributed to any one setting. The results support a qualitative comparison rather than an accuracy estimate.

## Author

Pavan Kalyan Reddy Vallabureddy  
MSc Information Systems, University College Dublin
