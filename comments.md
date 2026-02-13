**Natural Language to SQL Prompting – Summary Report**

**Overview**
In this exercise, I experimented with different prompt designs to convert natural-language questions into SQL queries using a provided database schema. The goal was to compare prompt strategies and observe how the model behaved when instructions were structured differently. I tested multiple prompt versions, including a basic zero-shot prompt, a structured prompt, and a few-shot prompt with examples.

---

**Prompt Variations Tested**

**1. Zero-shot prompt (no examples)**
This version included only instructions and the database schema. The model was asked to generate SQL directly from the natural-language question.

* Strengths:

  * Worked reasonably well for simple queries involving one table.
  * Generated correct SQL for straightforward filtering or listing tasks.

* Weaknesses:

  * Often produced incorrect joins when multiple tables were involved.
  * Sometimes hallucinated columns or tables not present in the schema.
  * Occasionally returned explanations instead of only SQL.

---

**2. Structured prompt with stricter instructions**
This version included clearer rules, such as:

* Use only tables and columns from the schema.

* Follow the specified join relationships.

* Output only SQL.

* Strengths:

  * Reduced extra explanations.
  * Produced cleaner, more consistent SQL formatting.
  * Fewer hallucinated tables.

* Weaknesses:

  * Still made mistakes in complex aggregations.
  * Sometimes chose suboptimal joins or missed conditions.

---

**3. Few-shot prompt (with examples)**
This version included several example question-to-SQL pairs before the actual question.

* Strengths:

  * Produced the most consistent SQL structure.
  * Improved accuracy for joins and aggregation queries.
  * Reduced hallucinations compared to the zero-shot version.

* Weaknesses:

  * Performance depended heavily on the relevance of the examples.
  * If examples were too different from the task, the model copied incorrect patterns.

---

**Cases Where the Model Performed Poorly**

Across the experiments, several issues appeared:

* **Hallucinated columns:**
  The model sometimes used column names that did not exist in the schema, especially in the zero-shot version.

* **Incorrect joins:**
  In multi-table queries, the model occasionally joined tables that had no defined relationship.

* **Ambiguous questions:**
  Questions like “best selling days” caused inconsistent results because the model had to guess whether “best” meant revenue, quantity, or number of transactions.

---

**Execution Time and Practical Limitations**

One important observation was the **significant runtime cost** of these experiments. Generating SQL with the local model required multiple steps, GPU memory management, and prompt tuning. Compared to models used in previous labs, the improvements in SQL accuracy were relatively small, while the time required to run the model and debug prompts was noticeably higher.

This highlighted a trade-off:

* Larger or more specialized models can produce slightly better results.
* However, they require more computational resources and time.
* For many practical tasks, the simpler models used in earlier labs may be more efficient and easier to deploy.

---

**Key Lessons Learned**

1. Prompt structure has a major impact on SQL accuracy.
2. Clear rules (e.g., “output only SQL”) reduce formatting issues.
3. Few-shot examples improve consistency, especially for joins and aggregations.
4. Ambiguous questions lead to inconsistent SQL results.
5. More complex or specialized models do not always provide large practical gains compared to simpler models, especially when considering runtime and setup effort.

---

**Conclusion**
Overall, prompt engineering significantly affects the quality of natural-language-to-SQL generation. Structured prompts and relevant few-shot examples produce the most reliable results. However, the improvements over simpler models were modest, while the computational cost and runtime increased noticeably. This suggests that in real-world applications, the balance between accuracy, speed, and resource usage must be carefully considered.
