Terminology:
- **question**: Original user input or prompt
- **query**: Input text for search engine


# `/question_to_queries`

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

# `/queries_to_search_results`

<details open>
<summary>
<b>Description: Search web by query (keywords).</b>
</summary>

## Input

```js
{
    "queries": ["...", ...], // list[str]
    "results_num": 5, // int
    "safe": false,  // bool
    "types":["web", "image", "video", "news"], // list[str]
}
```

## Output

```js
[
    {
        "query": "...", // str
        "search_results": [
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
    },
    ...
]
```

</details>

# `/search_results_to_retrievals`

<details open>
<summary>
<b>Description: Retrieve and extract related texts of query with embedding similarity ranking.</b>
</summary>

## Input

> Similar to output schema of `/search_by_query`

```js
{
    "query": "...", // str
    "search_results": [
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

## Output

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

</details>


# `/retrievals_to_context`

<details open>
<summary>
<b>Description: Convert retrieval nodes to single string as llm chat context.</b>
</summary>

## Input

> Same with output schema of `/retrieve_from_search_results`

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

## Output

```js
{
    "context": ...  // str
}
```


# `/question_to_context`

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

> 

```js

```

</details>