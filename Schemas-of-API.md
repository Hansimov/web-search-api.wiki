Terminology:
- **question**: Original user input or prompt
- **query**: Input text for search engine

## `/search_by_query`

**Description: Search web by query (keywords).**

Input Schema:

```js
{
    "query": "...",   // str
    "results_num": 5, // int
    "safe": false,    // bool
    "types":["web", "image", "video", "news"], // list[str]
}
```

Output Schema:

```js
{
    "query": "...", // str
    "results": [
        {
            "site": "...",     // str
            "title": "...",    // str
            "url": "...",      // str
            "abstract": "...", // str
            "text": "...",     // str
            "index": 0,        // int
            "type": "web"      // str
        },
        ...
    ]
}
```

## `/question_to_queries`:

**Description: Utilize LLM to understand user's question and instructions, then break to search-engine queries.**

Input Schema:

```js
{
    "question": "..."   // str
}
```

Output Schema:


```js
{
    "question": "..."   // str
    "analysis": "..." // str, user question intension recognition and understanding
    "need_search": true, // bool
    "queries": [
        "...", // str
        ...
    ]
}
```

## `/retrieve_from_search_results`:

**Description: Retrieve and extract related texts of query with embedding similarity ranking.**

Input Schema: (Similar to output schema of `/search`)

```js
{
    "query": "...", // str
    "results": [
        {
            "site": "...",     // str
            "title": "...",    // str
            "url": "...",      // str
            "abstract": "...", // str
            "text": "...",     // str
            "index": 0,        // int
            "type": "web"      // str
        },
        ...
    ],
    "token_limit": ..., // int, limit of total token count of returned retrievals
    "top_k": ... // int, limit of count of retrieval nodes or text chunks
}
```

Output Schema:

```js
{
    "query": "...", // str
    "retrievals": [
        {
            "meta": {
                "site": "...",     // str
                "title": "...",    // str
                "url": "...",      // str
                "abstract": "...", // str
                "index": ...,      // int
                "type": "web",     // str
                "node_count": ...  // int
            },
            "nodes": [
                {
                    "node_text": "...",     // str
                    "node_idx": ...,        // int
                    "query_similarity": ... // float
                },
                ...
            ]
        },
        ...
    ]
}
```

## `/question_to_references`:

**Description: Search web references for question, and return prompt. (Combination of `/question_to_queries`, `/search`, `/retrieve`).**

Input Schema: (Same with input schema of `/question_to_queries`)

```js
{
    "question": "..."   // str
}
```

Output Schema:

```js

```
