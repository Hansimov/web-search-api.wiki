Terminology
- **question**: Original user input or prompt
- **query**: Input text for search engine

# `/question_to_queries` <sup>(Require LLM)</sup>

<details open>
<summary>
<b>Description: Utilize LLM to understand user's question and instructions, then break to search-engine queries.</b>
</summary>

## Input

```js
{
    "question": "...",  // str
    "endpoint": "...",  // str (optional), llm endpoint to generate queries
    "api_key": "...",   // auth (optional), api key of llm endpoint
    "prompt": "..."     // str (optional), prompt to generate queries json
}
```

## Output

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

</details>

# `/queries_to_search_results` <sup>(Require Web Connectivity)</sup>

<details open>
<summary>
<b>Description: Search web by query (keywords).</b>
</summary>

## Input

```js
{
    "queries": ["...", ...], // list[str]
    "results_num": 5, // int (optional), num of search results
    "safe": false,  // bool (optional), safe search
    "types":["web", "image", "video", "news"], // list[str], default value is ["web"]
}
```

## Output

```js
[
    {
        "query": "...", // str
        "query_results": [
            {
                "site": "...",     // str
                "title": "...",    // str
                "url": "...",      // str
                "abstract": "...", // str
                "text": "...",     // str, extracted text of webpage
                "index": 0,        // int
                "type": "web"      // str
            },
            ...
        ],
        "related_questions": [
            "...",  // str
        ]
    },
    ...
]
```

</details>

# `/search_results_to_retrievals` <sup>(Require Embedding)</sup>

<details open>
<summary>
<b>Description: Retrieve and extract related texts of query with embedding similarity ranking.</b>
</summary>

## Input

> Similar to output schema of `/queries_to_search_results`

```js
{
    "query": "...", // str
    "query_results": [
        {
            "site": "...",     // str (optional)
            "title": "...",    // str (optional)
            "url": "...",      // str (optional)
            "abstract": "...", // str (optional)
            "text": "...",     // str
            "index": 0,        // int
            "type": "web"      // str (optional)
        },
        ...
    ],
    "related_questions": [
        "...",  // str
    ],
    "token_limit": 8192, // int (optional), limit of total token count of returned retrievals
    "top_k": 20          // int (optional), limit of count of retrieval nodes or text chunks
}
```

## Output

```js
{
    "query": "...", // str
    "retrievals": [
        {
            "meta": {
                "site": "...",     // str (optional)
                "title": "...",    // str (optional)
                "url": "...",      // str (optional)
                "abstract": "...", // str (optional)
                "index": ...,      // int
                "type": "web",     // str (optional)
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

</details>


# `/retrievals_to_context`

<details open>
<summary>
<b>Description: Convert retrieved document nodes to single string as LLM chat context.</b>
</summary>

## Input

> Same with output schema of `/search_results_to_retrievals`

```js
{
    "query": "...", // str
    "retrievals": [
        {
            "meta": {
                "site": "...",     // str (optional)
                "title": "...",    // str (optional)
                "url": "...",      // str (optional)
                "abstract": "...", // str (optional)
                "index": ...,      // int
                "type": "web",     // str (optional)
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

## Output

```js
{
    "context": ...  // str
}
```

</details>

# `/question_to_context` <sup>(Require LLM, Web Connectivity and Embedding)</sup>

<details open>
<summary>
<b>Description: Combination of above all (`/question_to_queries`, `/search_query`, `/retrieve_from_search_results`, `retrievals_to_context`).</b>
</summary>

## Input
> Same with input schema of `/question_to_queries`

```js
{
    "question": "...",  // str
    "endpoint": "...",  // str (optional), llm endpoint to generate queries
    "api_key": "...",   // auth (optional), api key of llm endpoint
    "prompt": "..."     // str (optional), prompt to generate queries json
}
```

## Output

> Same with output schema of `/retrievals_to_context`

```js
{
    "context": ...  // str
}
```

</details>