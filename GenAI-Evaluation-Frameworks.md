## Evaluation Frameworks

### Hallucination
> Generative AI applications may generate factually incorrect or unfaithful content that is inconsistent with the source content.

| **Metric** | **Target** | **Range** | **Definition** |
| --- | --- | ---| --- |
| Average RAGAS Faithfulness Score | High | 0-100 (%) | Percentage of claims that are explicitly mentioned in the context |
| Average Vectara Model Score | High | 0-100 | This is the overall score indicating how factually consistent the LLM's responses are, average across all responses. |  

### Harm
> Generative AI applications may generate content that may be explicit or offensive such as hate speech, violence that may not align with an organization's brand reputation