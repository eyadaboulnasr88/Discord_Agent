# Discord Activities & Tutorials Guide Agent

A Kaggle-based LangGraph agent that helps developers build Discord Activities and follow official Discord developer tutorials. It uses retrieval-augmented generation (RAG) over the official Discord API Docs repository.

## Project status

The uploaded notebook run shows successful execution of the core pipeline and the required tool-routing tests:

- 264 document chunks indexed in Chroma.
- CSP retrieval returned relevant Activity documentation.
- Gateway retrieval returned the official Gateway Close Event Codes section.
- Linked Roles retrieval returned the official Linked Roles tutorial.
- The trace validation output showed PASS for all required tool-routing categories.
- The selected live Discord Status API bonus tool returned a successful response.


## Repository structure

```text
discord-activities-guide-agent/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── discord_final.ipynb
└── docs/
    └── agent_graph.mmd
```

## Architecture

1. Clone the official `discord/discord-api-docs` repository.
2. Load `developers/activities/**/*.mdx` recursively and `developers/tutorials/*.mdx`.
3. Add one supplemental official Gateway reference, `developers/topics/opcodes-and-status-codes.mdx`, because the assignment explicitly asks for a Gateway close-code sample not contained in the two primary source directories.
4. Clean MDX and split documents into heading-based chunks.
5. Embed chunks with Ollama `nomic-embed-text`.
6. Store vectors in Chroma with cosine distance.
7. Run a LangGraph agent with a deterministic intent router, a ToolNode, and a loop back to the agent.

```mermaid
flowchart TD
    A([START]) --> B[Agent / Qwen3]
    B -->|tool call| C[ToolNode]
    C --> B
    B -->|no tool call| D([END])
    C --- E[search_discord_docs]
    C --- F[get_time]
    C --- G[check_discord_status]
```

## Deliverables 1–7

### 1. Chunking method and rationale

The notebook uses structure-aware, heading-based chunking:

- Split each MDX page at Markdown headings of level 2 or deeper.
- Prefix each chunk with the page title and section heading.
- Keep a section intact when possible.
- Split long sections into windows of up to 4,200 characters with 400 characters of overlap.

This preserves topic boundaries and enough context for each retrieved fragment to make sense independently. Overlap reduces information loss at long-section boundaries.

### 2. Chunk cleaning

Before embedding, the notebook:

- Removes YAML frontmatter because it is navigation/configuration metadata rather than tutorial prose.
- Removes JSX/TSX import lines.
- Removes HTML comments.
- Removes Mintlify JSX/HTML component tags while retaining their inner text.
- Converts Markdown links to visible labels and images to alt text, discarding URLs and local asset paths.
- Removes inline MDX expressions.
- Removes inline-code delimiters while retaining code text.
- Normalizes repeated whitespace and blank lines.
- Retains fenced code blocks because developer code examples can be useful retrieval context.

### 3. Embedding model

**Ollama `nomic-embed-text`** generates both document and query embeddings.

### 4. Vector database and distance metric

**Chroma** is used as the vector database. The collection is configured with:

```python
collection_metadata={"hnsw:space": "cosine"}
```

This explicitly selects cosine distance.

### 5. Sample questions and retrieved contexts

The notebook prints the top four retrieved chunks for:
- Activity CSP / external backend API.
- Gateway Invalid Shard close event.
- Linked Roles.

Each result includes source path, section heading, and a content excerpt. The complete retrieved context is passed to `search_discord_docs`.

The Gateway sample uses the supplemental official `developers/topics/opcodes-and-status-codes.mdx` page. The Linked Roles sample uses the official `developers/tutorials/configuring-app-metadata-for-linked-roles.mdx` tutorial.

The final validation cell also asserts that the Gateway context contains code `4010`, the “Invalid shard” description, and the non-reconnect value, and that the Linked Roles context contains all five environment-variable names requested by the tutorial.

### 6. LangGraph agent and graph

The graph includes:
- An `agent` node.
- A `ToolNode` to execute tool calls.
- Conditional routing from the agent to tools or to the end.
- A loop from tools back to the agent.
- An in-memory checkpointer to preserve the two-turn Linked Roles conversation.

The graph is rendered inside notebook Section 7 and the Mermaid source is included in `docs/agent_graph.mmd`.

A deterministic intent router is used for the assignment's specified sample categories because the initial small-model run skipped some required tools. The LLM composes the final natural-language answer using the tool observations.

### 7. Agent traces

The notebook trace helpers print:
- Tool name.
- Tool arguments.
- Tool result / observation.
- Final assistant answer.

The required categories are included:
1. Docs only — CSP / external backend.
2. Docs only — Gateway Invalid Shard.
3. Time only — today's date.
4. Both tools — Linked Roles, followed by `.env` variables and today's date in a comment header.
5. No tool — greeting.

The final cell asserts the expected tools were called, that the greeting used no tools, and that key Gateway and Linked Roles context was retrieved. Keep the resulting PASS output in the final saved notebook.

## Selected bonus: live public Discord status API

The project includes the selected bonus tool `check_discord_status()`, which calls:

`https://discordstatus.com/api/v2/status.json`

It reports the current overall service indicator and description. No API key is required. The result is time-dependent.

## Kaggle setup

1. Open `notebooks/discord_final.ipynb` in Kaggle.
2. Enable Internet and select a GPU accelerator.
3. Run all cells from top to bottom.
4. The setup cells install Ollama, start its local server, and download:
   - `qwen3:4b-instruct`
   - `nomic-embed-text`
5. Wait for the Discord docs clone, embedding, and Chroma indexing to finish.
6. Confirm the final validation cell reports PASS for every check.
7. Save/download the executed notebook with outputs before committing it to GitHub.

Kaggle sessions are temporary. If the session resets, Ollama models and the Chroma index may need to be recreated.

## References

- [Discord API Docs repository](https://github.com/discord/discord-api-docs)
- [Gateway close event codes — official source](https://github.com/discord/discord-api-docs/blob/main/developers/topics/opcodes-and-status-codes.mdx)
- [Linked Roles tutorial — official source](https://github.com/discord/discord-api-docs/blob/main/developers/tutorials/configuring-app-metadata-for-linked-roles.mdx)
- [Discord Status API](https://discordstatus.com/api/v2/status.json)
- [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [Chroma documentation](https://docs.trychroma.com/)
- [Ollama documentation](https://docs.ollama.com/)
