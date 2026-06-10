# Snowflake Intelligence Agent Project Template

## Purpose
At Early Warning®, we don’t define prosperity by accumulation alone. We focus on connection, access, and forward motion—supporting how people and institutions participate safely and reliably in the financial system.

When money moves with trust, everyday life moves forward. People can pay rent, support loved ones, run businesses, and plan for what’s next. Financial institutions can operate responsibly, protect their customers, and make better informed decisions.

Our role is to help make that possible: turning complexity into confidence, and trust into progress people can feel in their everyday lives.

Connecting People, Financial Institutions, and Everyday Life
Our work centers on the connections that shape financial life — between people, businesses, and the financial institutions that serve them. With those connections, money can move in ways that support real needs, from opening an account to helping family or running a business.

Protecting the Financial System
As money moves, trust must move with it. Our work supports the systems behind everyday financial life, helping protect the accounts and transactions people rely on in moments that matter.

Advancing the Everyday Economy
By addressing complex challenges thoughtfully and at scale, we work to improve how people and institutions participate in the everyday economy. This approach to innovation helps progress feel practical, grounded, and connected to real life.

## Customer details
About Early Warning
For more than 35 years, our work has helped shape how money moves.
This timeline highlights key moments that reflect how our role has expanded to support connection, confidence, and participation across everyday financial life.

1990s–2005 | Laying the Foundation
Building shared trust through collaboration

Banks began collaborating with the goal of reducing deposit risk and strengthening fraud detection.
Early Warning® was established to help steward this effort on behalf of the banking industry.
Our early work centered on supporting fraud detection, deposit risk management, and safer account opening practices.

2006–2012 | Scaling Protection and Identity
Supporting trust as digital banking expanded
Early Warning® became wholly bank-owned, reinforcing its role within the financial institution ecosystem.
We expanded identity risk management and fraud detection capabilities to support increasing digital adoption.
Our solutions were designed to help financial institutions respond to growing transaction volumes and risk complexity.

2013–2018 | Powering Real-Time and Mobile Money Movement
Helping confidence keep pace as money moved faster
As banking experiences shifted to mobile, we supported financial institutions with scalable digital capabilities.
We introduced layered, multi-factor authentication to help reduce risk across increasingly real-time interactions.
We launched the Zelle® network to support fast, direct payments between people through their financial institutions.

2019–2024 | Strengthening Networks at Scale
Evolving reliability as participation grew
We enhanced the Zelle® network with additional experiences and capabilities.

In 2024, the Zelle® network helped American consumers and small businesses send over $1 trillion.
We continued to develop industry leading real-time real time data driven fraud risk management solutions.

2024–Present | Advancing the Everyday Economy
Designing for confidence in everyday moments

We introduced Paze® as an online checkout solution intended to reduce friction in digital commerce.
We continue to evolve how people and financial institutions connect and participate across everyday financial moments.
---

## Customer Configuration

**To create a new project, replace these variables throughout:**

| Variable | Description | Example (GoDaddy) |
|----------|-------------|-------------------|
| `{CUSTOMER_NAME}` | Customer name | Early Warning |
| `{CUSTOMER_NAME_UPPER}` | Uppercase for SQL objects | EWARNING |
| `{DATABASE_NAME}` | Main database name | EWARNING_DB |
| `{WAREHOUSE_NAME}` | Warehouse name | EWARNING_WH |
| `{AGENT_NAME}` | Agent identifier | EARLY_WARNING_AGENT |
| `{BUSINESS_DOMAIN}` | Customer's business focus | Financial Data Management and Payment Systems |
| `{WEB_PRESENCE}`  | Web Address | https://www.earlywarning.com/

---

## Project Instructions

```Build a complete Snowflake Intelligence architecture and implementation plan for Early Warning.

The proposed architecture is a modern, streaming-first Scalable ELT Pipeline designed for near real-time data availability, scalability, and maintainability.  All of the financial data will stream data into Snowflake and they have the desire to be able to ask questions of their data with Natural Language Queries.

(Note: All project images should be SVG graphics)
 This Project should encompass all aspects of the details identified on their website. The Agent Project Structure directories should be created in the root github repo directory.

## Agent Project Structure

```
/
├── README.md                           # Project overview and setup instructions
├── docs/
│   ├── AGENT_SETUP.md                 # Step-by-step agent configuration guide
│   ├── DEPLOYMENT_SUMMARY.md          # Current deployment status
│   ├── questions.md                   # 30+ complex test questions
│   └── images/
│       ├── architecture.svg           # System architecture diagram
│       ├── deployment_flow.svg        # Deployment workflow diagram
│       └── ml_models.svg              # ML pipeline visualization
├── notebooks/
│   └── 07_ml_models.ipynb      # ML model training (optional)
└── sql/
    ├── setup/
    │   ├── 01_database_and_schema.sql # Database, schemas, warehouse
    │   └── 02_create_tables.sql       # All table definitions
    ├── data/
    │   └── 03_generate_synthetic_data.sql # Test data generation
    ├── views/
    │   ├── 04_create_views.sql        # Analytical views
    │   └── 05_create_semantic_views.sql # Semantic views for Cortex Analyst
    ├── search/
    │   └── 06_create_cortex_search.sql # Cortex Search services
    ├── models/
    │   └── 08_ml_model_functions.sql  # ML prediction views and agent functions
    └── agent/
        └── 09_create_agent.sql # Agent creation script
```

---

## File Execution Order

**MUST be executed in this exact order:**

These are examples of what is required.  You may need to add more project defined project.  The documentation should have an SVG image showing the project flow.

1. `sql/setup/01_database_and_schema.sql`
2. `sql/setup/02_create_tables.sql`
3. `sql/data/03_generate_synthetic_data.sql`
4. `sql/views/04_create_views.sql`
5. `sql/views/05_create_semantic_views.sql`
6. `sql/search/06_create_cortex_search.sql`
7. `notebooks/07_ml_models.ipynb`
8. `sql/models/08_ml_model_functions.sql`
9. `sql/agent/09_create_agent.sql`

---

## Critical Syntax Reference

### Snowflake Agent YAML Specification (VERIFIED WORKING)

```yaml
CREATE OR REPLACE AGENT {AGENT_NAME}
  COMMENT = '{Customer} intelligence agent'
  PROFILE = '{"display_name": "{Customer} Assistant", "color": "blue"}'
  FROM SPECIFICATION
  $$
  models:
    orchestration: auto

  orchestration:
    budget:
      seconds: 360
      tokens: 32000

  instructions:
    response: "Response instructions..."
    orchestration: "Tool routing instructions..."
    system: "System role description..."
    sample_questions:
      - question: "Sample question?"
        answer: "How the agent should respond."

  tools:
    # Cortex Analyst (text-to-SQL)
    - tool_spec:
        type: "cortex_analyst_text_to_sql"
        name: "ToolName"
        description: "Description of what this tool does"

    # Cortex Search
    - tool_spec:
        type: "cortex_search"
        name: "SearchName"
        description: "Description of search capability"

    # Custom Function (generic)
    - tool_spec:
        type: "generic"
        name: "FunctionName"
        description: "Description of function output"

  tool_resources:
    # Cortex Analyst resource
    ToolName:
      semantic_view: "{DATABASE}.{SCHEMA}.{SEMANTIC_VIEW_NAME}"

    # Cortex Search resource
    SearchName:
      name: "{DATABASE}.{SCHEMA}.{SEARCH_SERVICE_NAME}"
      max_results: "10"
      title_column: "column_name"
      id_column: "id_column"

    # Custom Function resource
    FunctionName:
      type: "function"
      identifier: "{DATABASE}.{SCHEMA}.{FUNCTION_NAME}"
      execution_environment:
        type: "warehouse"
        warehouse: "{WAREHOUSE_NAME}"
  $$;
```

### SQL UDF Return Types (VERIFIED)

| Function Returns | Correct Return Type |
|------------------|---------------------|
| `ARRAY_AGG(...)` | `RETURNS ARRAY` |
| `OBJECT_CONSTRUCT(...)` | `RETURNS OBJECT` |
| Single scalar value | `RETURNS VARCHAR/NUMBER/etc` |

**DO NOT USE:**
- `RETURNS VARIANT` for `ARRAY_AGG` or `OBJECT_CONSTRUCT`
- `LANGUAGE SQL` clause in SQL UDFs

### SQL UDF Syntax (VERIFIED)

```sql
-- Correct syntax for scalar UDF returning ARRAY
CREATE OR REPLACE FUNCTION AGENT_GET_DATA()
RETURNS ARRAY
AS
$$
SELECT ARRAY_AGG(OBJECT_CONSTRUCT(
    'key1', COLUMN1,
    'key2', COLUMN2
)) FROM (SELECT * FROM TABLE LIMIT 50)
$$;

-- Correct syntax for scalar UDF returning OBJECT
CREATE OR REPLACE FUNCTION AGENT_GET_SUMMARY()
RETURNS OBJECT
AS
$$
SELECT OBJECT_CONSTRUCT(
    'metric1', (SELECT COUNT(*) FROM TABLE1),
    'metric2', (SELECT AVG(COLUMN) FROM TABLE2)
)
$$;
```

---

## Lessons Learned (CRITICAL)

### 1. ALWAYS VERIFY SNOWFLAKE SYNTAX BEFORE WRITING CODE

**What went wrong:** Multiple syntax errors because I guessed at syntax instead of verifying against Snowflake documentation.

**Correct approach:**
- Use `snowflake_product_docs` tool to look up syntax BEFORE writing any SQL
- Use `system_instructions` tool for Cortex Agent, Analyst, and other Snowflake products
- Reference working examples

**Specific errors made:**
- Used `RETURNS VARIANT` instead of `RETURNS ARRAY` for `ARRAY_AGG`
- Used `RETURNS VARIANT` instead of `RETURNS OBJECT` for `OBJECT_CONSTRUCT`
- Used `LANGUAGE SQL` clause which is invalid for SQL UDFs
- Used `type: "procedure"` instead of `type: "function"` for agent tools
- Used `search_service:` instead of `name:` for Cortex Search resources
- Used JSON format instead of YAML for agent specification

### 2. COMPLETE ALL FILES BEFORE STOPPING

**What went wrong:** Generated partial files and stopped without completing the project, leaving merge conflicts and incomplete code.

**Correct approach:**
- Review ALL files in the project at the start
- Create a TODO list for every file that needs to be created/modified
- Do not mark a task complete until the file is verified to compile/run
- Verify file completeness before moving to the next task

### 3. NEVER GUESS - ASK OR RESEARCH

**What went wrong:** Made assumptions about:
- Agent YAML syntax
- SQL UDF return types
- Function naming conventions
- Tool resource configuration

**Correct approach:**
- If unsure about syntax, use documentation tools first
- If documentation is unclear, ask the user for clarification
- Reference working examples from similar projects
- Test small pieces of code before combining them

### 4. ASK QUESTIONS WHEN UNCLEAR

**What went wrong:** Proceeded with assumptions instead of asking for clarification on requirements.

**Questions to ask upfront:**
- What business domain/industry is this for?
- What specific ML models or predictions are needed?
- What data sources exist or need to be created?
- What sample questions should the agent answer?
- Are there any existing working examples to reference?

### 5. VERIFY GIT MERGE CONFLICTS

**What went wrong:** Left merge conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in SQL files.

**Correct approach:**
- After any file operations, verify no merge conflicts exist
- Search for conflict markers before marking files complete
- Test SQL files compile before considering them done

---

## Component Templates

### Database Setup (01_database_and_schema.sql)

```sql
CREATE DATABASE IF NOT EXISTS {DATABASE_NAME};
USE DATABASE {DATABASE_NAME};

CREATE SCHEMA IF NOT EXISTS RAW;
CREATE SCHEMA IF NOT EXISTS ANALYTICS;

CREATE OR REPLACE WAREHOUSE {WAREHOUSE_NAME} WITH
    WAREHOUSE_SIZE = 'X-SMALL'
    AUTO_SUSPEND = 300
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE
    COMMENT = 'Warehouse for {CUSTOMER_NAME} Intelligence Agent';

USE WAREHOUSE {WAREHOUSE_NAME};
```

### Cortex Search Service

```sql
CREATE OR REPLACE CORTEX SEARCH SERVICE {SEARCH_SERVICE_NAME}
  ON {text_column}
  ATTRIBUTES {attr1}, {attr2}, {attr3}
  WAREHOUSE = {WAREHOUSE_NAME}
  TARGET_LAG = '1 hour'
  COMMENT = 'Description of search service'
AS
  SELECT
    {columns}
  FROM {TABLE};
```

### Semantic View

```sql
CREATE OR REPLACE SEMANTIC VIEW {SEMANTIC_VIEW_NAME}
  COMMENT = 'Semantic view description'
AS
  SELECT
    {table}.{column} AS {alias}
      WITH SYNONYMS ('{synonym1}', '{synonym2}')
      COMMENT = '{Column description}',
    ...
  FROM {database}.{schema}.{table}
  ...;
```

---

## Checklist for New Projects

### Before Starting
- [ ] Confirm customer name and business domain
- [ ] Identify data sources (existing tables or need synthetic data)
- [ ] Determine ML models needed (LTV, churn, risk, etc.)
- [ ] Collect sample questions the agent should answer
- [ ] Get working example project for reference

### During Development
- [ ] Verify ALL SQL syntax against Snowflake docs before writing
- [ ] Test each SQL file compiles before moving to next
- [ ] Check for merge conflicts after any file operations
- [ ] Complete TODO list for every component

### Before Delivery
- [ ] Run all SQL files in order (01-08)
- [ ] Test agent creation succeeds
- [ ] Verify agent responds to sample questions
- [ ] Update documentation with customer-specific details
- [ ] Remove any placeholder values

---

## Reference Links

- Snowflake Agent Docs: `snowflake_product_docs` → "Cortex Agent"
- SQL UDF Reference: `snowflake_product_docs` → "CREATE FUNCTION SQL"
- Cortex Search: `snowflake_product_docs` → "CREATE CORTEX SEARCH SERVICE"
- Semantic Views: `snowflake_product_docs` → "CREATE SEMANTIC VIEW"

---

## Version History

- **v1.0** - Initial template based on previous Intelligence Agent project
- **Created:** March 2026
- **Lessons Learned:** Documented from previous project issues

---

## DO NOT:
1. Guess at syntax - VERIFY FIRST
2. Use `RETURNS VARIANT` for `ARRAY_AGG` or `OBJECT_CONSTRUCT`
3. Use `LANGUAGE SQL` in SQL UDFs
4. Use JSON format for Agent specification (use YAML)
5. Leave merge conflicts in files
6. Mark tasks complete before verifying they work
7. Assume you know Snowflake syntax without checking
8. Use text based graphic

## DO:
0. Always creat at least 3 Semantic Views, 3 Cortex Searches and  3 ML Models to support every project
1. Use `snowflake_product_docs` before writing SQL
2. Use `system_instructions` for Cortex products
3. Reference working examples
4. Ask questions when requirements are unclear
5. Test each file compiles before moving on
6. Complete ALL files before stopping
7. Verify no merge conflicts exist
8. Always generate documentation
9. Always generate SVG images for the documentation.
10. Always use html for tables when generating documentation
11. Always generate all files and never placeholders
12. Always put this line of code at the top of all documentation files: <img src="Snowflake_Logo.svg" width="200">
13. NEVER use non-Latin1 characters in SVG files (e.g. bullets like U+2022, em-dashes, smart quotes, or ampersand entities). These cause "Failed to execute 'btoa' on 'Window': The string to be encoded contains characters outside of the Latin1 range." errors. Use only ASCII: slashes, commas, hyphens, and the word "and" instead of &amp;.
14. ALL SVG images MUST use white (#ffffff) backgrounds. Use light pastel tints for card fills and dark text colors for readability on white. Never use dark/navy backgrounds.
15. BEFORE marking any task complete, re-read the DO/DON'T rules in this file and verify EVERY numbered rule has been followed in EVERY generated file. Create an explicit checklist TODO item for each rule. Do not skip this step.
16. You are NOT in a hurry. CORRECTNESS IS ALWAYS MORE IMPORTANT THAN SPEED. Follow this mandatory workflow for EVERY file you generate:
    a. BEFORE writing any file: Re-read all DO/DON'T rules in this document
    b. AFTER writing each file: Validate it immediately (compile SQL with only_compile, check docs for logo/HTML tables/SVG rules)
    c. NEVER batch-create multiple files without validating each one before moving to the next
    d. AFTER all files are created: Do a FULL compliance audit - create a TODO checklist with every rule number and verify each one against every file
    e. If ANY rule is violated, fix it before reporting completion
    f. When in doubt about a requirement, ASK - do not assume or skip

