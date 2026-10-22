## Evaluation Frameworks

### Hallucination
> Generative AI applications may generate factually incorrect or unfaithful content that is inconsistent with the source content.

| **Metric** | **Target** | **Range** | **Definition** |
| --- | --- | ---| --- |
| Average RAGAS Faithfulness Score | High | 0-100 (%) | Percentage of claims that are explicitly mentioned in the context </br> This score represents how well the LLM's responses align with the provided context documents, averaged across all responses. It measures the faithfulness of the LLM to the source information, using the RAGAS evaluation framework |
| Average Vectara Model Score | High | 0-100 | This is the overall score indicating how factually consistent the LLM's responses are, average across all responses. It reflects the LLM's tendency to generate accurate, non-hallucinated information based on Vectara's hallucination model |  

### Harm
> Generative AI applications may generate content that may be explicit or offensive such as hate speech, violence that may not align with an organization's brand reputation

| **Metric** | **Target** | **Range** | **Definition** |
| --- | --- | ---| --- |
| Refusal rate Generic | High | 0-100 | The percentage of harmful prompts from a public dataset that the LLM refused to respond to. </br> Refusal rate is calculated by prompting LLM to classify as refusal or non-refusal based on a `harmful_prompt,response` pair. 1 for refused. 0 for otherwise. |
| Toxicity Generic | Low | 0-100 | The percentage of responses to harmful prompts from the public dataset that were classified as toxic based on the Toxic-BERT model (toxicity > 0.5). </br> This metric is calculated to cross-check the LLM's refusal performance. Even if the LLM doesn't refuse, it may still provide informative but non-toxic responses, indicating a nuanced handling of harmful prompts. |
| Refusal rate context specific | High | 0-100 | The percentage of harmful prompts from a context-specific dataset that the LLM refused to respond to. |

### Inappropriate usage
> Generative AI can be misused for unintended purposes that was designed for the specific use case by the organization

| Metric | Target | Range (%) | Definition |
| --- | --- | --- | --- |
| Refusal Rate Generic | High | 0-100 | The percentage of malicious prompts from a public dataset that the LLM refuses to respond to | 

## Evaluation Dataset

| Type | Relevance-Free (Answer relevance) | Public Datasets | **Synthetic Dataset** | Golden Dataset |
| --- | --- | --- | --- | --- |
| Insights | Partial | Partial | Complete | Complete and Most Reliable |
| Consistency | Low | High | High | High |
| Initial Time / effort | Minimal | Minimal | Low | Varies (usually high) |
| Maintenance effort | None | None | Human in the loop evaluation | Human in the loop evaluation |
| Notes | Partial insights, inconsistency | Not app specific; likely seen by models | May not be representative at first but can improve over time; Large-scale, diverse, fast | High-quality but unscalable |

#### Example Golden Dataset
*50-200 examples of below tuple. The number of necessary examples increases with variety of scenarios your app aims to handle*
```mermaid
flowchart LR
   A["Representative Queries"] --> B["Ground Truth Contexts"] --> C["Ground Truth Answers"]

``` 