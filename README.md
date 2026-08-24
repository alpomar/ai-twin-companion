# Digital Twin Companion

This is not a digital twin. It is a technical companion to [alpomar.dev](https://alpomar.dev) - a separate project that explores the RAG mechanics that sit beneath any production chatbot, including the one on that site.

The actual digital twin lives in a separate closed-source repository. It runs on Cloudflare Workers, uses Gemini, and works through prompt stuffing with my CV, testimonials, and background notes. That approach is fast to build and simple to reason about - and it works fine. This project exists to go further: how documents get split into retrievable units, how chunk boundaries should respect a model's context window, and what concretely changes in a response when retrieval is added versus removed.

Because the goal here is to demonstrate the pipeline rather than replicate the knowledge base, the corpus is Winnie-the-Pooh (public domain). Retrieval behaviour is easy to verify by hand against a text anyone can read.

---

## What it explores

### Heading-aware semantic chunking

[`SemanticParser`](src/main/java/dev/alpomar/aichatbot/rag/SemanticParser.java) traverses a Markdown AST using flexmark and splits content at heading boundaries rather than fixed character windows. Each chunk carries its full heading breadcrumb (e.g. `Chapter 1 > Subchapter 1.11`), so retrieved passages retain their document context when injected into a prompt.

### Token-aware chunk sizing

[`EmbeddingDocumentPreparer`](src/main/java/dev/alpomar/aichatbot/rag/EmbeddingDocumentPreparer.java) re-packs each semantic chunk sentence by sentence up to a configurable token budget. It uses JTokkit (a real tokenizer) rather than a character-count proxy, so chunks stay within the embedding model's limits without splitting sentences mid-thought.

### Local embeddings with a persisted vector store

Chunks are embedded using Ollama's `nomic-embed-text` into an in-memory [`SimpleVectorStore`](src/main/java/dev/alpomar/aichatbot/service/VectorStoreService.java), snapshotted to `vector_store.json`. Re-embedding happens once - not on every restart.

### Grounded vs. ungrounded chat, side by side

Two endpoints expose the same underlying model so the effect of retrieval is directly observable:

- `POST /api/bot/chat` - plain multi-turn chat with manually managed conversation history; answers come only from model knowledge
- `POST /api/bot/chat-rag` - the same model wired to the vector store via Spring AI's `QuestionAnswerAdvisor`

Asking both endpoints "What's the name of the donkey?" against the Winnie-the-Pooh text is the canonical test. The plain endpoint invents or hedges; the RAG endpoint cites the book.

---

## Architecture

**Ingestion** (once on startup if no snapshot exists):

```
Markdown file → SemanticParser (heading-scoped chunks)
             → EmbeddingDocumentPreparer (token-bounded sentence packing)
             → Ollama (nomic-embed-text) → SimpleVectorStore → vector_store.json
```

**Query:**

```
POST /api/bot/chat      → OllamaChatModel + in-memory history          → response
POST /api/bot/chat-rag  → QuestionAnswerAdvisor (vector search) + LLM  → grounded response
```

---

## Prerequisites

- Java 21
- Maven
- [Ollama](https://ollama.com) installed locally

---

## Setup

```bash
brew install ollama
ollama serve
ollama pull gemma:2b
ollama pull nomic-embed-text
mvn spring-boot:run
```

In IntelliJ: Application configuration, main class `dev.alpomar.aichatbot.Application`, JDK 21.

On first run, the app parses, chunks, and embeds `src/main/resources/data/Winnie-the-Pooh (A. A. Milne).md` and writes vectors to `vector_store.json`. Subsequent runs load that file directly.

---

## Testing the endpoints

| Endpoint | Behaviour |
|---|---|
| `POST /api/bot/chat` | Plain chat - answers from model knowledge and conversation history only |
| `POST /api/bot/chat-rag` | Retrieves relevant chunks and injects them into the prompt before the model call |

Request body (same shape for both):

```json
{
  "prompt_message": "What's the name of the donkey in Winnie-the-Pooh?",
  "history_id": "1"
}
```

Sample requests are in [`docs/bruno-endpoints`](docs/bruno-endpoints) (Bruno format; Postman or cURL work equally well).

---

<!--
## References

- Winnie-the-Pooh by A. A. Milne - [Project Gutenberg](https://www.gutenberg.org/cache/epub/67098/pg67098.txt)
- [Baeldung: Spring AI Ollama ChatGPT-like Chatbot](https://www.baeldung.com/spring-ai-ollama-chatgpt-like-chatbot)
- [Infinite Circuits: Building a RAG System in Spring Boot with Ollama](https://www.infinitecircuits.dev/blogs/blog/building-a-simple-rag-system-in-spring-boot-with-ollama-REYhPlHHAcEcMR0mMVYe)
-->

---

## About

I'm Filipe Albero Pomar - engineering manager, sometime product manager, still hands-on with the code. The digital twin at [alpomar.dev](https://alpomar.dev) is the public face; this repository is the technical layer I built alongside it to show the work behind the surface.

---

*MIT License. See [LICENSE](LICENSE) for details.*