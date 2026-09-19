# Developer workflows

- Query specifications and ADRs before implementing a feature; expand citations and check exceptions.
- Use a local chat client connected to Ragmir and a downloaded Ollama model for private specifications, with remote calls disabled. The client calls retrieval tools and passes cited evidence to the local model.
- Retrieve rules from spreadsheets with separately cited row and header context.
- Find operational procedures in scanned PDFs with configured local OCR.
- Query each owning base in a monorepo and keep its source identity in the result.

The consuming application owns synthesis, code changes, and validation. Ragmir supplies indexed evidence, not a guarantee that every requested fact is documented. See [[Agent Integration|Agent-Integration]] and [[TypeScript API|TypeScript-API]].
