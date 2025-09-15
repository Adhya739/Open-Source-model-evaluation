# Research Plan: Evaluating Open Source AI Models for Student Competence Analysis in Python

## Approach to Identifying and Evaluating Models

The approach involves surveying open source AI models and frameworks specifically tailored for education, particularly those capable of analyzing Python code written by students. The focus is on models that can engage in deep reasoning about code semantics, generate meaningful prompts to assess conceptual understanding, detect gaps in reasoning or misconceptions, and encourage critical thinking without providing direct solutions. Sources include curated GitHub lists of education LLMs, recent research on education-specific language models like Merlyn Mind's open-source models, and AI code analysis tools such as Evidently for feedback generation. Evaluation criteria include interpretability, curriculum alignment, analytical depth, cost, ease of use, and privacy compliance.

## Validation and Testing

To test applicability, real or simulated student Python code samples will be input to the chosen model to evaluate the following: 1) the quality and pedagogical value of the prompts generated, 2) the model’s ability to identify common misconceptions or logical errors, and 3) the generation of feedback that encourages deeper learning without revealing answers. Expert educator review, supplemented by practical classroom feedback, will be considered to assess prompt quality and educational efficacy.

---

## Reasoning

- **What makes a model suitable?**  
  Ability to perform contextual code analysis, generate insight-focused prompts, detect conceptual gaps, and produce safe, student-understandable feedback aligned to curriculum standards.

- **How to test prompt meaningfulness?**  
  By inputting diverse student code samples and evaluating outputs against educator feedback on insightfulness, depth, and encouragement of critical reflection.

- **Trade-offs?**  
  Balancing accuracy (technical depth) with interpretability, safety (no direct answers), privacy, and operational cost; educational models prioritize pedagogical trust and alignment over raw accuracy.

- **Model choice and evaluation summary:**  
  Merlyn Mind’s education-focused open-source language models are selected due to their curriculum alignment, open availability, safety features, and classroom trial backing. Limitations include possible challenges with highly complex advanced Python constructs.

---

### References
- Merlyn Mind Education-Specific LLMs: https://www.merlyn.org/blog/first-ever-education-specific-language-models-open-door-to-trustworthy-generative-ai-for-teachers-and-students
- Awesome AI and LLM for Education on GitHub: https://github.com/GeminiLight/awesome-ai-llm4education
