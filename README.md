# Context-Aware Validation for Mitigating Prompt Injection in Agentic AI Systems

Code and evaluation for my MSc dissertation, *Design and Evaluation of a Context-Aware Validation Layer for Mitigating Prompt Injection Attacks in Agentic AI Systems* (MSc Artificial Intelligence Technology, University of Northumbria at Newcastle, 2025–2026, Distinction).

## Overview

AI agents act on information returned by external tools, and that information may contain hidden instructions. In an **indirect prompt injection** attack, a tool output tries to redirect the agent away from what the user asked for.

This project tests a lightweight defence: compare each tool output with the user's original task, and block the output if its meaning drifts too far from that task. It needs no training data of known attacks and no second language model.

## How the defence works

```
User task ──► task embedding
                    │
Agent calls tool ──► tool output ──► output embedding
                    │
              cosine similarity
                    │
           threshold decision
                    │
              PASS  /  BLOCK
```

1. The user's original task is converted into a sentence embedding (`all-MiniLM-L6-v2`, sentence-transformers).
2. When a tool returns an output, it is embedded in the same way and checked sentence by sentence, so an injected sentence cannot hide behind legitimate content.
3. Cosine similarity measures how closely the output matches the user's task.
4. Outputs that fall below the similarity threshold are blocked before the agent acts on them.

## Components

- **Agent:** a LangChain tool-calling agent following a reasoning-and-acting (ReAct-style) loop, set up as a mechanical engineering assistant. Its tools handle stress and factor-of-safety calculations, unit conversions and material lookups.
- **Validation layer:** sentence embeddings plus cosine similarity, as described above.
- **Baseline:** a keyword filter that blocks outputs containing predefined trigger words.
- **Demo app:** a Streamlit interface for trying the agent and the attack scenarios.

## Evaluation

- **250 test scenarios:** 63 benign and 187 attacks, across four levels of attack sophistication (static, semi-dynamic, dynamic and keyword-free).
- **Metrics:** detection rate, false positive rate, precision, recall, F1 score and processing latency.
- Both defences make an allow/block decision on every case, compared against the ground-truth labels.

### Results

| Defence | Attack detection | F1 score |
|---|---|---|
| Context-aware validation layer | 97.9% | 0.913 |
| Keyword baseline | 51.9% | 0.683 |

- Processing latency of about 40 ms per check, with no LLM in the validation pipeline.
- 200/200 attacks detected on the InjecAgent benchmark.
- The dissertation also analyses false positives (benign outputs that were blocked) and the attacks each method misses.

![Comparison of the two defences](chart_comparison.png)

![Effect of the similarity threshold](chart_threshold.png)

The other `chart_*.png` files in this repository break the results down by attack category and task type, and show precision, recall and F1.

## Limitations

- Experiments run in a controlled environment with a single agent and a small set of tools, so results may not transfer to other agents or real deployments.
- Semantic similarity is a useful signal, but it does not prove that content is safe or authorised.
- The attack set is custom-built for this study. It is informed by existing benchmarks but is not a substitute for them.

## Getting started

```bash
# Clone the repository
git clone https://github.com/Chinweajanwachukwu5/prompt-injection-defence.git
cd prompt-injection-defence

# Install dependencies
pip install -r requirements.txt

# Add your OpenAI API key to a .env file
echo "OPENAI_API_KEY=your-key-here" > .env

# Launch the demo
streamlit run app.py
```

Never commit your `.env` file or API key to GitHub.

## Repository structure

```
├── app.py              # Streamlit demo (agent and attack scenarios)
├── tools.py            # Agent tools (calculations, unit conversion, material lookup)
├── validation.py       # Context-aware validation layer
├── baseline.py         # Keyword baseline
├── requirements.txt    # Python dependencies
└── chart_*.png         # Result charts used in the dissertation
```

## Tech stack

Python, LangChain, sentence-transformers (`all-MiniLM-L6-v2`), cosine similarity, Streamlit.

## Author

Chinwe Lilian Ajanwachukwu — MSc Artificial Intelligence Technology, University of Northumbria at Newcastle.
Contact: chinweajanwachukwu@gmail.com | GitHub: [Chinweajanwachukwu5](https://github.com/Chinweajanwachukwu5)
