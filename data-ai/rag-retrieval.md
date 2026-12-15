# RAG and Retrieval

### Retrieval-augmented generation (RAG)
**Meaning:** A pattern where a model first retrieves relevant documents from a corpus and then generates an answer grounded in that retrieved context. It lets a model answer from private or current knowledge without retraining.
**Usage:** "We use RAG over the support docs so answers cite the manual instead of the model's memory."
**Related:** Embedding, Vector database, Grounding

### Embedding model
**Meaning:** A model that maps text, images or other input into a dense vector so semantically similar items land near each other. It is the workhorse of semantic search and retrieval.
**Usage:** "Switch to a larger embedding model and recall@10 went up four points."
**Related:** Embedding, Vector database, Semantic search

### Embedding dimension
**Meaning:** The length of the vector an embedding model produces, such as 384, 768 or 1536. Higher dimensions can capture more nuance but cost storage, bandwidth and search time.
**Usage:** "Our index is 300M vectors at 768 dimensions, so memory is the real constraint."
**Related:** Embedding model, Vector database, ANN index

### Embedding normalization
**Meaning:** Rescaling each embedding vector to unit length so similarity becomes a simple dot product. Many embedding models assume normalized output for cosine similarity.
**Usage:** "Normalize embeddings before indexing or the dot product is just length in disguise."
**Related:** Cosine similarity, Embedding model, Vector database

### Cosine similarity
**Meaning:** The cosine of the angle between two vectors, a measure of directional closeness independent of magnitude. It is the default ranking score for embedding search.
**Usage:** "Rank by cosine similarity and take the top 8 chunks."
**Related:** Dot product, Embedding normalization, Semantic search

### Dot product (inner product)
**Meaning:** The sum of element-wise products of two vectors, used as a similarity score. With normalized vectors it is identical to cosine similarity.
**Usage:** "Use maximum inner product search so we can skip the normalization step."
**Related:** Cosine similarity, ANN index, Embedding

### Vector database
**Meaning:** A database purpose-built to store vectors and find near neighbors fast, with metadata filtering and persistence. Examples include dedicated vector stores and vector extensions of general databases.
**Usage:** "Push the embeddings into the vector database with document id and section as metadata."
**Related:** Vector index, ANN index, Metadata filter

### Vector index (ANN index)
**Meaning:** A data structure, such as HNSW or IVF, that finds approximate nearest neighbors far faster than brute force. It trades a small amount of recall for speed at large scale.
**Usage:** "HNSW beats IVF on recall for our index size, so we use that."
**Related:** HNSW, IVF index, Recall

### HNSW (hierarchical navigable small world)
**Meaning:** A graph-based approximate nearest neighbor index that navigates layered graphs to find close vectors quickly. It usually gives the best recall per millisecond for in-memory search.
**Usage:** "Tune the HNSW ef parameter up for search time and down for latency."
**Related:** Vector index, ANN index, IVF index

### IVF index (inverted file index)
**Meaning:** An index that partitions vectors into clusters and only searches the nearest clusters for a query. It scales to very large indexes with less memory than a full graph.
**Usage:** "At a billion vectors, IVF with product quantization was the only index that fit."
**Related:** Vector index, Product quantization, HNSW

### Product quantization (PQ)
**Meaning:** A compression technique that splits a vector into sub-vectors and codes each against a small codebook. It drastically cuts memory at some cost to ranking precision.
**Usage:** "PQ compressed the index 32x, and recall@10 only dropped two points."
**Related:** IVF index, Quantization, Vector index

### Chunking
**Meaning:** Splitting documents into smaller pieces so each can be embedded and retrieved independently. Chunk size controls the tradeoff between focused retrieval and complete context.
**Usage:** "Chunk on headings first, then split long sections to 512 tokens."
**Related:** Chunk, Recursive chunking, Semantic chunking

### Chunk
**Meaning:** A single retrievable unit of text, usually a paragraph or a fixed token span, with its source metadata attached. The chunk is what gets embedded and later pasted into the prompt.
**Usage:** "Each chunk carries its heading path so the answer can cite the section."
**Related:** Chunking, Metadata, Context window

### Recursive chunking
**Meaning:** Splitting text hierarchically (paragraphs, then sentences, then words) until pieces fit a target size with overlap. It respects document structure better than fixed-length splitting.
**Usage:** "Recursive chunking kept code blocks intact better than a plain 512-token splitter."
**Related:** Chunking, Semantic chunking, Fixed-size chunking

### Fixed-size chunking
**Meaning:** Cutting text into slices of a fixed number of tokens or characters, optionally with overlap. It is simple and predictable but happily splits mid-sentence or mid-table.
**Usage:** "Fixed-size chunking is fine for logs; use structure-aware splitting for manuals."
**Related:** Chunking, Recursive chunking, Overlap

### Overlap (chunk overlap)
**Meaning:** Repeating the end of one chunk at the start of the next so boundary-spanning facts appear whole in at least one chunk. Too much overlap inflates the index.
**Usage:** "Set overlap to 10% of chunk size so cross-boundary sentences stay retrievable."
**Related:** Chunking, Chunk, Retrieval

### Semantic chunking
**Meaning:** Splitting documents at points where meaning shifts, detected by embedding distance between adjacent sentences. It keeps chunks topically coherent at higher indexing cost.
**Usage:** "Semantic chunking helped on meeting transcripts where paragraph breaks are garbage."
**Related:** Chunking, Embedding, Recursive chunking

### Parent-child chunking (small-to-big)
**Meaning:** Embedding small chunks for precise matching but retrieving the larger parent section to give the model. It combines pinpoint search with fuller context.
**Usage:** "Match on the 200-token child and feed the 2k-token parent to the model."
**Related:** Chunking, Retrieval, Context window

### Late chunking
**Meaning:** Embedding chunks only after contextualizing them with the whole document, such as by a long-context embedding model. It reduces ambiguity from pronouns and fragments.
**Usage:** "Late chunking fixed matches that depended on 'this section' references."
**Related:** Chunking, Contextual embedding, Embedding model

### Contextual retrieval (contextual chunk)
**Meaning:** Prepending a short generated description of a chunk's place in its document before embedding. It makes isolated chunks searchable by their document-level topic.
**Usage:** "Contextual retrieval prepended the heading path and lifted recall by five points."
**Related:** Late chunking, Chunking, Metadata

### Retrieval (search)
**Meaning:** The stage that finds candidate chunks relevant to a query, by vector similarity, keyword matching or both. Retrieval quality caps RAG answer quality.
**Usage:** "If retrieval misses the chunk, no prompt will save the answer."
**Related:** Reranking, Hybrid search, Recall@k

### Recall@k (retrieval recall)
**Meaning:** The fraction of relevant items that appear in the top-k retrieved results. It measures the retriever alone, independent of the generator.
**Usage:** "Recall@10 is 0.88: the missing 12% is where the bad answers come from."
**Related:** Precision@k, Retrieval, Reranking

### Precision@k (retrieval precision)
**Meaning:** The fraction of the top-k retrieved items that are actually relevant. High precision matters when retrieved text is pasted into a limited context window.
**Usage:** "Precision@5 dropped after we raised k, so we rerank harder."
**Related:** Recall@k, Reranking, Retrieval

### Reranking
**Meaning:** A second-stage scoring pass that reorders retrieved candidates with a more accurate but slower model, usually a cross-encoder. It improves the top of the list where the prompt budget goes.
**Usage:** "Retrieve 50 with vectors, then rerank to the best 8 with the cross-encoder."
**Related:** Cross-encoder, Bi-encoder, MRR

### Cross-encoder
**Meaning:** A model that takes a query-document pair together and scores their relevance jointly, unlike separate embeddings. It is slower but far more precise for reranking.
**Usage:** "The cross-encoder rerank halved the irrelevant chunks in the prompt."
**Related:** Bi-encoder, Reranking, Relevance score

### Bi-encoder
**Meaning:** An embedding model that encodes query and document independently into vectors for fast precomputation and search. It is the first stage of most retrieval pipelines.
**Usage:** "Bi-encoders pre-embed the corpus once; cross-encoders cannot pre-embed anything."
**Related:** Cross-encoder, Embedding model, Vector database

### Hybrid search
**Meaning:** Combining keyword search such as BM25 with vector search and fusing the results. It catches both exact terminology and paraphrases that either method alone misses.
**Usage:** "Hybrid search fixed the misses on error codes that embeddings treated as noise."
**Related:** BM25, Reciprocal rank fusion, Vector search

### BM25
**Meaning:** The classic probabilistic keyword ranking function behind most full-text search. It rewards terms that are frequent in a document but rare across the corpus.
**Usage:** "BM25 nails exact product codes that a pure embedding search smears away."
**Related:** Hybrid search, Keyword search, TF-IDF

### Keyword search (full-text search)
**Meaning:** Matching query terms literally against an inverted index of document terms. It is exact, explainable and poor at synonyms and paraphrase.
**Usage:** "For SKU lookups, plain keyword search beats embeddings every time."
**Related:** BM25, Hybrid search, Sparse retrieval

### Sparse retrieval
**Meaning:** Retrieval based on sparse high-dimensional representations, such as TF-IDF or learned sparse vectors. It excels at exact token matching.
**Usage:** "Sparse retrieval won on legal citations where the exact clause number matters."
**Related:** Dense retrieval, Hybrid search, BM25

### Dense retrieval
**Meaning:** Retrieval based on dense embedding vectors that capture meaning beyond surface tokens. It finds paraphrases and related concepts that keyword search misses.
**Usage:** "Dense retrieval finds 'reset password' under the heading 'account recovery'."
**Related:** Sparse retrieval, Embedding model, Semantic search

### Reciprocal rank fusion (RRF)
**Meaning:** A rank fusion method that merges multiple ranked lists by summing a function of each item's rank. It combines keyword and vector results without score normalization headaches.
**Usage:** "Fuse the BM25 and vector lists with reciprocal rank fusion and keep the top 20."
**Related:** Hybrid search, Reranking, Retrieval

### Metadata filter (pre-filtering)
**Meaning:** Restricting search to items whose metadata matches conditions, such as tenant, date or document type. It must run before or during vector search to be correct.
**Usage:** "Filter by tenant id before the ANN search or results leak across customers."
**Related:** Vector database, Metadata, Multi-tenancy

### Metadata
**Meaning:** Structured facts about a chunk (source, author, date, permissions, URL) stored beside the vector. Retrieval correctness and citations depend on it.
**Usage:** "Carry the source URL and updated-at in metadata so answers can cite and expire."
**Related:** Chunk, Metadata filter, Provenance

### Query rewriting
**Meaning:** Transforming a user question into a better retrieval query, for example by expanding acronyms or decomposing it into sub-questions. It improves recall when users phrase things unlike the documents.
**Usage:** "Query rewriting expanded the acronym and suddenly retrieval matched."
**Related:** Query expansion, HyDE, Multi-query retrieval

### Query expansion
**Meaning:** Adding synonyms, related terms or a hypothetical answer to enrich the search query. It helps when vocabulary mismatch limits retrieval.
**Usage:** "Expand the query with synonyms from the glossary before searching."
**Related:** Query rewriting, HyDE, Hybrid search

### HyDE (hypothetical document embeddings)
**Meaning:** A retrieval trick that asks a model to draft a hypothetical answer, then embeds that draft to search. The draft is closer in style to the target documents, improving matches.
**Usage:** "HyDE lifted recall on questions phrased nothing like the manuals."
**Related:** Query expansion, Query rewriting, Embedding model

### Multi-query retrieval
**Meaning:** Issuing several paraphrases of a question to the retriever and merging the results. It raises recall at the cost of more searches and more noise.
**Usage:** "Multi-query retrieval with three paraphrases recovered the missed chunk."
**Related:** Query rewriting, Recall@k, Hybrid search

### Context window (retrieval budget)
**Meaning:** The total token space available for retrieved chunks alongside the question and instructions. Retrieval design must fit into this budget.
**Usage:** "The context window fits eight chunks, so retrieval precision at 8 is what matters."
**Related:** Chunking, Reranking, Prompt

### Grounding
**Meaning:** An answer whose claims are supported by the retrieved sources, ideally with citations to them. Ungrounded answers are indistinguishable from hallucinations.
**Usage:** "Require citations so every claim in the answer is grounded in a chunk."
**Related:** Citation, Hallucination, Faithfulness

### Faithfulness (source consistency)
**Meaning:** The degree to which a generated answer is supported by its retrieved context rather than invented. It is measured with entailment-style checkers or human review.
**Usage:** "Faithfulness is 0.93; the other 7% is where the model embellishes."
**Related:** Grounding, Hallucination, Answer relevancy

### Answer relevancy
**Meaning:** How well a generated answer addresses the actual question, ignoring whether it is factually supported. A relevant answer can still be unfaithful and vice versa.
**Usage:** "Answer relevancy is high but faithfulness tanks on the long-context cases."
**Related:** Faithfulness, Context recall, Evaluation

### Context recall
**Meaning:** The share of necessary information that retrieval actually supplied for a question. Low context recall means the retriever, not the generator, is at fault.
**Usage:** "Context recall is 0.81, so most failures start in retrieval."
**Related:** Answer relevancy, Faithfulness, Recall@k

### Citation (attribution)
**Meaning:** A pointer from a claim in the answer to the source chunk it came from. It makes RAG output auditable and is a user-facing trust feature.
**Usage:** "Force a citation per paragraph and reject answers without support."
**Related:** Grounding, Provenance, Faithfulness

### Hallucination
**Meaning:** Fluent output that is not supported by input facts or the real world. In RAG it means the model invents content beyond or against the retrieved text.
**Usage:** "The model cited a price that was not in any chunk: a clean hallucination."
**Related:** Grounding, Faithfulness, Confabulation

### Confabulation
**Meaning:** A confidently stated falsehood produced as if it were knowledge. It is the user-visible form of hallucination.
**Usage:** "A confabulated API endpoint in the sample code wasted a day of debugging."
**Related:** Hallucination, Grounding, Evaluation

### Semantic search
**Meaning:** Search that matches by meaning using embeddings rather than exact keywords. It powers most modern document retrieval.
**Usage:** "Semantic search handles the 'how do I undo' query against a doc titled 'revert a commit'."
**Related:** Dense retrieval, Embedding model, Keyword search

### Semantic caching
**Meaning:** Caching answers and reusing them for semantically similar queries, matched by embedding distance rather than exact string. It reduces cost and latency, with a freshness risk.
**Usage:** "Semantic caching caught paraphrases of the same FAQ at a 0.95 threshold."
**Related:** Prompt caching, Cache invalidation, Serving

### Cache invalidation (index refresh)
**Meaning:** Updating or rebuilding the index and cache entries when source documents change, so stale content is not retrieved. Slow invalidation is a top source of wrong answers.
**Usage:** "The stale index kept serving last quarter's policy: fix the invalidation job."
**Related:** Semantic caching, Incremental indexing, Data pipeline

### Incremental indexing
**Meaning:** Adding, updating or deleting only changed documents in the index instead of rebuilding everything. It keeps large corpora fresh without full re-embedding.
**Usage:** "Incremental indexing processes the 2% changed docs hourly."
**Related:** Cache invalidation, Embedding pipeline, Change data capture

### Embedding pipeline
**Meaning:** The job that reads documents, chunks them, embeds them and writes vectors plus metadata. It is where corpus quality is won or lost.
**Usage:** "The embedding pipeline failed silently on empty docs and the index went stale."
**Related:** Chunking, Incremental indexing, ETL

### Document parser (extraction)
**Meaning:** The component that turns PDFs, HTML and office files into clean text for chunking. Garbage extraction produces garbage chunks no retriever can save.
**Usage:** "A better PDF parser fixed more RAG failures than any model swap."
**Related:** Chunking, Data ingestion, OCR

### OCR (optical character recognition)
**Meaning:** Converting scanned images and PDFs into text so they can be indexed and searched. Errors in OCR propagate directly into retrieval quality.
**Usage:** "OCR the scanned contracts first, or the chunker sees nothing."
**Related:** Document parser, Embedding pipeline, Data ingestion

### Long-context stuffing
**Meaning:** Pasting very large amounts of text into a long prompt and hoping the model uses it, instead of retrieving. It is simple but degrades with length and costs more per call.
**Usage:** "Long-context stuffing worked at 20 pages and fell apart at 200."
**Related:** Context window, Retrieval, Lost in the middle

### Lost in the middle
**Meaning:** The tendency of models to use information at the start and end of a long context better than information in the middle. It penalizes stuffing many chunks unsorted.
**Usage:** "The right chunk sat in the middle and got ignored: reorder by score."
**Related:** Long-context stuffing, Context window, Reranking

### Agentic RAG
**Meaning:** Retrieval systems where an agent decides what to search, iterates, and can issue follow-up queries based on intermediate results. It is more flexible but slower and costlier than one-shot RAG.
**Usage:** "Agentic RAG reformulated the query twice because the first pass returned the wrong manual."
**Related:** Agent, Query rewriting, Iterative retrieval

### Iterative retrieval
**Meaning:** Repeated rounds of retrieve-then-reason, where each round's findings shape the next query. It handles multi-hop questions that one search cannot answer.
**Usage:** "Iterative retrieval followed the citation chain to the second document."
**Related:** Agentic RAG, Multi-hop question, Agent loop

### Multi-hop question
**Meaning:** A question requiring evidence from several documents combined, where each fact depends on the previous. It needs chained or iterative retrieval to answer.
**Usage:** "This is a multi-hop question: search for the owner, then search their cost center."
**Related:** Iterative retrieval, RAG, Reasoning

### Freshness (recency)
**Meaning:** How up to date the indexed corpus is relative to the live sources. Stale indexes make RAG confidently wrong.
**Usage:** "Freshness lag was 6 hours: that is why yesterday's prices appeared."
**Related:** Cache invalidation, Incremental indexing, ETL

### Index versioning
**Meaning:** Keeping multiple generations of an index so a new one can be built and swapped atomically. It enables safe re-embedding and rollback.
**Usage:** "Build the new index version offline and flip the alias when it passes evals."
**Related:** Incremental indexing, Model versioning, Deployment

### GraphRAG
**Meaning:** A RAG variant that builds a knowledge graph over the corpus and retrieves communities and relationships, not just chunks. It helps with global questions over whole corpora.
**Usage:** "GraphRAG answered 'what themes recur across all tickets?' where chunk search failed."
**Related:** Knowledge graph, RAG, Community summary

### Knowledge graph
**Meaning:** A structured graph of entities and relationships extracted from documents. It supports multi-hop traversal and explainable retrieval paths.
**Usage:** "Extract the knowledge graph so answers can traverse people, teams and projects."
**Related:** GraphRAG, Entity extraction, Ontology

### Entity extraction
**Meaning:** Identifying named things (people, products, dates) in text and linking them to canonical records. It feeds both metadata filters and knowledge graphs.
**Usage:** "Entity extraction tags every mention of a product code for filtering."
**Related:** Knowledge graph, Metadata, Chunking

### Source document (corpus document)
**Meaning:** The original document that chunks come from, retained with its URL, version and permissions. Citations and access control resolve through it.
**Usage:** "Check permissions on the source document, not just the chunk."
**Related:** Provenance, Metadata, Access control

### Provenance
**Meaning:** The recorded origin and transformation history of a chunk: source file, version, parser and embedding model. It enables debugging, citation and audit.
**Usage:** "Provenance showed the bad chunk came from a three-year-old export."
**Related:** Source document, Data lineage, Metadata

### Retrieval evaluation (RAG eval)
**Meaning:** Measuring retrieval quality separately from generation, using labeled questions with known supporting chunks. It isolates whether errors come from search or synthesis.
**Usage:** "Run the retrieval eval first: 80% of our RAG failures were recall."
**Related:** Recall@k, Context recall, Faithfulness

### MRR (mean reciprocal rank)
**Meaning:** The average of the reciprocal of the rank of the first relevant result. It rewards putting a good chunk at the very top.
**Usage:** "MRR improved from 0.6 to 0.74 after adding the cross-encoder."
**Related:** Reranking, Recall@k, NDCG

### NDCG (normalized discounted cumulative gain)
**Meaning:** A ranking metric that rewards relevant items placed high, weighted by graded relevance. It is the standard for comparing retrieval orderings.
**Usage:** "NDCG@10 is the number we gate releases on."
**Related:** MRR, Recall@k, Reranking
