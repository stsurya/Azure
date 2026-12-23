# Multimodal Models — AI-103 Study Notes

## What is a multimodal model?

A multimodal AI model can process more than one type of data (modality), such as text, images, audio or video. It can combine information from different modalities to understand a task and generate a response.

A unimodal model processes a single modality, such as text. A multimodal model might accept text and images but produce only text. It does not need to support every modality.

## Common capabilities

| Capability | Input | Output |
| --- | --- | --- |
| Visual question answering | Text + image | Text |
| Image generation | Text | Image |
| Speech recognition | Audio | Text |
| Text-to-speech | Text | Audio |
| Video understanding | Video (or supported frames) | Text |

These are examples of modality combinations, not capabilities guaranteed by every model.

## Practical DevOps examples

- Upload a Datadog screenshot and ask the model to explain a memory spike.
- Provide an Azure architecture diagram and ask it to explain the traffic flow.
- Combine an AKS error message with a portal screenshot to troubleshoot a deployment.
- Analyze a supported audio recording to summarize an incident discussion.

## Python example — text and image input

Use a Microsoft Foundry deployment that supports image input through the Responses API.

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["FOUNDRY_OPENAI_BASE_URL"],
    api_key=os.environ["FOUNDRY_API_KEY"],
)

response = client.responses.create(
    model=os.environ["FOUNDRY_DEPLOYMENT_NAME"],
    instructions="You are an Azure cloud architect. Explain visible details and state assumptions.",
    input=[
        {
            "role": "user",
            "content": [
                {
                    "type": "input_text",
                    "text": "Explain the traffic flow in this Azure architecture diagram."
                },
                {
                    "type": "input_image",
                    "image_url": "https://example.com/architecture.png"
                }
            ]
        }
    ]
)

print(response.output_text)
```

Replace the example URL with a valid image URL accessible to the service. Set the environment variables securely and never commit real API keys. This illustrative example has not been tested against a live deployment.

## How to choose a model in Microsoft Foundry

1. Open the Model Catalog and select a model.
2. Check supported input and output modalities separately.
3. Confirm that the deployment supports the required API and input format.
4. Test the model in the Playground or with Python.

Image understanding does not imply image generation support. Similarly, a reasoning model can also be multimodal: reasoning and modality support describe different capabilities.

## Limitations

- Images may be misinterpreted, particularly small text or complex diagrams.
- Supported formats, size limits and modalities vary by model.
- Multimodal inputs can increase token usage, latency and cost.
- Avoid sending confidential screenshots or sensitive data without authorization.
- Verify generated technical conclusions against actual logs and metrics.

## Quick revision

| Term | Meaning |
| --- | --- |
| Modality | A type of data, such as text or image |
| Unimodal | Processes one modality |
| Multimodal | Processes more than one modality |
| Vision capability | Understands images |
| Reasoning capability | Performs reasoning to solve problems |

## References

- [Microsoft Foundry](https://ai.azure.com/)
- [OpenAI Responses API reference](https://developers.openai.com/api/reference/resources/responses/methods/create)
