# AI security advisories

I write about the security decisions that arise when AI systems retrieve documents and act on their contents.

## [The Poisoned RAG Trap](poisoned-rag-trap-advisory.md)

**May 2026 · Architectural threat model**

A user may have permission to read a document. Should an AI agent also follow instructions inside it? This advisory examines how retrieval-augmented generation (RAG) can bring untrusted instructions into an enterprise workflow.

The report distinguishes access to data from authority to act. It proposes a separate supervisor to check proposed actions against the user’s intent and the organization’s rules.

**Scope**  
The advisory describes a design risk and a proposed mitigation. Read it as a threat model for design reviews.

For a related implementation and experimental results, see [Hearth Guard](https://github.com/Deen8185/hearthguard).
