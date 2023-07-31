> 댓글 키워드 검색 GET /search/comment
- request
  - id(String): videoId or channelId
  - type(String): video or channel 명시
  - includeKeyword(String): 검색할 키워드 (선택)
  - excludeKeyword(String): 검색에서 제외할 키워드 (선택)
- response
<img width="597" alt="image" src="https://github.com/youtube-comment-search/wiki/assets/99947893/cbd33b1e-c0e0-4202-bbe8-23f277e8e5b4">

- example value
```json
[
  {
    "authorDisplayName": "우엉",
    "authorChannelId": "UCVV5B0kENNzDh3HtktlrzaA",
    "publishedAt": "2023-07-30T15:51:47Z",
    "likeCount": 0,
    "textOriginal": "귀신이 건강 생각해준거네~ 착해라😢",
    "textDisplay": "귀신이 건강 생각해준거네~ 착해라😢"
  },
  {
    "authorDisplayName": "김정옥",
    "authorChannelId": "UC1NyMPohXv_JQgbOPGU0TDQ",
    "publishedAt": "2023-07-29T04:44:12Z",
    "likeCount": 1,
    "textOriginal": "시바견귀신:안먹어 시바",
    "textDisplay": "시바견귀신:안먹어 시바"
  }
]
```