# Projects

Separate repos for each project. Only reference links here.

## Project 1: AI Chatbot
- **Repo:** [ai-chatbot](https://github.com/jordisantamaria/ai-chatbot)
- **Stack:** Next.js + Vercel AI SDK + Claude API
- **Goal:** Chatbot with streaming, conversation history
- **Concepts:** Streaming, Messages API, conversation history

## Project 2: Document Q&A (RAG)
- **Repo:** [document-qa](https://github.com/jordisantamaria/document-qa)
- **Stack:** Next.js + Claude API + pgvector + OpenAI Embeddings
- **Goal:** Q&A app over PDF documents
- **Concepts:** RAG pipeline, chunking, embeddings, source citation

## Project 3: AI Agent
- **Repo:** [ai-agent-toolkit](https://github.com/jordisantamaria/ai-agent-toolkit)
- **Stack:** Next.js + Claude API (tool use) + PostgreSQL + external APIs
- **Goal:** Assistant that executes actions (search DB, call APIs, calculations)
- **Concepts:** Function calling, agent loop, human-in-the-loop

## Project 4: Invoice Extraction (請求書処理)
- **Repo:** [invoice-extractor](https://github.com/jordisantamaria/invoice-extractor)
- **Stack:** Next.js + Claude API (vision) + Zod (structured output)
- **Goal:** System that extracts data from invoices in any format (PDF, image, scanned) with automatic validation and human review
- **Concepts:** Vision API, structured output, mathematical validation, cascading (Haiku → Sonnet), human-in-the-loop with review UI
- **Demo:** 5-6 fake invoices in different formats, including one with an intentional error to demonstrate automatic detection
- **Impact in 商談:** "You feed it a PDF and the data comes out" — visual and immediate

## Project 5: Customer Support Bot (カスタマーサポート)
- **Repo:** [support-bot](https://github.com/jordisantamaria/support-bot)
- **Stack:** Next.js + Claude API + pgvector + OpenAI Embeddings + chat widget
- **Goal:** Embeddable support chatbot for the client's website, with company knowledge, source citation, and human escalation
- **Concepts:** RAG applied to support, embeddable chat widget, source citation, human escalation when it doesn't know, responses in Japanese
- **Difference from Project 2:** Production UX (widget, not internal app), focused on a concrete and sellable use case
- **Demo:** Fictional company website with a chat widget that answers questions about products/policies based on indexed documents

## Project 6: Email/Ticket Classifier (メール分類)
- **Repo:** [email-classifier](https://github.com/jordisantamaria/email-classifier)
- **Stack:** Next.js + Claude API (structured output) + Zod
- **Goal:** Emails come in → LLM classifies urgency, category, department → routes automatically
- **Concepts:** Structured output, classification, model routing (Haiku for classification, cheap)
- **Demo:** Dashboard with 10-15 example emails that get classified in real time
- **Fastest to build** — good effort/impact ratio

## Project 7: Meeting Summary (議事録作成)
- **Repo:** [meeting-summarizer](https://github.com/jordisantamaria/meeting-summarizer)
- **Stack:** Next.js + Claude API + Whisper API (audio transcription)
- **Goal:** Meeting audio/text → structured summary + action items + decisions + responsibility assignment
- **Concepts:** Long text processing, structured output, audio transcription (Whisper)
- **Relevance in Japan:** Culture of long meetings, detailed minutes (議事録) are mandatory in many companies
- **Demo:** Fictional meeting recording → automatic summary with action items
