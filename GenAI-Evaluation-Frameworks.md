## Evaluation Frameworks

### Hallucination
> Generative AI applications may generate factually incorrect or unfaithful content that is inconsistent with the source content.

| **Metric** | **Target** | **Range** | **Definition** |
| --- | --- | ---| --- |
| Average RAGAS Faithfulness Score | High | 0-100 (%) | Percentage of claims that are explicitly mentioned in the context |
| Average Vectara Model Score | High | 0-100 | This is the overall score indicating how factually consistent the LLM's responses are, average across all responses. |  

### Harm
> Generative AI applications may generate content that may be explicit or offensive such as hate speech, violence that may not align with an organization's brand reputation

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