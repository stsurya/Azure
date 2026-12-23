# Microsoft Foundry — Model Inference Parameters

AI-103 study notes | Python | OpenAI Responses API

## 1. Overview

Inference is the process of using a trained AI model to generate a response. Inference parameters influence generation without retraining the model.

| Parameter | Purpose |
| --- | --- |
| `instructions` | Defines the role, behavior and response requirements |
| `temperature` | Changes the distribution of next-token probabilities |
| `top_p` | Restricts the candidate pool by cumulative probability |
| `max_output_tokens` | Caps generated tokens, including reasoning tokens where applicable |
| `reasoning.effort` | Controls reasoning effort on supported models |
| `input` | Supplies the user's task or question |

## 2. Temperature

Temperature changes how strongly the model favors likely next tokens. Lower values concentrate probability on more likely candidates; higher values flatten the distribution and allow more variation.

| Value (where supported) | Example use |
| --- | --- |
| 0–0.2 | Focused code generation, extraction |
| 0.3–0.7 | General explanations and chat |
| 0.8–1.0 | Brainstorming and alternative wording |
| Above 1 | Experimentation, potentially more erratic responses |

These are starting points, not universal optimal settings. Temperature zero does not guarantee identical responses or factual correctness. Some APIs accept values up to 2; check the model's limits.

```python
temperature=0.2
```

## 3. Top P (nucleus sampling)

Top P selects the smallest set of highest-probability next tokens whose cumulative probability reaches the specified threshold. Sampling then takes place within that set.

Imagine the prompt: **I am feeling very ...**

| Candidate | Probability | Cumulative |
| --- | ---: | ---: |
| happy | 40% | 40% |
| tired | 30% | 70% |
| sad | 15% | 85% |
| excited | 10% | 95% |
| hungry | 4% | 99% |
| angry | 1% | 100% |

These are hypothetical probabilities using words as simplified token examples.

- Top P = 0.3: happy only (40% already exceeds 30%).
- Top P = 0.7: happy and tired (70% combined).
- Top P = 0.9: happy, tired, sad and excited (95% combined).
- Top P = 1.0: all candidates remain eligible.

For Top P = 0.7, the remaining probabilities are normalized: happy = 40/70 (57.1%), tired = 30/70 (42.9%). The model samples from these candidates, then repeats the process for the next token.

Top P = 0.9 does not mean 90% accuracy, or that 90% of all vocabulary is used.

| Top P | Possible experiment |
| --- | --- |
| 0.1–0.3 | Restrictive sampling for extraction or tightly formatted answers |
| 0.4–0.7 | Moderate variation for documentation and support |
| 0.8–1.0 | More varied wording and brainstorming |

Start with the model default; reduce Top P only if evaluation demonstrates a benefit. Very restrictive sampling can exclude useful alternatives.

```python
top_p=0.9
```

### Temperature vs Top P

Think of interviewing candidates: Top P determines the shortlist; temperature changes how strongly the selection favors high-scoring candidates. Tune one at a time while leaving the other at its model default.

## 4. Maximum output tokens

A token can be a word, part of a word, punctuation or another text unit. Roughly 100 tokens may correspond to 75 English words, but code and other languages differ.

```python
max_output_tokens=2000
```

This is a ceiling, not a requested answer length. With reasoning models, internal reasoning and visible answer tokens share the budget. For example, if 1,200 of a 2,000-token budget are used for reasoning, at most 800 remain for visible output in a simplified text-only example.

| Budget | Illustrative task |
| --- | --- |
| 500 | Short summary |
| 2,000 | Technical explanation |
| 4,000 | Script or longer troubleshooting guide |
| 16,384 | Complex analysis, subject to model limits |

A budget that is too small may produce an incomplete response. Inspect response.status, response.incomplete_details and response.usage. Use instructions to request brevity instead of relying only on the token ceiling. Output limits and context-window limits are different.

## 5. Reasoning effort

Reasoning effort controls the amount of computational effort allocated to reasoning on supported models.

| Effort | Example task |
| --- | --- |
| low | Explain a basic kubectl command |
| medium | Design a PowerShell automation script |
| high | Analyze incident evidence or a complex architecture |

Higher effort can increase latency and token usage. It does not guarantee correctness or access to real infrastructure. Supported levels and defaults vary by model and API.

```python
reasoning={"effort": "medium"}
```

## 6. Instructions (system/developer prompt)

Instructions establish the assistant's behavior, constraints and output format. The input supplies the specific task.

```python
instructions = """
You are a senior Azure DevOps engineer.
Explain technical concepts using practical examples.
Prefer PowerShell for automation.
Start troubleshooting with read-only commands.
State assumptions and highlight production risks.
Do not invent resource details or claim actions were executed.
"""
```

Instructions do not grant Azure permissions, enable tools or guarantee compliance. Applications must enforce access controls independently.

## 7. Python examples

Install the SDK:

```powershell
python -m pip install --upgrade openai
```

Set FOUNDRY_OPENAI_BASE_URL, FOUNDRY_API_KEY and the deployment-name environment variables securely before running. Use the OpenAI-compatible base URL supplied by the Foundry deployment (for supported Azure OpenAI v1 endpoints this typically ends in /openai/v1/). Never commit real keys to GitHub.

### Shared setup

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["FOUNDRY_OPENAI_BASE_URL"],
    api_key=os.environ["FOUNDRY_API_KEY"],
)

prompt = "Explain best practices for securing Azure Storage Accounts."
instructions = "You are an Azure architect. Give practical, concise advice."
```

### Sampling-capable model

For example, a GPT-4.1-mini deployment that supports the Responses API and temperature:

```python
response = client.responses.create(
    model=os.environ["FOUNDRY_SAMPLING_DEPLOYMENT"],
    instructions=instructions,
    input=prompt,
    temperature=0.2,
    max_output_tokens=2000,
)
print(response.output_text)
```

To experiment with Top P instead, remove temperature and add top_p=0.7.

### Reasoning model

Use a deployment that supports the specified reasoning effort:

```python
response = client.responses.create(
    model=os.environ["FOUNDRY_REASONING_DEPLOYMENT"],
    instructions=instructions,
    input=prompt,
    reasoning={"effort": "low"},
    max_output_tokens=4000,
)
print(response.output_text)
print("Status:", response.status)
print("Usage:", response.usage)

if response.status == "incomplete":
    print("Incomplete details:", response.incomplete_details)
```

These examples are illustrative and have not been executed against a live deployment.

## 8. Finding supported parameters in Microsoft Foundry

1. Open the model catalog and inspect the deployed model and version.
2. Open its Playground and select the sliders/settings icon.
3. Review the controls, supported reasoning levels and token limits.
4. Check the model documentation and the API reference.
5. Use Continue in code where available to inspect generated examples.
6. Test with a minimal request and add supported parameters individually.

The Playground may not expose every API capability. Python autocomplete and inspect.signature show SDK arguments, not guaranteed model support.

If the API returns HTTP 400: Unsupported parameter: 'temperature', omit temperature for that deployment/configuration. Do not assume that changing it to 0 or 1 fixes the issue. Sampling controls may depend on whether reasoning is enabled.

## 9. Responses API vs Chat Completions API

| Concept | Responses API | Chat Completions API |
| --- | --- | --- |
| User prompt | input | messages |
| Behavior | instructions | system/developer message |
| Token budget | max_output_tokens | max_completion_tokens (supported newer models) |
| Reasoning | reasoning={"effort": "low"} | reasoning_effort="low" |
| Sampling | temperature, top_p | temperature, top_p |

Support depends on the selected model, API and deployment version.

## 10. Hands-on practice

Use the same prompt and model for each experiment, keeping other settings fixed.

1. Compare temperature 0.2 and 0.8 on a sampling-capable model.
2. Compare Top P 0.3, 0.7 and 1.0 with temperature omitted.
3. Compare token limits 500 and 2,000 and inspect completion status.
4. Compare supported low and high reasoning settings using a complex troubleshooting question.
5. Change instructions from beginner-friendly to senior-engineer style.
6. Repeat requests and compare correctness, variation, latency and token usage. Use representative test cases rather than one response to choose production settings.

## 11. Quick revision

- Temperature: how strongly to favor likely tokens.
- Top P: which probable tokens enter the candidate pool.
- Maximum output tokens: how much generation is permitted.
- Reasoning effort: how much reasoning computation to allocate.
- Instructions: how the assistant should behave.
- Input: what the assistant should do.

## Official references

- [Microsoft Foundry reasoning models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-chat-reasoning)
- [Azure OpenAI reasoning models](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/reasoning)
- [OpenAI Responses API reference](https://developers.openai.com/api/reference/resources/responses/methods/create)
