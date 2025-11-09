# AI Agent Instructions for Natural Language to SQL Lab

## Project Overview
This is an educational Jupyter notebook lab focused on experimenting with **natural language to SQL generation** using fine-tuned LLMs. The project compares different prompt engineering techniques with the SQLCoder-7B model (Mistral-based) for converting natural language questions into SQL queries.

## Key Architecture & Components

### Model & Infrastructure
- **Base Model**: `defog/sqlcoder-7b` (Mistral-based, fine-tuned for SQL generation)
- **Quantization**: 4-bit quantization using BitsAndBytesConfig for 16GB GPU compatibility
- **Environment**: Designed for Google Colab with GPU acceleration
- **Dependencies**: transformers, peft, accelerate, bitsandbytes

### Prompt Engineering Patterns
The notebook explores **three distinct prompting strategies**:

1. **Basic Prompt** (`sp_nl2sql`): Minimal instructions with schema injection
2. **OpenAI-Style Few-Shot** (`sp_nl2sql2`): Structured with clear rules and examples
3. **Sample-Style Prompt** (`sp_nl2sql3`): Separated samples section with explicit style mirroring

**Critical Pattern**: All prompts use ````sql3` code blocks and expect responses to be parsed via:
```python
SQL[0].split("```sql3")[-1].split("```")[0].split(";")[0].strip() + ";"
```

### Schema Structure
The experiments use a consistent schema pattern:
- `employees(id, name, department_id, salary, hire_date)`
- `departments(id, department_name)`
- Examples demonstrate JOINs, aggregations, and subqueries

## Development Workflow

### Running Experiments
1. **Setup Quantization Config**: Always configure BitsAndBytesConfig for memory efficiency
2. **Load Model**: Use `device_map='auto'` and the quantization config
3. **Set EOS Token**: Use ``` backticks as end-of-sequence token (`eos_token_id`)
4. **Generate with Constraints**: Use `num_beams=5, do_sample=False` for consistent outputs
5. **Clear Cache**: Call `torch.cuda.empty_cache()` after each generation

### Testing Patterns
- Test the same question across all three prompt styles
- Include both English and Spanish questions to test multilingual capabilities
- Parse outputs using the standardized SQL extraction pattern
- Compare SQL quality, format consistency, and hallucination rates

### Output Processing
```python
# Standard output extraction pattern used throughout
def extract_sql(response_text):
    return response_text.split("```sql3")[-1].split("```")[0].split(";")[0].strip() + ";"
```

## Project-Specific Conventions

### Prompt Template Structure
- Always include `### Instructions` section
- Use `### Schema` for database structure
- Include `### Samples` for few-shot examples
- End with `### Response` and the question placeholder: `{question}`
- Format code blocks as ````sql3` not just ```sql

### Model Generation Settings
```python
# Standard generation parameters
outputs = model.generate(
    input_ids=inputs["input_ids"],
    attention_mask=inputs["attention_mask"],
    num_return_sequences=1,
    eos_token_id=eos_token_id,
    pad_token_id=eos_token_id,
    max_new_tokens=400,
    do_sample=False,
    num_beams=5
)
```

### Evaluation Methodology
- **Accuracy**: Correctness of generated SQL
- **Hallucination**: Model inventing non-existent schema elements
- **Output Cleanliness**: Proper formatting and parsing
- **Multilingual Consistency**: Performance across languages

## Key Files
- `lab-natural-language-to-sql.ipynb`: Main experimental notebook with all prompting strategies
- `README.md`: Basic lab instructions and submission requirements

## Common Patterns to Follow
- Use structured prompts with clear sections and formatting
- Always provide explicit schema in prompt context
- Include diverse few-shot examples (filters, JOINs, aggregations, subqueries)
- Test with both English and non-English questions
- Implement consistent SQL output parsing
- Clear GPU cache between generations to prevent memory issues

## Lab Context
This is an IRONHACK Week 5 lab assignment. Students should experiment with different prompting approaches and submit a comparative analysis report documenting their findings about prompt engineering effectiveness for SQL generation tasks.