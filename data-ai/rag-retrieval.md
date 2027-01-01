# RAG and Retrieval

### Retrieval-augmented generation (RAG)
**Meaning:** A pattern where a model first retrieves relevant documents from a corpus and then generates an answer grounded in that retrieved context. It lets a model answer from private or current knowledge without retraining.
**Usage:** "We use RAG over the support docs so answers cite the manual instead of the model's memory."
**Related:** Embedding, Vector database, Grounding
**Plain:** An AI language model first looks up relevant documents, then writes an answer based on what it found. It can use private or up-to-date information without being trained again.
**Simple:** You ask a help assistant about your camera. It finds the matching manual page, then answers using that page.

### Embedding model
**Meaning:** A model that maps text, images or other input into a dense vector so semantically similar items land near each other. It is the workhorse of semantic search and retrieval.
**Usage:** "Switch to a larger embedding model and recall@10 went up four points."
**Related:** Embedding, Vector database, Semantic search
**Plain:** An AI model that turns text, images or other input into a list of numbers, placing items with similar meaning close together. It powers search by meaning.
**Simple:** Song titles become map points: party songs cluster in one corner, sleepy lullabies in another, so similar songs sit near each other.

### Embedding dimension
**Meaning:** The length of the vector an embedding model produces, such as 384, 768 or 1536. Higher dimensions can capture more nuance but cost storage, bandwidth and search time.
**Usage:** "Our index is 300M vectors at 768 dimensions, so memory is the real constraint."
**Related:** Embedding model, Vector database, ANN index
**Plain:** How many numbers are in each list that an AI model produces to describe an item's meaning, such as 384 or 768. Longer lists can capture finer meaning but take more storage and search time.
**Simple:** Describing a fruit with 3 traits, colour, size, sweetness, versus 300 traits: richer, but the notebook fills up much faster.

### Embedding normalization
**Meaning:** Rescaling each embedding vector to unit length so similarity becomes a simple dot product. Many embedding models assume normalized output for cosine similarity.
**Usage:** "Normalize embeddings before indexing or the dot product is just length in disguise."
**Related:** Cosine similarity, Embedding model, Vector database
**Plain:** Resizing each list of numbers that an AI model produces to describe meaning to the same overall length, so comparing two of them becomes one simple multiply-and-add. Many models expect this.
**Simple:** Arrows of different lengths are all trimmed to one ruler-length, so you compare only which way they point.

### Cosine similarity
**Meaning:** The cosine of the angle between two vectors, a measure of directional closeness independent of magnitude. It is the default ranking score for embedding search.
**Usage:** "Rank by cosine similarity and take the top 8 chunks."
**Related:** Dot product, Embedding normalization, Semantic search
**Plain:** Cosine similarity measures how close two vectors point in the same direction, ignoring their lengths. It helps find the most relevant data in searches.
**Simple:** You compare two arrows on a map. If they point nearly the same way, they have high similarity, even if one is longer.

### Dot product (inner product)
**Meaning:** The sum of element-wise products of two vectors, used as a similarity score. With normalized vectors it is identical to cosine similarity.
**Usage:** "Use maximum inner product search so we can skip the normalization step."
**Related:** Cosine similarity, ANN index, Embedding
**Plain:** Multiply matching numbers from two lists and add the results, giving a similarity score. When both lists are normalized to the same length, it equals comparing their directions.
**Simple:** Rate two films on action and comedy: (3,1) and (2,4). Multiply pairs and add: 6 plus 4 makes a score of 10.

### Vector database
**Meaning:** A database purpose-built to store vectors and find near neighbors fast, with metadata filtering and persistence. Examples include dedicated vector stores and vector extensions of general databases.
**Usage:** "Push the embeddings into the vector database with document id and section as metadata."
**Related:** Vector index, ANN index, Metadata filter
**Plain:** A database built to store lists of numbers and quickly find the ones closest to a query, with extra labels for filtering and lasting storage.
**Simple:** You hum a tune into an app, and it instantly finds the songs whose number patterns sit closest to your hum.

### Vector index (ANN index)
**Meaning:** A data structure, such as HNSW or IVF, that finds approximate nearest neighbors far faster than brute force. It trades a small amount of recall for speed at large scale.
**Usage:** "HNSW beats IVF on recall for our index size, so we use that."
**Related:** HNSW, IVF index, Recall
**Plain:** A structure, such as HNSW or IVF, that finds roughly the closest lists of numbers far faster than checking every one. It may miss a few true matches in exchange for speed.
**Simple:** Instead of reading every book, a librarian jumps straight to the right shelf and checks nearby books, occasionally missing one elsewhere.

### HNSW (hierarchical navigable small world)
**Meaning:** A graph-based approximate nearest neighbor index that navigates layered graphs to find close vectors quickly. It usually gives the best recall per millisecond for in-memory search.
**Usage:** "Tune the HNSW ef parameter up for search time and down for latency."
**Related:** Vector index, ANN index, IVF index
**Plain:** A search structure linking similar items into layered networks; a search starts at a sparse top layer and moves down to closer neighbours. It usually gives the best accuracy per unit of time in memory.
**Simple:** Finding a friend: first fly between cities, then drive between neighbourhoods, then walk between houses until you reach their door.

### IVF index (inverted file index)
**Meaning:** An index that partitions vectors into clusters and only searches the nearest clusters for a query. It scales to very large indexes with less memory than a full graph.
**Usage:** "At a billion vectors, IVF with product quantization was the only index that fit."
**Related:** Vector index, Product quantization, HNSW
**Plain:** A search structure that groups items into clusters and checks only the clusters nearest the query. It handles very large collections with less memory than a linked network.
**Simple:** A library sorts books into themed rooms. Looking for a pirate story, you search only the adventure room and the one next door.

### Product quantization (PQ)
**Meaning:** A compression technique that splits a vector into sub-vectors and codes each against a small codebook. It drastically cuts memory at some cost to ranking precision.
**Usage:** "PQ compressed the index 32x, and recall@10 only dropped two points."
**Related:** IVF index, Quantization, Vector index
**Plain:** A compression method that splits each list of numbers into short pieces and replaces each piece with the nearest entry from a small reference list. It saves lots of memory but ranks slightly less precisely.
**Simple:** Instead of exact paint colours, each wall section is labelled with the closest of 16 sample-card shades, so the notes are tiny.

### Chunking
**Meaning:** Splitting documents into smaller pieces so each can be embedded and retrieved independently. Chunk size controls the tradeoff between focused retrieval and complete context.
**Usage:** "Chunk on headings first, then split long sections to 512 tokens."
**Related:** Chunk, Recursive chunking, Semantic chunking
**Plain:** Long documents are cut into smaller pieces so each piece can be stored and found on its own. Choosing the piece size trades sharper matches against keeping enough surrounding context.
**Simple:** A cookbook is cut into single recipe cards, so you can pull out just the pancake card instead of the whole book.

### Chunk
**Meaning:** A single retrievable unit of text, usually a paragraph or a fixed token span, with its source metadata attached. The chunk is what gets embedded and later pasted into the prompt.
**Usage:** "Each chunk carries its heading path so the answer can cite the section."
**Related:** Chunking, Metadata, Context window
**Plain:** One small piece of text, like a paragraph, saved with a note of where it came from. This piece is what gets searched and later handed to an AI model.
**Simple:** One index card holds a single paragraph, with the book title and page number written in the corner.

### Recursive chunking
**Meaning:** Splitting text hierarchically (paragraphs, then sentences, then words) until pieces fit a target size with overlap. It respects document structure better than fixed-length splitting.
**Usage:** "Recursive chunking kept code blocks intact better than a plain 512-token splitter."
**Related:** Chunking, Semantic chunking, Fixed-size chunking
**Plain:** Text is split by paragraphs first, then sentences, then words, only going smaller when a piece is still too big. This keeps the document's natural structure better than cutting at a fixed length.
**Simple:** You split a long essay by paragraphs; one paragraph is still too long, so only that one gets split into sentences.

### Fixed-size chunking
**Meaning:** Cutting text into slices of a fixed number of tokens or characters, optionally with overlap. It is simple and predictable but happily splits mid-sentence or mid-table.
**Usage:** "Fixed-size chunking is fine for logs; use structure-aware splitting for manuals."
**Related:** Chunking, Recursive chunking, Overlap
**Plain:** Text is cut into pieces of the same length, sometimes repeating a little between pieces. It is simple and predictable, but it can cut right through a sentence or table.
**Simple:** You slice a long receipt every ten centimetres with scissors, and one cut lands right through the middle of a price.

### Overlap (chunk overlap)
**Meaning:** Repeating the end of one chunk at the start of the next so boundary-spanning facts appear whole in at least one chunk. Too much overlap inflates the index.
**Usage:** "Set overlap to 10% of chunk size so cross-boundary sentences stay retrievable."
**Related:** Chunking, Chunk, Retrieval
**Plain:** The end of one piece of text is repeated at the start of the next, so a fact sitting on the boundary appears whole in at least one piece. Too much repetition makes storage bigger.
**Simple:** Two photos of a wide mountain view share a strip in the middle, so the peak between them appears complete in one photo.

### Semantic chunking
**Meaning:** Splitting documents at points where meaning shifts, detected by embedding distance between adjacent sentences. It keeps chunks topically coherent at higher indexing cost.
**Usage:** "Semantic chunking helped on meeting transcripts where paragraph breaks are garbage."
**Related:** Chunking, Embedding, Recursive chunking
**Plain:** Documents are split where the topic changes, found by comparing how similar the meaning of neighbouring sentences is. Pieces stay on one topic, but preparing them takes more work.
**Simple:** A podcast transcript gets cut where the hosts stop talking about football and start talking about cooking.

### Parent-child chunking (small-to-big)
**Meaning:** Embedding small chunks for precise matching but retrieving the larger parent section to give the model. It combines pinpoint search with fuller context.
**Usage:** "Match on the 200-token child and feed the 2k-token parent to the model."
**Related:** Chunking, Retrieval, Context window
**Plain:** Small pieces of text are used for searching, because they match precisely. When one matches, the larger section around it is handed to the AI model so it has fuller context.
**Simple:** You find the exact sentence with a search box, then read the whole page it sits on.

### Late chunking
**Meaning:** Embedding chunks only after contextualizing them with the whole document, such as by a long-context embedding model. It reduces ambiguity from pronouns and fragments.
**Usage:** "Late chunking fixed matches that depended on 'this section' references."
**Related:** Chunking, Contextual embedding, Embedding model
**Plain:** Each piece of text is turned into a searchable form only after the model has read the whole document. Words like "this" or "it" then keep their meaning even in a small piece.
**Simple:** A note says "she won". Because you read the whole story first, you remember "she" means the runner from chapter one.

### Contextual retrieval (contextual chunk)
**Meaning:** Prepending a short generated description of a chunk's place in its document before embedding. It makes isolated chunks searchable by their document-level topic.
**Usage:** "Contextual retrieval prepended the heading path and lifted recall by five points."
**Related:** Late chunking, Chunking, Metadata
**Plain:** Before a piece of text is stored for search, a short description of where it sits in its document is added in front. Pieces can then be found by the document's overall topic.
**Simple:** A loose recipe card gets a label at the top: "From: Italian cookbook, desserts chapter", so a search for Italian desserts finds it.

### Retrieval (search)
**Meaning:** The stage that finds candidate chunks relevant to a query, by vector similarity, keyword matching or both. Retrieval quality caps RAG answer quality.
**Usage:** "If retrieval misses the chunk, no prompt will save the answer."
**Related:** Reranking, Hybrid search, Recall@k
**Plain:** The step that finds pieces of text relevant to a question, by matching meaning, matching words, or both. If this step misses the right piece, the final answer can't be better.
**Simple:** You ask a librarian about volcanoes, and they come back with three books from the shelf.

### Recall@k (retrieval recall)
**Meaning:** The fraction of relevant items that appear in the top-k retrieved results. It measures the retriever alone, independent of the generator.
**Usage:** "Recall@10 is 0.88: the missing 12% is where the bad answers come from."
**Related:** Precision@k, Retrieval, Reranking
**Plain:** Out of all the useful items that exist, recall@k is the share that shows up in the top k search results (k being how many results you look at). It judges only the search step.
**Simple:** Five photos of your dog exist. The top ten search results include four of them, so you found four out of five.

### Precision@k (retrieval precision)
**Meaning:** The fraction of the top-k retrieved items that are actually relevant. High precision matters when retrieved text is pasted into a limited context window.
**Usage:** "Precision@5 dropped after we raised k, so we rerank harder."
**Related:** Recall@k, Reranking, Retrieval
**Plain:** Of the top k search results (k being how many you take), precision@k is the share that are actually useful. It matters because only a limited amount of text fits in front of the model.
**Simple:** You take the top five search results; three are about your topic and two are junk, so three out of five are useful.

### Reranking
**Meaning:** A second-stage scoring pass that reorders retrieved candidates with a more accurate but slower model, usually a cross-encoder. It improves the top of the list where the prompt budget goes.
**Usage:** "Retrieve 50 with vectors, then rerank to the best 8 with the cross-encoder."
**Related:** Cross-encoder, Bi-encoder, MRR
**Plain:** After a fast first search, a slower but more careful model scores the found items again and reorders them. This makes the very top results better, which matters because only those get used.
**Simple:** A quick search finds fifty songs; a careful friend listens and picks the best eight in order.

### Cross-encoder
**Meaning:** A model that takes a query-document pair together and scores their relevance jointly, unlike separate embeddings. It is slower but far more precise for reranking.
**Usage:** "The cross-encoder rerank halved the irrelevant chunks in the prompt."
**Related:** Bi-encoder, Reranking, Relevance score
**Plain:** A model that reads a question and a document together and gives one score for how well they fit. It is slower than scoring them separately but much more precise, so it suits reordering results.
**Simple:** A judge reads your question and one answer side by side, then rates how well that answer fits.

### Bi-encoder
**Meaning:** An embedding model that encodes query and document independently into vectors for fast precomputation and search. It is the first stage of most retrieval pipelines.
**Usage:** "Bi-encoders pre-embed the corpus once; cross-encoders cannot pre-embed anything."
**Related:** Cross-encoder, Embedding model, Vector database
**Plain:** A model that turns the question and each document into lists of numbers separately. Documents can be converted ahead of time, so searching is fast; it is usually the first search step.
**Simple:** Every book in a library gets a shelf code in advance, so a visitor's request only needs one new code to find nearby shelves.

### Hybrid search
**Meaning:** Combining keyword search such as BM25 with vector search and fusing the results. It catches both exact terminology and paraphrases that either method alone misses.
**Usage:** "Hybrid search fixed the misses on error codes that embeddings treated as noise."
**Related:** BM25, Reciprocal rank fusion, Vector search
**Plain:** Results from exact word matching and from meaning-based search are combined into one list. Together they catch exact terms and reworded phrases that either method alone would miss.
**Simple:** Searching "error E42 phone won't turn on" finds both the page naming E42 and one titled "device fails to start".

### BM25
**Meaning:** The classic probabilistic keyword ranking function behind most full-text search. It rewards terms that are frequent in a document but rare across the corpus.
**Usage:** "BM25 nails exact product codes that a pure embedding search smears away."
**Related:** Hybrid search, Keyword search, TF-IDF
**Plain:** A classic formula for ranking documents by the words they share with a search. It gives more weight to words that appear often in one document but rarely across all the others.
**Simple:** Searching "zebra stripes" ranks the page that says "zebra" five times above pages that only say "the" a lot.

### Keyword search (full-text search)
**Meaning:** Matching query terms literally against an inverted index of document terms. It is exact, explainable and poor at synonyms and paraphrase.
**Usage:** "For SKU lookups, plain keyword search beats embeddings every time."
**Related:** BM25, Hybrid search, Sparse retrieval
**Plain:** Search that looks for the exact words of the query in a prepared list of which words appear in which documents. It is precise and easy to explain, but misses synonyms and rewording.
**Simple:** Typing "couch" in a shop app finds couches but misses every item listed only as "sofa".

### Sparse retrieval
**Meaning:** Retrieval based on sparse high-dimensional representations, such as TF-IDF or learned sparse vectors. It excels at exact token matching.
**Usage:** "Sparse retrieval won on legal citations where the exact clause number matters."
**Related:** Dense retrieval, Hybrid search, BM25
**Plain:** Search where each document is described by which specific words it contains, mostly empty except a few entries. It is very good at matching exact words or codes.
**Simple:** Looking for "section 12b" in a rulebook finds exactly the page with "12b" printed on it.

### Dense retrieval
**Meaning:** Retrieval based on dense embedding vectors that capture meaning beyond surface tokens. It finds paraphrases and related concepts that keyword search misses.
**Usage:** "Dense retrieval finds 'reset password' under the heading 'account recovery'."
**Related:** Sparse retrieval, Embedding model, Semantic search
**Plain:** Search where text is turned into lists of numbers that capture meaning, then compared. It finds rewordings and related ideas that plain word matching misses.
**Simple:** You search "forgot my password" and the help page titled "account recovery" comes up first.

### Reciprocal rank fusion (RRF)
**Meaning:** A rank fusion method that merges multiple ranked lists by summing a function of each item's rank. It combines keyword and vector results without score normalization headaches.
**Usage:** "Fuse the BM25 and vector lists with reciprocal rank fusion and keep the top 20."
**Related:** Hybrid search, Reranking, Retrieval
**Plain:** Several ranked result lists are merged by giving each item points based on its position in each list, then adding them up. Only positions are used, so different scoring scales don't need matching.
**Simple:** Two friends rank pizzas. One pizza is second for both friends; another is first for one friend but ninth for the other. The first pizza wins.

### Metadata filter (pre-filtering)
**Meaning:** Restricting search to items whose metadata matches conditions, such as tenant, date or document type. It must run before or during vector search to be correct.
**Usage:** "Filter by tenant id before the ANN search or results leak across customers."
**Related:** Vector database, Metadata, Multi-tenancy
**Plain:** Search is limited to items whose labels match conditions, like a customer, date or file type. The filter must apply before or during the search, not after, to give correct results.
**Simple:** A shared photo app shows search results only from your own album, never from someone else's.

### Metadata
**Meaning:** Structured facts about a chunk (source, author, date, permissions, URL) stored beside the vector. Retrieval correctness and citations depend on it.
**Usage:** "Carry the source URL and updated-at in metadata so answers can cite and expire."
**Related:** Chunk, Metadata filter, Provenance
**Plain:** Facts stored next to each piece of text, such as its source, author, date, access rights and link. Correct results and citations depend on these facts.
**Simple:** Each photo in your phone has a hidden note saying when and where it was taken.

### Query rewriting
**Meaning:** Transforming a user question into a better retrieval query, for example by expanding acronyms or decomposing it into sub-questions. It improves recall when users phrase things unlike the documents.
**Usage:** "Query rewriting expanded the acronym and suddenly retrieval matched."
**Related:** Query expansion, HyDE, Multi-query retrieval
**Plain:** A user's question is turned into a better search, for example by spelling out abbreviations or splitting it into smaller questions. This helps when users word things differently from the documents.
**Simple:** You type "PTO rules"; the search quietly looks for "paid time off policy" instead and finds the page.

### Query expansion
**Meaning:** Adding synonyms, related terms or a hypothetical answer to enrich the search query. It helps when vocabulary mismatch limits retrieval.
**Usage:** "Expand the query with synonyms from the glossary before searching."
**Related:** Query rewriting, HyDE, Hybrid search
**Plain:** Extra words are added to a search, such as synonyms, related terms or a guessed answer. It helps when the user's words differ from the words in the documents.
**Simple:** Searching "bike" also searches "bicycle" and "cycling", so more matching shop items appear.

### HyDE (hypothetical document embeddings)
**Meaning:** A retrieval trick that asks a model to draft a hypothetical answer, then embeds that draft to search. The draft is closer in style to the target documents, improving matches.
**Usage:** "HyDE lifted recall on questions phrased nothing like the manuals."
**Related:** Query expansion, Query rewriting, Embedding model
**Plain:** An AI model first writes a made-up answer to the question, and that draft is used for the search. The draft sounds more like the real documents, so matches improve.
**Simple:** Before searching a recipe site, you imagine what the recipe would say and search with that sentence instead of your question.

### Multi-query retrieval
**Meaning:** Issuing several paraphrases of a question to the retriever and merging the results. It raises recall at the cost of more searches and more noise.
**Usage:** "Multi-query retrieval with three paraphrases recovered the missed chunk."
**Related:** Query rewriting, Recall@k, Hybrid search
**Plain:** The same question is searched in several different wordings and all results are combined. It finds more useful pieces, but needs more searches and brings more irrelevant ones.
**Simple:** You search "cheap flights", "budget airfare" and "low-cost plane tickets", then put all the results in one pile.

### Context window (retrieval budget)
**Meaning:** The total token space available for retrieved chunks alongside the question and instructions. Retrieval design must fit into this budget.
**Usage:** "The context window fits eight chunks, so retrieval precision at 8 is what matters."
**Related:** Chunking, Reranking, Prompt
**Plain:** The total amount of text an AI model can take in at once, shared by the question, instructions and found pieces. The search setup must fit within this space.
**Simple:** Your lunchbox holds one sandwich, a drink and only three snacks, so you pick the best three.

### Grounding
**Meaning:** An answer whose claims are supported by the retrieved sources, ideally with citations to them. Ungrounded answers are indistinguishable from hallucinations.
**Usage:** "Require citations so every claim in the answer is grounded in a chunk."
**Related:** Citation, Hallucination, Faithfulness
**Plain:** An answer is grounded when its claims are backed by the found sources, ideally with pointers to them. Without that backing, it can't be told apart from an invented answer.
**Simple:** A school report where every fact has a footnote showing which book page it came from.

### Faithfulness (source consistency)
**Meaning:** The degree to which a generated answer is supported by its retrieved context rather than invented. It is measured with entailment-style checkers or human review.
**Usage:** "Faithfulness is 0.93; the other 7% is where the model embellishes."
**Related:** Grounding, Hallucination, Answer relevancy
**Plain:** How much of a generated answer is actually backed by the text it was given, rather than made up. It is checked by automatic comparison tools or by people reading it.
**Simple:** A book report says the hero has a dog; you check the book and the dog is really there.

### Answer relevancy
**Meaning:** How well a generated answer addresses the actual question, ignoring whether it is factually supported. A relevant answer can still be unfaithful and vice versa.
**Usage:** "Answer relevancy is high but faithfulness tanks on the long-context cases."
**Related:** Faithfulness, Context recall, Evaluation
**Plain:** How well an answer responds to the question actually asked, regardless of whether it is true. An answer can be on topic but unsupported, or supported but off topic.
**Simple:** Asked "what time does the shop close?", the reply gives a closing time instead of talking about prices.

### Context recall
**Meaning:** The share of necessary information that retrieval actually supplied for a question. Low context recall means the retriever, not the generator, is at fault.
**Usage:** "Context recall is 0.81, so most failures start in retrieval."
**Related:** Answer relevancy, Faithfulness, Recall@k
**Plain:** The share of the information needed for a question that the search step actually found. When it is low, the search is at fault, not the part that writes the answer.
**Simple:** A quiz needs three facts, but your notes only include two, so you can't answer fully.

### Citation (attribution)
**Meaning:** A pointer from a claim in the answer to the source chunk it came from. It makes RAG output auditable and is a user-facing trust feature.
**Usage:** "Force a citation per paragraph and reject answers without support."
**Related:** Grounding, Provenance, Faithfulness
**Plain:** A link from a claim in an answer to the source piece it came from. It lets readers check the answer and builds trust.
**Simple:** A sentence in a summary ends with a small [2] you can tap to open the original article.

### Hallucination
**Meaning:** Fluent output that is not supported by input facts or the real world. In RAG it means the model invents content beyond or against the retrieved text.
**Usage:** "The model cited a price that was not in any chunk: a clean hallucination."
**Related:** Grounding, Faithfulness, Confabulation
**Plain:** A language model writes smooth, confident text that isn't backed by its input or by reality. When answering from found documents, it adds details that aren't there or contradict them.
**Simple:** Asked about a shop's opening hours, the answer gives a Sunday time that appears nowhere on the shop's page.

### Confabulation
**Meaning:** A confidently stated falsehood produced as if it were knowledge. It is the user-visible form of hallucination.
**Usage:** "A confabulated API endpoint in the sample code wasted a day of debugging."
**Related:** Hallucination, Grounding, Evaluation
**Plain:** A false statement given confidently, as if it were known fact. It is how a made-up answer from an AI model looks to the person reading it.
**Simple:** A friend confidently gives you directions to a café that doesn't exist, and you walk there anyway.

### Semantic search
**Meaning:** Search that matches by meaning using embeddings rather than exact keywords. It powers most modern document retrieval.
**Usage:** "Semantic search handles the 'how do I undo' query against a doc titled 'revert a commit'."
**Related:** Dense retrieval, Embedding model, Keyword search
**Plain:** Search that matches by meaning instead of exact words, by comparing number-based summaries of the text. Most modern document search works this way.
**Simple:** You type "how do I go back" and find a help page titled "undo your last step".

### Semantic caching
**Meaning:** Caching answers and reusing them for semantically similar queries, matched by embedding distance rather than exact string. It reduces cost and latency, with a freshness risk.
**Usage:** "Semantic caching caught paraphrases of the same FAQ at a 0.95 threshold."
**Related:** Prompt caching, Cache invalidation, Serving
**Plain:** Answers are saved and reused when a new question means nearly the same as an earlier one, even if worded differently. This saves time and cost, but saved answers can go out of date.
**Simple:** Someone asks "when do you open?"; the app reuses its saved answer to "what are your opening hours?"

### Cache invalidation (index refresh)
**Meaning:** Updating or rebuilding the index and cache entries when source documents change, so stale content is not retrieved. Slow invalidation is a top source of wrong answers.
**Usage:** "The stale index kept serving last quarter's policy: fix the invalidation job."
**Related:** Semantic caching, Incremental indexing, Data pipeline
**Plain:** When source documents change, the searchable copies and saved answers are updated or rebuilt so old content stops showing up. If this is slow, wrong answers follow.
**Simple:** The café changes its menu prices, so the app throws away its saved menu and loads the new one.

### Incremental indexing
**Meaning:** Adding, updating or deleting only changed documents in the index instead of rebuilding everything. It keeps large corpora fresh without full re-embedding.
**Usage:** "Incremental indexing processes the 2% changed docs hourly."
**Related:** Cache invalidation, Embedding pipeline, Change data capture
**Plain:** Only documents that were added, changed or deleted are updated in the search store, instead of rebuilding everything. Large collections stay current without redoing all the work.
**Simple:** A library adds just the five new books to its catalogue instead of relabelling every shelf.

### Embedding pipeline
**Meaning:** The job that reads documents, chunks them, embeds them and writes vectors plus metadata. It is where corpus quality is won or lost.
**Usage:** "The embedding pipeline failed silently on empty docs and the index went stale."
**Related:** Chunking, Incremental indexing, ETL
**Plain:** The job that reads documents, splits them into pieces, turns each piece into numbers for searching, and saves them with their details. The quality of later search largely depends on it.
**Simple:** A scanner station takes each new book, cuts it into pages, labels every page and files it in the right drawer.

### Document parser (extraction)
**Meaning:** The component that turns PDFs, HTML and office files into clean text for chunking. Garbage extraction produces garbage chunks no retriever can save.
**Usage:** "A better PDF parser fixed more RAG failures than any model swap."
**Related:** Chunking, Data ingestion, OCR
**Plain:** The part that turns PDFs, web pages and office files into clean text ready for splitting. If the text comes out garbled, every later step works with garbage.
**Simple:** Copying text from a PDF gives jumbled columns and broken words, so nothing after that makes sense.

### OCR (optical character recognition)
**Meaning:** Converting scanned images and PDFs into text so they can be indexed and searched. Errors in OCR propagate directly into retrieval quality.
**Usage:** "OCR the scanned contracts first, or the chunker sees nothing."
**Related:** Document parser, Embedding pipeline, Data ingestion
**Plain:** Software reads the letters in scanned images or image-only PDFs and turns them into real text that can be searched. Its reading mistakes carry straight into search results.
**Simple:** You photograph a paper receipt and your phone lets you copy the total as typed text.

### Long-context stuffing
**Meaning:** Pasting very large amounts of text into a long prompt and hoping the model uses it, instead of retrieving. It is simple but degrades with length and costs more per call.
**Usage:** "Long-context stuffing worked at 20 pages and fell apart at 200."
**Related:** Context window, Retrieval, Lost in the middle
**Plain:** Instead of searching for the relevant parts, huge amounts of text are pasted into one request to an AI model. It is simple, but works worse as text grows and costs more each time.
**Simple:** Instead of bookmarking the right page, you hand someone the whole encyclopedia and ask them one question.

### Lost in the middle
**Meaning:** The tendency of models to use information at the start and end of a long context better than information in the middle. It penalizes stuffing many chunks unsorted.
**Usage:** "The right chunk sat in the middle and got ignored: reorder by score."
**Related:** Long-context stuffing, Context window, Reranking
**Plain:** Language models tend to use information at the start and end of long input better than information in the middle. Piling in many unsorted pieces can hide the important one.
**Simple:** You read a long shopping list and remember the first and last items, but forget the milk in the middle.

### Agentic RAG
**Meaning:** Retrieval systems where an agent decides what to search, iterates, and can issue follow-up queries based on intermediate results. It is more flexible but slower and costlier than one-shot RAG.
**Usage:** "Agentic RAG reformulated the query twice because the first pass returned the wrong manual."
**Related:** Agent, Query rewriting, Iterative retrieval
**Plain:** An AI model decides what to search for, looks at the results, and searches again if needed before answering. It is more flexible but slower and more expensive than searching once.
**Simple:** Looking for a recipe, you search, see only desserts, change your words to "dinner", and search again.

### Iterative retrieval
**Meaning:** Repeated rounds of retrieve-then-reason, where each round's findings shape the next query. It handles multi-hop questions that one search cannot answer.
**Usage:** "Iterative retrieval followed the citation chain to the second document."
**Related:** Agentic RAG, Multi-hop question, Agent loop
**Plain:** Search happens in rounds: each round's findings decide what to search next. This answers questions that one search alone cannot.
**Simple:** You look up who wrote a book, then use that name to look up where the author was born.

### Multi-hop question
**Meaning:** A question requiring evidence from several documents combined, where each fact depends on the previous. It needs chained or iterative retrieval to answer.
**Usage:** "This is a multi-hop question: search for the owner, then search their cost center."
**Related:** Iterative retrieval, RAG, Reasoning
**Plain:** A question whose answer needs facts from several documents, where each fact depends on the one before. It needs several searches in a chain to answer.
**Simple:** "What city was the director of my favourite film born in?" First find the director, then their birthplace.

### Freshness (recency)
**Meaning:** How up to date the indexed corpus is relative to the live sources. Stale indexes make RAG confidently wrong.
**Usage:** "Freshness lag was 6 hours: that is why yesterday's prices appeared."
**Related:** Cache invalidation, Incremental indexing, ETL
**Plain:** How current the searchable copy of the documents is compared with the live originals. An outdated copy makes answers confidently wrong.
**Simple:** A train app shows this morning's timetable, but the schedule changed at lunch.

### Index versioning
**Meaning:** Keeping multiple generations of an index so a new one can be built and swapped atomically. It enables safe re-embedding and rollback.
**Usage:** "Build the new index version offline and flip the alias when it passes evals."
**Related:** Incremental indexing, Model versioning, Deployment
**Plain:** Several versions of the search store are kept, so a new one can be built separately and switched in all at once. Rebuilding is safe, and switching back is possible.
**Simple:** You set up a new shop window behind a curtain, then swap it in instantly; the old display stays in storage.

### GraphRAG
**Meaning:** A RAG variant that builds a knowledge graph over the corpus and retrieves communities and relationships, not just chunks. It helps with global questions over whole corpora.
**Usage:** "GraphRAG answered 'what themes recur across all tickets?' where chunk search failed."
**Related:** Knowledge graph, RAG, Community summary
**Plain:** A search approach that first builds a map of things and their connections across all documents, then searches groups and links, not just text pieces. It helps with questions about the whole collection.
**Simple:** Asked "what complaints come up most across all reviews?", the app reads grouped themes instead of single reviews.

### Knowledge graph
**Meaning:** A structured graph of entities and relationships extracted from documents. It supports multi-hop traversal and explainable retrieval paths.
**Usage:** "Extract the knowledge graph so answers can traverse people, teams and projects."
**Related:** GraphRAG, Entity extraction, Ontology
**Plain:** A structured map of things, such as people or products, and how they relate, pulled from documents. You can follow links step by step and see how an answer was reached.
**Simple:** A family tree: you follow lines from you to your parent to your grandparent.

### Entity extraction
**Meaning:** Identifying named things (people, products, dates) in text and linking them to canonical records. It feeds both metadata filters and knowledge graphs.
**Usage:** "Entity extraction tags every mention of a product code for filtering."
**Related:** Knowledge graph, Metadata, Chunking
**Plain:** Spotting named things in text, like people, products or dates, and linking each to one official record. The results feed search filters and connection maps.
**Simple:** In a news story, every mention of "Paris" gets highlighted and linked to the same city card.

### Source document (corpus document)
**Meaning:** The original document that chunks come from, retained with its URL, version and permissions. Citations and access control resolve through it.
**Usage:** "Check permissions on the source document, not just the chunk."
**Related:** Provenance, Metadata, Access control
**Plain:** The original document that the text pieces came from, kept with its link, version and access rights. Citations and permission checks trace back to it.
**Simple:** A quote in your notebook names the library book it came from, so anyone can find that book and see who may borrow it.

### Provenance
**Meaning:** The recorded origin and transformation history of a chunk: source file, version, parser and embedding model. It enables debugging, citation and audit.
**Usage:** "Provenance showed the bad chunk came from a three-year-old export."
**Related:** Source document, Data lineage, Metadata
**Plain:** A record of where a text piece came from and what was done to it: source file, version, and the tools that processed it. It makes debugging, citing and checking possible.
**Simple:** A food label lists the farm, the factory and the packing date, so a bad batch can be traced.

### Retrieval evaluation (RAG eval)
**Meaning:** Measuring retrieval quality separately from generation, using labeled questions with known supporting chunks. It isolates whether errors come from search or synthesis.
**Usage:** "Run the retrieval eval first: 80% of our RAG failures were recall."
**Related:** Recall@k, Context recall, Faithfulness
**Plain:** Search quality is measured on its own, using test questions whose correct source pieces are already known. This shows whether mistakes come from searching or from writing the answer.
**Simple:** Before blaming the cook, you check whether the shopping trip actually brought back all the ingredients.

### MRR (mean reciprocal rank)
**Meaning:** The average of the reciprocal of the rank of the first relevant result. It rewards putting a good chunk at the very top.
**Usage:** "MRR improved from 0.6 to 0.74 after adding the cross-encoder."
**Related:** Reranking, Recall@k, NDCG
**Plain:** For each question, find the position of the first useful result and take one divided by that position; then average across questions. It rewards putting a good result at the very top.
**Simple:** A useful result in first place scores 1, second place scores one half, third place one third.

### NDCG (normalized discounted cumulative gain)
**Meaning:** A ranking metric that rewards relevant items placed high, weighted by graded relevance. It is the standard for comparing retrieval orderings.
**Usage:** "NDCG@10 is the number we gate releases on."
**Related:** MRR, Recall@k, Reranking
**Plain:** A score for a ranked list that rewards placing the most useful items near the top, with items graded by how useful they are. It is the standard way to compare search orderings.
**Simple:** A playlist scores higher when your favourite songs come first and the merely okay ones come later.

### vector search (similarity search, k-NN search, ANN search)
**Meaning:** Finding the stored vectors closest to a query vector under a distance such as cosine or Euclidean. Exact k-nearest-neighbor search is slow at scale, so systems use approximate nearest neighbor (ANN) indexes like HNSW or IVF.
**Usage:** "Embed the question, run a vector search for the top 10 chunks, then rerank."
**Related:** Embedding (vector), Vector database, HNSW, IVF index (inverted file index)
**Plain:** Searching by meaning rather than exact words: items are turned into lists of numbers, and the search finds the ones whose numbers are closest to the question's.
**Simple:** Asking a shop for "something like this song" and getting tracks that feel similar, not ones with the same title.

### Euclidean distance (L2 distance)
**Meaning:** The straight-line distance between two vectors, the square root of the sum of squared differences. In vector search it is one of the main similarity metrics, equivalent to cosine ranking when vectors are normalized.
**Usage:** "The index uses L2 distance, so normalize the embeddings or the rankings will not match cosine."
**Related:** Cosine similarity, Dot product (inner product), Embedding normalization
**Plain:** The as-the-crow-flies distance between two points, used to measure how similar two lists of numbers are.
**Simple:** Measuring between two towns with a ruler on the map, ignoring the roads.

### knowledge base (KB)
**Meaning:** A curated collection of documents or facts, such as help articles, policies or wikis, that a system draws from. In RAG it is the corpus that is chunked, embedded and searched to ground answers.
**Usage:** "The bot answered wrong because the knowledge base still has the old refund policy."
**Related:** Retrieval-augmented generation (RAG), Chunking, Vector database
**Plain:** An organized collection of information, like help articles, that a system looks things up in when answering questions.
**Simple:** A company's binder of FAQs and procedures that the help desk checks before replying.

### learning to rank (LTR)
**Meaning:** Training models to order items by relevance for a query, using pointwise, pairwise or listwise objectives over labeled or click data. It powers search ranking and reranking stages.
**Usage:** "Feed the click logs into a learning-to-rank model to replace the hand-tuned boosts."
**Related:** Reranking, NDCG, BM25
**Plain:** Teaching a model to sort search results so the most useful ones come first, based on examples of good orderings.
**Simple:** A librarian who learns from which books people actually pick, and puts those at the front.

### TF-IDF (term frequency–inverse document frequency)
**Meaning:** A term weighting that multiplies how often a word appears in a document by how rare it is across the corpus. Rare, document-specific words get high weight; common words get little.
**Usage:** "TF-IDF over the ticket titles was enough to find near-duplicate bugs."
**Related:** BM25, Bag of words, Stop words
**Plain:** A score for how important a word is to one document: frequent in it, but rare in others.
**Simple:** In a cookbook, flour appears everywhere, but saffron in one recipe tells you what that recipe is about.

### top-k retrieval
**Meaning:** Returning the k highest-scoring documents or chunks for a query from a search index. Choosing k trades recall against context length, noise and cost in RAG pipelines.
**Usage:** "Raise top-k from 5 to 20 and let the reranker pick the best 5."
**Related:** Recall@k (retrieval recall), Reranking, Dense retrieval
**Plain:** Fetching only the best few matches, such as the top five, for a search question.
**Simple:** Asking a librarian for the five most relevant books instead of every book on the topic.

### pgvector (vector search in PostgreSQL)
**Meaning:** A PostgreSQL extension that adds a vector column type, distance operators and approximate nearest neighbor indexes (HNSW, IVFFlat). It lets teams store embeddings next to relational data without a separate vector database.
**Usage:** "We already run Postgres, so pgvector with an HNSW index is simpler than adding another database."
**Related:** Vector database, HNSW (hierarchical navigable small world), Embedding (vector)
**Plain:** An add-on for a popular database that lets it store and search number lists that capture meaning, so similar items can be found.
**Simple:** Adding a find similar drawer to the filing cabinet you already own instead of buying a new cabinet.

### document loader (reader, data connector)
**Meaning:** A component in RAG and LLM frameworks such as LangChain or LlamaIndex that reads sources like PDFs, web pages or databases into a common document format with text and metadata, ready for splitting and embedding.
**Usage:** "The PDF loader drops the tables, so write a custom document loader for the invoices."
**Related:** Chunking, Embedding pipeline, Knowledge base
**Plain:** A piece of software that opens files or web pages and pulls out their text and details in a standard form, so an AI system can search them.
**Simple:** A mailroom clerk opening letters, faxes and parcels and typing each into the same standard form.

### image embedding (vision encoder)
**Meaning:** A vector representation of an image produced by a vision encoder such as a ViT or CLIP model, capturing visual content so images can be searched, clustered or compared with text.
**Usage:** "Store a CLIP image embedding per product photo so customers can search with their own pictures."
**Related:** CLIP, Vision transformer (ViT), Embedding (vector)
**Plain:** A list of numbers summarizing what a picture shows, so a computer can find visually or conceptually similar pictures.
**Simple:** Every photo gets a fingerprint of what's in it, so beach sunset photos end up with similar fingerprints.

### Matryoshka embeddings (MRL)
**Meaning:** Embeddings trained so the first d dimensions form a useful smaller embedding on their own. The vectors can be truncated, say from 1024 to 256 dimensions, to save storage and speed search with little quality loss.
**Usage:** "Truncate the Matryoshka embeddings to 256 dims for the first pass and rerank with the full 1024."
**Related:** Embedding dimension, Embedding quantization, Reranking
**Plain:** Number summaries built so the beginning part alone still works, letting you keep a shorter, cheaper version when needed.
**Simple:** Like nesting dolls: the smallest doll is still a recognizable doll, just with less detail.

### ColBERT (late interaction, multi-vector retrieval)
**Meaning:** A retrieval approach that keeps one embedding per token for queries and documents and scores by summing each query token's best match (MaxSim). It is more precise than single-vector search but needs more storage.
**Usage:** "ColBERT fixed the exact-term misses, but the index is ten times bigger than single-vector."
**Related:** Dense retrieval, Bi-encoder, Cross-encoder
**Plain:** A search method that compares the question and documents word by word instead of as single summaries, finding more precise matches.
**Simple:** Checking each item on your shopping list against each store shelf, not just judging the store's sign.

### multimodal RAG
**Meaning:** Retrieval-augmented generation over mixed content such as images, tables, charts and text, using multimodal embeddings or parsed representations so a vision-language model can answer from all of them.
**Usage:** "Half the answers live in diagrams, so we moved to multimodal RAG with page screenshots."
**Related:** Retrieval-augmented generation (RAG), Vision-language model (VLM), Image embedding
**Plain:** A question-answering system that searches through pictures, charts and tables, not just text, before an AI writes its answer.
**Simple:** Asking about a manual and getting an answer that uses both the text and the wiring diagram.

### hard negatives (hard negative mining)
**Meaning:** Non-matching examples deliberately chosen to look similar to the positive, such as passages that share keywords but do not answer the query. Training on them sharpens contrastive and retrieval models.
**Usage:** "Mine hard negatives with BM25; random negatives are too easy and the model stopped learning."
**Related:** Contrastive learning, Dense retrieval, Embedding model
**Plain:** Wrong examples that look almost right, used to train a model to spot subtle differences.
**Simple:** Teaching someone to spot fake bills with very good fakes, not with Monopoly money.

### stop words
**Meaning:** Very common words such as the, is and of that carry little meaning on their own and are often removed before keyword indexing or bag-of-words modeling. Modern neural models usually keep them.
**Usage:** "Removing stop words broke phrase search for to be or not to be."
**Related:** TF-IDF, Bag of words, Full-text search
**Plain:** Very common little words like the and of that are often ignored when searching text by keywords.
**Simple:** Searching recipes for the best chocolate cake is really just chocolate and cake.

### embedding quantization (scalar and binary quantization)
**Meaning:** Compressing stored vectors by reducing each dimension's precision, to int8 (scalar) or a single bit (binary), cutting memory up to 32x and speeding search. Quality is usually recovered by rescoring top results with full vectors.
**Usage:** "Binary quantization fits the index in RAM; rescore the top 100 with float vectors."
**Related:** Product quantization (PQ), Matryoshka embeddings, Vector database
**Plain:** Storing each number in the meaning summaries with fewer digits so the search index takes far less memory, at a small cost in accuracy.
**Simple:** Rounding prices to the nearest dollar to fit the list on one page, then checking exact prices for finalists.

### agentic search (grep-based retrieval)
**Meaning:** Letting an agent find information by running its own searches, such as grep, file listing and opening files, over several rounds, instead of looking it up once in a prebuilt vector index. There is no index to maintain, at the price of more steps and tokens.
**Usage:** "For the repo we dropped the vector index, agentic search with grep is always up to date."
**Related:** agentic RAG, codebase indexing, iterative retrieval, keyword search
**Plain:** The AI looks for things itself, step by step, not relying on a prepared index.
**Simple:** Hunting for your keys room by room, guided by what you find.

### maximal marginal relevance (MMR)
**Meaning:** A selection method that picks results which are relevant to the query but different from those already chosen. It stops the context being filled with near-identical passages; one parameter balances relevance against diversity.
**Usage:** "Four of the five chunks say the same thing, turn on MMR."
**Related:** reranking, top-k retrieval, deduplication, chunk
**Plain:** Choosing search results that fit the question but do not all repeat each other.
**Simple:** Picking five holiday photos: the best ones, but not five of the same sunset.

### SPLADE (learned sparse retrieval)
**Meaning:** A retrieval model that turns text into a sparse set of weighted vocabulary terms, including related words that do not appear in it. It works with an inverted index like BM25 but handles synonyms better, at the cost of running a model.
**Usage:** "SPLADE finds the laptop document for a notebook query, which BM25 misses."
**Related:** sparse retrieval, BM25, inverted index, hybrid search
**Plain:** Keyword search that also knows related words.
**Simple:** A shop assistant who hears sofa and also shows you what is labelled couch.

### FAISS (vector similarity library)
**Meaning:** An open-source library from Meta for fast similarity search and clustering of dense vectors, with many index types and GPU support. It is a library, not a database: storage, filtering and updates are up to you.
**Usage:** "For two million static vectors a FAISS index file is enough, no vector database needed."
**Related:** vector index, HNSW, IVF index, vector database
**Plain:** A software building block for quickly finding similar items among millions.
**Simple:** An engine without a car: very fast, but you build the seats and doors.

### DiskANN (disk-based vector index)
**Meaning:** An approximate nearest neighbour approach that keeps most of a graph index on SSD and only compressed vectors in memory. It allows very large vector collections on one machine with far less RAM than an in-memory index.
**Usage:** "A billion vectors won't fit in RAM, so use a DiskANN index."
**Related:** HNSW, vector index, product quantization, vector database
**Plain:** Searching huge collections of data from a disk without needing lots of expensive memory.
**Simple:** Keeping the card catalogue on your desk and the books in the basement.

### vector database products (Pinecone, Qdrant, Weaviate, Milvus)
**Meaning:** Dedicated systems that store embeddings with metadata and serve filtered similarity search at scale. Pinecone is a managed service; Qdrant, Weaviate and Milvus are open source with hosted options. With smaller data, an extension such as pgvector is often enough.
**Usage:** "Start with pgvector and move to Qdrant only when filtering or scale hurts."
**Related:** vector database, pgvector, metadata filter, HNSW
**Plain:** Special databases that find things by similarity.
**Simple:** You need a separate wine cellar only when the kitchen shelf is really full.

### needle in a haystack test (NIAH)
**Meaning:** A test that hides one fact in a very long text and asks the model to find it, varying length and position. Passing shows basic long-context recall but not that the model can combine many facts.
**Usage:** "It aces needle in a haystack at 500k tokens but still mixes up the two contracts."
**Related:** lost in the middle, context window, context rot, recall
**Plain:** A test of whether the AI can find one hidden sentence in a huge text.
**Simple:** Hiding one odd line in a phone book and timing how fast someone spots it.

### visual document retrieval (ColPali)
**Meaning:** Searching documents by embedding images of whole pages with a vision-language model, instead of extracting text first. Tables, charts and layout stay searchable without fragile parsing, but multi-vector page embeddings need more storage.
**Usage:** "Our PDFs are mostly tables, so ColPali on page images beats the OCR pipeline."
**Related:** ColBERT, multimodal RAG, OCR, document parser
**Plain:** Finding a page by how it looks, not only by its extracted text.
**Simple:** Remembering that the figure was in the blue chart at the top right.

### layout-aware parsing (document layout analysis)
**Meaning:** Extracting a document's text together with its structure, such as headings, columns, tables and reading order. Plain extraction often mixes columns and flattens tables, which quietly ruins the chunks built from it.
**Usage:** "Switch to layout-aware parsing, the two-column papers come out interleaved."
**Related:** document parser, OCR, chunking, structured output
**Plain:** Reading a document so that tables and columns stay intact.
**Simple:** Reading a newspaper straight across all columns gives nonsense.

### embedding model migration (re-embedding)
**Meaning:** Switching to another embedding model, which requires embedding the whole corpus again because vectors from different models cannot be compared. Usually a second index is built and tested before queries are moved over.
**Usage:** "New embedding model means re-embedding all 4 million chunks, so build the index in parallel."
**Related:** embedding model, index versioning, cutover, embedding pipeline
**Plain:** If you change how the AI measures meaning, everything has to be measured again.
**Simple:** If half the map is in miles and half in kilometres, distances make no sense.

### exact nearest neighbor search (flat index, brute-force search)
**Meaning:** Comparing the query vector with every stored vector and returning the truly closest ones. A flat index needs no tuning and has perfect recall for its distance measure, but its cost grows with the collection size.
**Usage:** "For five thousand chunks a flat index is plenty, no need for HNSW."
**Related:** approximate nearest neighbor, vector database, cosine similarity, recall
**Plain:** The computer checks every item one by one to find the most similar ones. It never misses, but gets slow with huge collections.
**Simple:** Finding the closest shoe size by trying every pair in the shop.

### relevance score
**Meaning:** A number a retriever or reranker assigns to each result to order it by how well it fits the query. Its scale depends on the method, so scores from keyword search, vector similarity and rerankers can't be compared directly.
**Usage:** "The top hit has a high relevance score but answers a different question, try a reranker."
**Related:** reranking, similarity threshold, BM25, cosine similarity
**Plain:** It is the search system's rating of how well each result matches what you asked.
**Simple:** Judges ranking entries: the points order them, but one contest's points mean nothing in another.

### similarity threshold
**Meaning:** A minimum score a retrieved passage must reach to be used. It keeps weak matches out of the prompt and lets the system admit it found nothing, but the right value depends on the embedding model and must be tested on real queries.
**Usage:** "Raise the similarity threshold, we're stuffing unrelated pages into the prompt."
**Related:** relevance score, no-answer handling, top-k, context precision
**Plain:** It is a cut-off: results that don't match well enough are thrown away instead of being shown to the AI.
**Simple:** A height bar at a ride. Below the line you don't get in, even if the queue is empty.

### inverted index
**Meaning:** A lookup that maps each term to the documents containing it, the basis of keyword search such as BM25. In RAG it catches exact names, codes and rare words that embedding search can miss.
**Usage:** "Add keyword search on an inverted index so part numbers actually match."
**Related:** BM25, hybrid search, tokenization, full-text search
**Plain:** It is a list that says for every word which documents contain it, so searching is fast.
**Simple:** The index at the back of a book: look up a word and get the page numbers.

### parsing PDFs (PDF extraction)
**Meaning:** Getting clean text, reading order and tables out of PDF files so they can be indexed. PDFs describe page layout more than structure, so columns, headers and scans need special handling or OCR.
**Usage:** "The answers are garbled because PDF extraction mixed the two columns."
**Related:** OCR, table extraction, Docling, text splitter
**Plain:** A PDF (Portable Document Format) file mainly records where things sit on a page. Getting the text back in the right order takes work.
**Simple:** Copying text from a two-column newspaper and getting the lines of both columns jumbled together.

### table extraction (table chunking)
**Meaning:** Recovering tables from documents and splitting them so rows keep their meaning, for example by repeating column headers in every chunk and including the caption. A value without its header is useless to a retriever and a model.
**Usage:** "Repeat the header row in each table chunk, otherwise the model guesses what the numbers mean."
**Related:** parsing PDFs, chunking, markdown conversion, metadata
**Plain:** Tables need care when documents are cut up, so each number stays connected to the label that explains it.
**Simple:** A slip saying 42 tells you nothing. A slip saying apples, price in cents, 42 does.

### markdown conversion (HTML to Markdown)
**Meaning:** Turning web pages or documents into Markdown, which keeps headings, lists, links and tables with little markup noise. It saves tokens and gives splitters clear boundaries.
**Usage:** "Convert the help pages to Markdown before chunking, the raw HTML is mostly tags."
**Related:** boilerplate removal, text splitter, token, parsing PDFs
**Plain:** Messy web page code is turned into simple text with a few marks for headings and lists, which AI models read easily.
**Simple:** Rewriting a cluttered flyer as a clean page with a title and bullet points.

### Docling and Unstructured
**Meaning:** Open source tools that convert files such as PDFs, Office documents and HTML into structured elements like titles, paragraphs and tables for indexing. Quality varies by document type, so test them on your own files.
**Usage:** "Run the contracts through Docling and compare the tables with what Unstructured returns."
**Related:** parsing PDFs, table extraction, OCR, markdown conversion
**Plain:** These are free tools that read many kinds of documents and sort their content into headings, text and tables.
**Simple:** A sorter who opens mixed mail and files letters, forms and charts into neat, labeled piles.

### Tesseract
**Meaning:** An open source OCR (optical character recognition) engine that reads text from images in many languages. In document pipelines it handles scanned pages, and accuracy drops with poor scans, unusual layouts and handwriting.
**Usage:** "That PDF is just scans, send the pages through Tesseract first."
**Related:** OCR, parsing PDFs, image preprocessing, vision language model
**Plain:** Tesseract looks at a picture of text, such as a scanned letter, and turns it into text you can search and copy.
**Simple:** Someone retyping a photographed page for you, who makes more mistakes when the photo is blurry.

### boilerplate removal
**Meaning:** Stripping repeated page furniture such as navigation, footers, cookie banners and legal notes before indexing. Otherwise near-identical text fills many chunks and crowds out real content in search results.
**Usage:** "Every hit is our cookie notice, we need boilerplate removal in the crawler."
**Related:** markdown conversion, near-duplicate documents, data cleaning, chunking
**Plain:** The parts that repeat on every page, such as menus, are thrown away so that search only sees the real content.
**Simple:** Tearing the ads out of magazines before filing the articles.

### near-duplicate documents
**Meaning:** Documents that are almost the same, such as old versions or copies with small edits. In retrieval they fill the top results with repeated information, so pipelines detect them with hashing or similarity and keep the current one.
**Usage:** "All five retrieved chunks are the same policy in different versions, dedupe before indexing."
**Related:** deduplication, MinHash, metadata filtering, maximal marginal relevance
**Plain:** Several nearly identical copies of a document take up the places where different useful information should appear.
**Simple:** Asking for five opinions and getting the same person's answer five times with slightly different wording.

### namespace (vector collection, tenant filter)
**Meaning:** A way to separate vectors inside a vector store, called a namespace, collection or partition depending on the product, or done with a tenant field filter. It keeps projects or customers apart and narrows each search.
**Usage:** "Give every customer their own namespace so one tenant's documents never show up for another."
**Related:** vector database, metadata filtering, multi-tenancy, access-aware retrieval
**Plain:** The search storage is split into separate areas, so one group's documents are not mixed with another's.
**Simple:** Lockers in a changing room: same building, but you only open your own.

### access-aware retrieval (permission filtering)
**Meaning:** Retrieval that returns only content the asking user is allowed to read, by filtering on document permissions at search time before anything reaches the model. Permissions must stay synced with the source system, and prompt instructions are no substitute.
**Usage:** "The bot quoted a salary file, so the permission filter has to run in the retriever."
**Related:** access control, metadata filtering, enterprise search, RAG
**Plain:** The AI only gets to see documents that the person asking is allowed to see.
**Simple:** A records clerk checks your badge before fetching a file, rather than fetching it and asking you not to look.

### efSearch and M (HNSW parameters)
**Meaning:** HNSW index settings, with names that vary slightly by library. M limits the links per node in the graph, affecting memory and recall, while efSearch sets how many candidates a query explores, trading speed for recall.
**Usage:** "Recall is low, bump efSearch first since changing M means rebuilding the index."
**Related:** HNSW, approximate nearest neighbor, recall, latency
**Plain:** These are two dials on a fast similarity search: how well connected the stored items are, and how thoroughly each search looks around.
**Simple:** M is how many roads leave each town. efSearch is how many routes you check before choosing.

### Chroma
**Meaning:** An open source vector database with a simple Python interface, often used for prototypes and small RAG apps. It stores embeddings with documents and metadata, runs in-process or as a server, and is also offered as a hosted service.
**Usage:** "Start with Chroma on your laptop, we can pick the production store later."
**Related:** vector database, embeddings, LanceDB, metadata filtering
**Plain:** Chroma is a tool that stores text so you can search it by meaning, and it is quick to set up.
**Simple:** A small filing box you can start using today to find notes that are about similar things.

### LanceDB
**Meaning:** An open source vector database built on the Lance columnar format that can run embedded inside your application on local files or object storage. It handles vector, full-text and filtered search, including multimodal data.
**Usage:** "LanceDB runs inside the app, so there's no database server to operate."
**Related:** vector database, columnar storage, Chroma, object storage
**Plain:** LanceDB lets a program search text or images by meaning while keeping everything in ordinary storage, without a separate server.
**Simple:** A library of your own in your backpack, instead of a trip to a central one for every lookup.

### Elasticsearch (OpenSearch)
**Meaning:** A distributed search engine used as a retrieval store that combines keyword ranking such as BM25 with vector search and metadata filters. OpenSearch is an open source fork of it. Teams often reuse an existing cluster for RAG.
**Usage:** "We already index the docs in Elasticsearch, just add a vector field and run hybrid search."
**Related:** hybrid search, BM25, inverted index, vector database
**Plain:** It is a search system that can find documents both by exact words and by similar meaning.
**Simple:** A librarian who checks the word index and also suggests books on the same topic.

### context precision
**Meaning:** A retrieval metric for how much of the retrieved context is actually relevant, in some tools also rewarding relevant chunks ranked near the top. Low precision means the prompt is full of noise.
**Usage:** "Context precision is poor, try a reranker and send fewer chunks."
**Related:** context recall, reranking, RAG evaluation, top-k
**Plain:** It measures how much of what the search handed to the AI was really useful for the question.
**Simple:** You ask for five pages about refunds and only two are about refunds. The other three are clutter.

### context compression
**Meaning:** Shortening retrieved passages to the parts that matter for the question before prompting, by extracting sentences or summarizing with a model. It saves tokens and reduces noise, but can drop details the answer needed.
**Usage:** "Compress the chunks before the final call, but keep the source IDs."
**Related:** context stuffing, token budget, summarization, reranking
**Plain:** Long search results are trimmed to the useful bits before the AI reads them.
**Simple:** Highlighting the three relevant sentences on a page and passing on only those.

### query decomposition
**Meaning:** Splitting a complex question into smaller sub-questions that are searched separately, in parallel or one after another, and then combined. It helps with comparisons and multi-step questions at the cost of extra model calls.
**Usage:** "Comparing both contracts needs query decomposition, one search per contract."
**Related:** multi-hop retrieval, query rewriting, query routing, agentic RAG
**Plain:** A big question is broken into small ones, each is looked up, and the answers are put together.
**Simple:** To plan a trip, you check flights, hotels and weather separately instead of searching for everything at once.

### query routing
**Meaning:** Deciding which index, database, tool or search method should handle a question, using rules, a classifier or a language model. A wrong route means the right information is never looked at.
**Usage:** "Route order status questions to the database and policy questions to the document index."
**Related:** query decomposition, intent classification, tool calling, agentic RAG
**Plain:** The system first decides where to look, and then searches there.
**Simple:** A receptionist sending billing questions to accounts and broken laptops to IT support.

### self-query retrieval (natural language to filter)
**Meaning:** Having a language model turn a question into a search query plus structured metadata filters, such as a year or document type. Filters must be validated against the real fields, and permissions must never depend on the model.
**Usage:** "Self-query should turn reports from 2024 into a year filter, not just a similarity search."
**Related:** metadata filtering, query rewriting, structured output, filtered vector search
**Plain:** The AI reads your everyday question and works out which search settings, such as the date range, it implies.
**Simple:** You say cheap red shoes under 50, and the shop sets the color and price filters for you.

### corrective RAG (self-RAG)
**Meaning:** Patterns in which the system judges retrieved passages or its own draft and, if they are weak, rewrites the query, searches again or uses another source. Corrective RAG and Self-RAG are distinct research methods with this shared idea.
**Usage:** "Add a corrective step that retries with a rewritten query when all chunks score poorly."
**Related:** agentic RAG, query rewriting, groundedness, reranking
**Plain:** The AI checks whether what it found is good enough and looks again if not. RAG means answering with the help of looked-up documents.
**Simple:** A student who sees that the first book doesn't answer the question and goes back for a better one.

### no-answer handling (I don't know response)
**Meaning:** Designing a RAG system to say it found no answer when retrieval is weak or the sources don't cover the question, instead of guessing. It needs clear instructions, score checks and test questions that have no answer in the data.
**Usage:** "Add unanswerable questions to the eval set, the bot currently invents a return policy."
**Related:** hallucination, similarity threshold, groundedness, guardrails
**Plain:** When the documents don't contain the answer, the AI should honestly say so rather than make something up.
**Simple:** A shop assistant who says I'm not sure, let me check, instead of guessing your warranty terms.

### conflicting sources
**Meaning:** The case where retrieved documents disagree, often because of outdated versions or different scopes. A good system uses dates and source authority to prefer one, or presents the disagreement with citations instead of blending the claims.
**Usage:** "Two handbooks give different notice periods, so show both with their dates."
**Related:** metadata filtering, citation, groundedness, near-duplicate documents
**Plain:** Sometimes the documents the AI finds say different things, and the answer should make that visible.
**Simple:** Two timetables at a bus stop show different times. A helpful person says so and points out which is newer.

### RAG poisoning (knowledge base poisoning)
**Meaning:** An attack where misleading or instruction-carrying content is planted in sources a RAG system indexes, so it gets retrieved and shapes answers. Defenses include controlling who can add content, tracking provenance, scanning ingested text and reviewing unusual answers.
**Usage:** "Anyone can edit that wiki space, which makes it an easy route for RAG poisoning."
**Related:** prompt injection, data provenance, access control, data poisoning
**Plain:** Someone slips false or manipulative text into the documents an AI looks things up in, so its answers go wrong.
**Simple:** A fake notice pinned on the office board: people who trust the board will repeat what it says.

### chat with PDF (document Q&A)
**Meaning:** An app where users upload documents and ask questions about them. Short files can go into the prompt directly, longer ones are parsed, chunked and retrieved. It is a common first RAG project, and parsing quality often limits it.
**Usage:** "Our first prototype is chat with PDF for the product manuals, with page citations."
**Related:** RAG, parsing PDFs, text splitter, citation
**Plain:** You upload a document and ask it questions, and the AI answers using what is written inside.
**Simple:** Asking a helper who has your washing machine manual what error light three means.

### enterprise search
**Meaning:** One search across a company's tools, such as wikis, drives, tickets and chat, through connectors that sync content and permissions. With language models it often returns a cited answer in addition to a list of results.
**Usage:** "Enterprise search has to respect each source's permissions, or nobody will let us connect it."
**Related:** access-aware retrieval, connector, RAG, hybrid search
**Plain:** One search box looks through all of a company's systems and shows only what you are allowed to see.
**Simple:** Instead of checking email, shared folders and the wiki one by one, you ask once.

### ontology (taxonomy)
**Meaning:** An agreed model of a domain's concepts and how they relate. A taxonomy is the simpler hierarchy of categories. In retrieval and knowledge graphs they give consistent labels, link synonyms and support filtering.
**Usage:** "Map the product names to one ontology first, or the graph will hold five copies of each."
**Related:** knowledge graph, metadata, entity extraction, GraphRAG
**Plain:** It is a shared rulebook saying which kinds of things exist in a subject and how they are connected.
**Simple:** A family tree with labels: a poodle is a dog, a dog is a pet, and a pet has an owner.

### community summary
**Meaning:** In graph-based retrieval such as GraphRAG, a model-written summary of a cluster of closely connected entities, created during indexing. It helps answer broad questions about themes across many documents, at extra indexing cost.
**Usage:** "Use community summaries for the overview questions, plain chunks miss the big picture."
**Related:** GraphRAG, knowledge graph, community detection, summarization
**Plain:** The system groups closely linked people or topics and writes a short description of each group in advance.
**Simple:** A short profile of each club at a school, ready before anyone asks what students are interested in.

### vectorless RAG (tree index, page index)
**Meaning:** Retrieval without embeddings, where a model navigates an outline or tree of section titles and summaries and opens the parts that look relevant. It suits long, well-structured documents but costs more model calls per query.
**Usage:** "For the regulation PDFs, vectorless RAG over the section tree works better than similarity search."
**Related:** RAG, agentic search, hierarchical index, context window
**Plain:** Instead of searching by similarity, the AI reads the table of contents and decides which chapter to open.
**Simple:** Finding tax rules by checking the contents page, then the right chapter, then the right paragraph.

### CRAG and BEIR (retrieval benchmarks)
**Meaning:** Public test sets for retrieval systems. BEIR measures search ranking across datasets from different domains, while CRAG, the Comprehensive RAG Benchmark, tests factual question answering with retrieval. Strong scores don't guarantee good results on your own data.
**Usage:** "That embedding model does well on BEIR, but run our own queries before switching."
**Related:** RAG evaluation, recall, embedding model, benchmark
**Plain:** These are shared exams that show how well systems find information and answer questions with it.
**Simple:** A driving test shows basic skill, but not how someone copes with your narrow street.

### hit rate
**Meaning:** The share of test queries for which at least one correct document appears in the top k retrieved results. It is a simple first retrieval metric that ignores how high the hit ranks and whether other relevant documents were missed.
**Usage:** "Hit rate at five went up after we added keyword search."
**Related:** recall at k, mean reciprocal rank, RAG evaluation, top-k
**Plain:** Out of all test questions, it shows how often the search found at least one right document.
**Simple:** You search for your keys in three places each morning. On 9 of 10 days they are in one of them.

### instruction-tuned embeddings (query and passage prefix)
**Meaning:** Embedding models trained to expect a short instruction or prefix that says whether the text is a query or a passage, or what the task is. Omitting or mixing up the prefixes can noticeably lower retrieval quality.
**Usage:** "Search got worse because we forgot the query prefix the model card asks for."
**Related:** embedding model, model card, semantic search, asymmetric search
**Plain:** Some models need a little label in front of each text, telling them whether it is a question or a document.
**Simple:** Marking envelopes question or answer before sorting, so each goes into the right tray.

### question-answer pair generation (synthetic eval questions)
**Meaning:** Using a language model to write questions and reference answers from your own documents, to build a test set for retrieval and RAG. Generated questions tend to be too close to the source wording, so review a sample and add real user queries.
**Usage:** "Generate two questions per chunk, then throw out the ones that quote the text word for word."
**Related:** golden dataset, synthetic data, RAG evaluation, hit rate
**Plain:** An AI writes practice questions from your documents so you can check whether the system finds the right answers.
**Simple:** Making flashcards from a textbook to test yourself, after removing the ones that give the answer away.
