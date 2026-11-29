# n8n Node Study Guide

The execution proof covers the Kita absence preview. The reference table also records the PDF RAG and AI agent chat workflows, with observed and expected behavior identified in each row.

## Workflow 3 · Kita absence preview

This practice workflow turns a synthetic Telegram-style absence message into a subject and body for review in n8n.

### Workflow configuration

1. **Manual Trigger** starts the test run.
2. **Sample Telegram Message** uses Edit Fields (Set) in **JSON Output** mode with the input below as its configuration.
3. **Build Absence Preview** uses Code with **JavaScript** and **Run Once for Each Item**. The displayed trace covers a single input item.

```javascript
const messageText = $input.item.json.message.text;

return {
  json: {
    subject: "Kita absence notice",
    body: `Test absence notice: ${messageText}`,
  },
};
```

### Execution trace

| Step | Observed result |
| --- | --- |
| Sample Telegram Message | The n8n output showed one item with `message.text` set to `Absence today`. |
| Build Absence Preview | The n8n output showed one item with a fixed subject and a body containing the input text. |

[Code node screenshot](https://chatgpt.com/library?file_id=libfile_c92b92ae14908191870ae3e49908c2bf&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) shows one input item, one output item, and the visible configuration. The Code node was re-executed in **Run Once for Each Item** mode and produced the expected preview.

### Observed input payload

```json
[
  {
    "message": {
      "text": "Absence today"
    }
  }
]
```

### Observed output record

```json
[
  {
    "subject": "Kita absence notice",
    "body": "Test absence notice: Absence today"
  }
]
```

### Node reference table

| Node | Parameters | Settings | What it does | JSON input | JSON output | Key transformations |
| --- | --- | --- | --- | --- | --- | --- |
| Manual Trigger | No mapping configured | Capture Settings tab | Starts a manual test run | Manual click | Capture trigger output | Starts the workflow |
| Edit Fields (Set) | Mode = JSON Output with the sample object above | Capture Settings tab | Creates a synthetic Telegram-style item | Trigger item | One item with `message.text` | Adds a nested message with a fixed text value |
| Code | Language = JavaScript, Mode = Run Once for Each Item, code above | Capture Settings tab | Builds an absence preview | One item with `message.text` | One item with `subject` and `body` | Moves the input text into `body` and adds a fixed `subject` |
| Form Trigger | Test URL selected; form title and description `Upload RAG PDF`; form field `File` of type File | Authentication = None (Parameters tab); remaining field options and Settings tab pending | Starts PDF ingestion on form submission | A browser form submission with a file | Observed: one item; JSON contains `File` metadata, `submittedAt`, and `formMode`; binary has property `File` | Exposes the submitted PDF as binary data under the form field name |
| Default Data Loader | Type of Data = Binary; Mode = Load All Input Data; Data Format = Automatically Detect by Mime Type; Text Splitting = Custom; no extra Options shown | Settings tab pending | Loads documents for the Pinecone Vector Store; delegates chunking to the connected text splitter | Observed: one item from On form submission with binary `File` (`application/pdf`) | No output observed; UI says the parent must run | Expected: reads the PDF content and supplies text chunks as document data to the parent node |
| Recursive Character Text Splitter | Chunk Size = 1000 characters; Chunk Overlap = 0; no extra Options shown | Settings tab pending | Supplies a custom splitter to Default Data Loader | Mapping pane shows the upstream binary `File`; at runtime, the loader is expected to pass extracted text to the splitter | No output observed; UI says the parent must run | Expected: splits extracted text into chunks targeting up to 1000 characters without configured overlap |
| Pinecone Vector Store (indexing) | Operation Mode = Insert Documents; Pinecone Index = `n8n` (From list); Embedding Batch Size = 200; no additional Options shown; Document and Embedding inputs required | Pinecone credential unconnected; Settings tab pending | Indexes document chunks and their embeddings for later retrieval | Observed main input: one item with binary `File`; expected sub-node inputs: loaded text chunks and an embedding model | No output observed | Expected: generates vectors from chunks using the connected embedding model and stores documents in the configured Pinecone index |
| Embeddings OpenAI | Model = `text-embedding-3-small`; Dimensions = 1024 | OpenAI credential selected; Settings tab pending | Provides the shared text embedding model for indexing and retrieval | Mapping pane shows the upstream binary `File`; runtime input is expected to be document chunk text or a search query | No output observed; expected a dense vector with 1024 components per text input | Maps text into the vector space shared by document chunks and queries |
| Pinecone Vector Store (`VectorDB`, retrieval) | Operation Mode = Retrieve Documents (As Tool for AI Agent); Description = `Ambil data dari vector database untuk knowledgebase`; Pinecone Index = `n8n` (From list); Limit = 20; Include Metadata = on; Rerank Results = on; Embedding and Reranker connections required | Pinecone credential unconnected; Settings tab pending | Provides the AI Agent with a document retrieval tool | No input observed; expected an Agent-supplied search query | No output observed; expected retrieved chunks with metadata, ranked by the attached reranker | Expected: embeds the query, retrieves candidates from the index, and reranks them |
| Reranker Cohere | Model = `rerank-v3.5`; Top N = 3 | Cohere credential unconnected; Settings tab pending | Reranks candidates returned by the Pinecone retrieval tool | No input observed; expected the search query and retrieved chunks | No output observed; expected up to three candidates in reranked order | Scores candidate relevance to the query and retains the highest-ranked results |
| AI Agent (PDF RAG) | Source for Prompt = Connected Chat Trigger Node; expression `{{ $json.chatInput }}`; Require Specific Output Format = off; System Message instructs the Agent to answer only from VectorDB and say it does not know when the information is absent | Settings tab pending | Orchestrates the chat model and can call VectorDB with access to Simple Memory | No runtime input observed; expected Chat Trigger item with `chatInput` | No output observed; expected a text answer with no specific output format enforced | Uses the user message to formulate a response with the connected model and retrieved evidence when available |
| Chat Trigger (PDF RAG) | Make Chat Publicly Available = off; no optional fields added | Settings tab pending | Starts the chat branch when a message arrives through the editor's chat interface | User message submitted in chat | No trigger output observed; `chatInput` expected from the Agent's mapping | Expected: turns the chat message into a workflow item for the AI Agent |
| OpenAI Chat Model (PDF RAG) | Model = `gpt-4.1` (From list); no additional Options shown | OpenAI credential selected; Settings tab pending | Supplies the language model used by the AI Agent | No input observed; expected messages and available tools from the Agent, with retrieved context on a later call when the tool is used | No output observed; expected a model message or tool call for the Agent | Uses the instructions and conversation context to generate a response or request a tool call |
| Simple Memory (PDF RAG) | Session ID = Connected Chat Trigger Node; session key `{{ $json.sessionId }}`; Context Window Length = 5 | Memory is local to the n8n instance; Settings tab not inspected | Supplies recent conversation history for the current session | No runtime input observed; expected a session ID and chat interactions | No output observed; expected context from up to five prior interactions | Uses the session key to associate history with the corresponding conversation |
| Chat Trigger (AI agent chat) | Manual chat entry documented by the template | Template-level inspection | Starts the chat on a user message | Chat message in the UI | Expected: a message item containing `chatInput` | Makes chat text available to the Agent |
| AI Agent (AI agent chat) | Template exposes a Google Search tool and attaches OpenAI Chat Model and Simple Memory | Template-level inspection | Coordinates the model, memory, and search tool | Expected: chat message and any session context | Expected: generated chat reply | Can issue a search query, then use the search results in its reply |
| OpenAI Chat Model (AI agent chat) | OpenAI Chat Model listed in the template; exact model unverified | OpenAI credential required for execution | Supplies the language model | Expected: Agent messages and available tools | Expected: model message or tool call | Generates text or requests a tool call |
| Simple Memory (AI agent chat) | Memory buffer listed in the template; session key and window size unverified | Template-level inspection | Supplies recent conversation context | Expected: session identifier and interactions | Expected: recent history associated with the session | Gives follow-up questions conversational context |
| HTTP Request Tool (AI agent chat, n8n 3.0 setup) | Google Search via SerpApi; Query Auth with parameter name `api_key` | SerpApi credential required for execution | Lets the Agent query external search results | Expected: search query from the Agent | Expected: search results returned by SerpApi | Sends an API request and supplies retrieved information to the Agent |

## Workflow 1 · PDF RAG

[Workflow canvas](https://chatgpt.com/library?file_id=libfile_5550ca0941308191bdb8391c485327d5&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n template](https://n8n.io/workflows/5734-build-a-pdf-based-rag-system-with-openai-pinecone-and-cohere-reranking/)

| Path | Entry point | Data flow |
| --- | --- | --- |
| PDF ingestion and indexing | On form submission | Default Data Loader reads the PDF. Recursive Character Text Splitter divides the text. Embeddings OpenAI turns the chunks into vectors. Pinecone Vector Store indexes them. |
| Question and answer | When chat message received | AI Agent can use VectorDB to retrieve relevant chunks. Reranker Cohere revises their ranking. OpenAI Chat Model generates the answer, and Simple Memory provides chat history. |

The Embeddings OpenAI node serves both indexing and retrieval. The canvas establishes the node topology. Only the Form Trigger has been tested so far.

### Form Trigger test

A test form submission produced one item. The Binary tab showed `File` with filename `CELEX_32024R1689_EN_TXT.pdf`, extension `pdf`, MIME type `application/pdf`, and displayed size 2.58 MB. This verifies receipt of the PDF at the trigger. PDF text extraction and indexing remain untested.

The JSON view of the same item showed the following metadata. The PDF itself was available in the Binary view.

```json
[
  {
    "File": {
      "filename": "CELEX_32024R1689_EN_TXT.pdf",
      "mimetype": "application/pdf",
      "size": 2583319
    },
    "submittedAt": "2026-11-29T20:28:57.995+01:00",
    "formMode": "test"
  }
]
```

### Default Data Loader inspection

[Parameters and input screenshot](https://chatgpt.com/library?file_id=libfile_3780ccb8b9c88191b215fa4321ada9bd&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.documentdefaultdataloader/)

### Recursive Character Text Splitter inspection

[Parameters screenshot](https://chatgpt.com/library?file_id=libfile_73b6c53fad208191b064707b037d3225&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.textsplitterrecursivecharactertextsplitter/)

### Pinecone Vector Store inspection

[Parameters and input screenshot](https://chatgpt.com/library?file_id=libfile_9011aaf28f0481918ad948cc41c3dd4b&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstorepinecone/)

### Embeddings OpenAI inspection

The configuration shows 1024 dimensions. The Pinecone index dimensions have yet to be checked. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_a571cf6c5338819194310a03ff241413&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c)

### VectorDB inspection

`VectorDB` and the indexing node are two instances of the Pinecone Vector Store node type. Both select `n8n`. The indexing instance inserts documents, and `VectorDB` retrieves documents when the Agent calls it. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_9d78e79cb6a88191b8328ec2d7bf6f9c&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstorepinecone/)

### Reranker Cohere inspection

Pinecone retrieves up to 20 candidates. Cohere is configured to retain up to three after reranking. Runtime results remain unobserved. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_7a99a07a6ca0819196772f54a3f5d241&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.rerankercohere/)

### AI Agent inspection

The configured system message is written in Indonesian. It asks the Agent to answer from VectorDB and to say it does not know when information is missing. Testing this behavior would require both an answerable and an unanswerable query, with the tool calls and final answers inspected. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_11f4adaf58888191b26c76afce7dc198&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/tools-agent/)

### Chat Trigger inspection

The chat is configured for the editor's manual chat interface. The output pane is empty, so the Agent's `chatInput` expression establishes the expected field mapping. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_d6eb0f3d84a48191b26e3d9fcc4cfae8&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n node documentation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.chattrigger/)

### OpenAI Chat Model inspection

The configured chat model is `gpt-4.1`. The parent AI Agent has yet to produce a test trace for this sub-node. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_bcd774ccb4908191a0336c0e8371f33b&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c)

### Simple Memory inspection

The configured session key is `{{ $json.sessionId }}` and the context window is five previous interactions. The node's local memory is scoped by session. The editor warns that workers in Queue Mode or Multi-Main deployments do not share this memory. [Parameters screenshot](https://chatgpt.com/library?file_id=libfile_21603a29b7b881919d6c63ade1c581e7&account_id=d983f93f-3386-41c5-a825-dc63f1069f7c) · [n8n Simple Memory documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.memorybufferwindow/)

## Workflow 2 · AI agent chat

The n8n Team template with the same title as the lab's Workflow 2 was used as the study reference. The public template documents the chat entry point, OpenAI model integration, memory buffer, and SerpApi search. For its n8n 3.0 setup, it specifies a search HTTP Request Tool authenticated with a Query Auth credential. The Agent can use web search for external information. In the PDF RAG workflow, the Agent instead has a VectorDB tool for the indexed PDF collection and a system message that directs it to use that evidence. [n8n AI agent chat template](https://n8n.io/workflows/1954-ai-agent-chat/)

## Evidence and coverage

- **Workflow 3:** The reference execution shows one input item and one matching output item. The node configuration, code, and JSON trace above are sufficient to reconstruct the demonstrated path.
- **Workflow 1:** The Form Trigger was executed with a real PDF upload. JSON metadata and binary file receipt were observed. The remaining active nodes were inspected through their configuration panels. Extraction, vector indexing, retrieval, and chat responses were not executed end to end.
- **Workflow 2:** The official public template was reviewed. Per-node editor screenshots, exact values beyond those published in the template, and execution traces were not captured.
- **Node coverage:** The study records 14 distinct node types. This counts the two Pinecone operations as one type and counts node types shared between the two chat workflows once. Some Settings tabs were not inspected.

## Findings

- The Kita preview can use a deterministic mapping because the input field and output structure are known. The execution proves that the text was transferred and formatted for the observed item.
- A single n8n item can carry JSON metadata and a binary file. The form trigger's output showed both under the field name `File`.
- Model instructions, retrieval quality, and conversation history affect different parts of a chat workflow. Before relying on PDF RAG, test an answerable question and one outside the document, then verify the retrieved passages and the final answer.
