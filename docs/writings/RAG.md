## Bi-Encoder and Cross-Encoder

*Dec 06th, 2026*

## What is RAG?

RAG - Retrival Augmented Generation. A user asks a question, the system converts that question into a embedding, then it searches the vector database, retreive the top documents, and sends all of them to the LLM. Done. Simple. But there is a problem. This is not how most of production RAG system actually work. In production, there is another step hiding between retrieval and the LLM. There are two kinds of different models involved in the retrieval. A **Bi-Encoder** and **Cross-Encoder**. They are both transformer models but they do completely different jobs. Understanding those things that seperates I know RAG and I know how production RAG works.

## Ingestion Pipeline

```mermaid
flowchart LR
    subgraph ING["Ingestion (offline)"]
        direction LR
        A1[PDFs / Docs] --> B
        A2[Web pages] --> B
        A3[Databases / APIs] --> B
        B[Load and parse] --> C[Clean and normalize]
        C --> D[Chunk<br/>size + overlap]
        D --> E[Attach metadata]
        E --> F[Bi-encoder<br/>embed each chunk]
    end

    subgraph STORE["Storage"]
        G[(Vector store)]
        H[(Metadata / doc store)]
    end

    subgraph QRY["Query (online)"]
        direction LR
        Q[User query] --> QE[Bi-encoder<br/>embed query]
        QE --> R[Retrieve top-k<br/>vector similarity]
        R --> RR[Cross-encoder<br/>rerank query + chunk pairs]
        subgraph SC["Relevance score per pair (sorted high to low)"]
            direction TB
            S1[Chunk 1<br/>score 0.94]
            S2[Chunk 2<br/>score 0.81]
            S3[Chunk 3<br/>score 0.47]
            SN[Chunk n<br/>score ...]
            S1 ~~~ S2 ~~~ S3 ~~~ SN
        end
        RR --> SC
        SC -->|keep top-n| P[Build prompt<br/>query + context]
        P --> L[LLM]
        L --> ANS[Answer + citations]
    end

    F -->|vectors| G
    E -->|text + metadata| H
    G -. chunk ID .- H
    G ==> R
    H ==> RR

    classDef bi fill:#E1F5EE,stroke:#0F6E56,color:#085041
    classDef cross fill:#FAECE7,stroke:#993C1D,color:#712B13
    class F,QE bi
    class RR cross
```



## Bi-Encoder
Bi-Encoder is the model.

- Ingestion side: It turns every chunk into a vector, which is stored in the vector store.
- Query side: It turns the user's question into a vector with the same model.


They are the same model used twice. The two vectors never interact inside the model. They are only compared afterward, by the Retrieve top-k: vector similarity step. That is the defining trait of a bi-encoder: query and document are encoded separately, so the document vectors can be precomputed and searched fast.

Note that same embeddig model here is very important. Each embedding model learns its own vector space, and vectors only mean something relative to the space they came from.
Two models differ in several ways, so their vectors can't be compared:
- Different coordinates: dimension 5 in model A has no relation to dimension 5 in model B. Even a rotation of the same space would break the dot product.
- Different dimensionality: a 768-dim query vector can't be compared with 1536-dim chunk vectors at all. The search would error out.
- Different geometry: "cat" and "kitten" are close in a given model's space because that model was trained to put them there. Another model puts them somewhere else, so similarity scores between the two spaces are essentially random noise.

If you embed chunks with model A and the query with model B, the search still returns top-k results. But they're effectively arbitrary, with no error to warn you.

In practice:

- Store the model name and version alongside the index.
- If you change the embedding model, re-embed and re-index the whole corpus. You can't mix old and new vectors.
- Models with asymmetric query and document prefixes, such as E5 and BGE, need the same model for both sides, plus the right prefix on each.

The cross-encoder doesn't have this constraint, because it reads raw text rather than vectors. That's why you can swap rerankers freely, but not embedding models.



## Cross-Encoder
Cross-Encoder typically used in a `re-ranking` step after the initial retrieval. Instead of like Bi-Encoder processing query and a document seperately, Cross-Encoder reads the query and a chunk together in a single pass and sends them `[query + chunk]` through an emebdding model simultaneously, and it outputs a single relevance or similarity score (often a number between 0 and 1, or a logit/classification score) for a pair of texts processed together. Unlike a bi-encoder, it does not output standalone vector embeddings for individual texts. 

This allows every token in a document to interact with every token in the query through a `cross-attention` mechanism. By enabling these token-level interactions, a Cross-Encoder can produce a much more accurate relevance score. This ensures that the most pertinent information is ranked at the top of the list for the LLM to use as context. Because of this, Cross-Encoder is too slow to run over the whole corpus. That's why it only reranks the top-k results. 

Here is the question, why does the re-ranking matter?
Re-ranking matters for a few reasons:
- **The first pass is rough.** The bi-encoder squeezes the query and each chunk into separate vectors, so similarity means "topically close", not "actually answers the question". A chunk about the same subject can outrank the one that contains the answer.
- **The cross-encoder reads both together.** It catches negation, exact constraints and what is really being asked, so its score is much closer to true relevance.
- **The LLM only sees the top-n.** If the best chunk is ranked 7th and you pass 5, the answer is missing. Re-ranking moves it up.
- **Less noise, lower cost.** Retrieve a wide top-k (say 50) cheaply for recall, then send only the best few to the LLM. Irrelevant chunks distract the model and can cause hallucinations, and a smaller prompt is cheaper.

The design is two stages: a fast bi-encoder for recall, then a slower cross-encoder on only the top-k for precision.


## Vector Store
The vector store (vector database) does the `top-k vector similarity`. 
1. The bi-encoder turns the query into a vector.
2. The vector store compares that vector against the stored chunk vectors with a similarity metric, usually cosine similarity or dot product.
3. It returns the k closest chunks.

At scale, the store doesn't compare against every vector. It uses an approximate nearest neighbor (ANN) index such as HNSW, IVF or Google's ScaNN, which is much faster and very slightly less exact. Examples are Pinecone, Weaviate, Qdrant, pgvector and FAISS. Managed databases also offer it, for example Google Cloud Spanner, AlloyDB and BigQuery (ScaNN-based). It's plain math over precomputed vectors, which is why it's fast.





