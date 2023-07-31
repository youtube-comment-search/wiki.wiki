> 채널, 영상 감색 GET /search/channel-video
- request
  - query(String): 채널 이름 or 영상 제목
- response
<img width="530" alt="image" src="https://github.com/youtube-comment-search/wiki/assets/99947893/8e202e66-45f6-4d93-b5dc-5ec8848bb94b">
<img width="535" alt="image" src="https://github.com/youtube-comment-search/wiki/assets/99947893/38e417e9-e135-4e11-84ec-c2ef0dcc59d8">

에러메시지는 동기 비동기로 수정하면서 삭제 예정

- example value
```json
{
  "errorMessage": null,
  "videos": [
    {
      "kind": "youtube#video",
      "videoId": "y1ahyT9Gank",
      "title": "이거 어떻게 하는거에요",
      "channelId": "UCIPSyiBBm9VtWGj-Q7trkKw",
      "channelTitle": "SUNBA선바",
      "thumbnailsDefaultUrl": "https://i.ytimg.com/vi/y1ahyT9Gank/default.jpg",
      "thumbnailsDefaultWidth": 120,
      "thumbnailsDefaultHeight": 180,
      "thumbnailsMediumUrl": "https://i.ytimg.com/vi/y1ahyT9Gank/mqdefault.jpg",
      "thumbnailsMediumWidth": 320,
      "thumbnailsMediumHeight": 0,
      "thumbnailsHighUrl": "https://i.ytimg.com/vi/y1ahyT9Gank/hqdefault.jpg",
      "thumbnailsHighWidth": 480,
      "thumbnailsHighHeight": 360
    },
    {
      "kind": "youtube#video",
      "videoId": "vMdAhnV5nYo",
      "title": "*시청주의* 쓰르라미 울 적에를 견딜 수 있을 까나...? 까나...?",
      "channelId": "UCIPSyiBBm9VtWGj-Q7trkKw",
      "channelTitle": "SUNBA선바",
      "thumbnailsDefaultUrl": "https://i.ytimg.com/vi/vMdAhnV5nYo/default.jpg",
      "thumbnailsDefaultWidth": 120,
      "thumbnailsDefaultHeight": 180,
      "thumbnailsMediumUrl": "https://i.ytimg.com/vi/vMdAhnV5nYo/mqdefault.jpg",
      "thumbnailsMediumWidth": 320,
      "thumbnailsMediumHeight": 0,
      "thumbnailsHighUrl": "https://i.ytimg.com/vi/vMdAhnV5nYo/hqdefault.jpg",
      "thumbnailsHighWidth": 480,
      "thumbnailsHighHeight": 360
    },
    {
      "kind": "youtube#video",
      "videoId": "xaHuuawF8BI",
      "title": "선바스트리밍 20230722 쓰르라미울적에(시청주의)",
      "channelId": "UCave0SyDDkDTMoqql8UlBqQ",
      "channelTitle": "선바 스트리밍 다시보기",
      "thumbnailsDefaultUrl": "https://i.ytimg.com/vi/xaHuuawF8BI/default.jpg",
      "thumbnailsDefaultWidth": 120,
      "thumbnailsDefaultHeight": 180,
      "thumbnailsMediumUrl": "https://i.ytimg.com/vi/xaHuuawF8BI/mqdefault.jpg",
      "thumbnailsMediumWidth": 320,
      "thumbnailsMediumHeight": 0,
      "thumbnailsHighUrl": "https://i.ytimg.com/vi/xaHuuawF8BI/hqdefault.jpg",
      "thumbnailsHighWidth": 480,
      "thumbnailsHighHeight": 360
    }
  ],
  "channels": [
    {
      "kind": "youtube#channel",
      "title": "SUNBA선바",
      "channelId": "UCIPSyiBBm9VtWGj-Q7trkKw",
      "description": "안녕! 내이름은 선바!",
      "thumbnailsDefaultUrl": "https://yt3.ggpht.com/ytc/AOPolaQH403xnTCkKP4e4axy0uXzXJ_Cvmp8No7dpCRT_Q=s88-c-k-c0xffffffff-no-rj-mo",
      "thumbnailsMediumUrl": "https://yt3.ggpht.com/ytc/AOPolaQH403xnTCkKP4e4axy0uXzXJ_Cvmp8No7dpCRT_Q=s240-c-k-c0xffffffff-no-rj-mo",
      "thumbnailsHighUrl": "https://yt3.ggpht.com/ytc/AOPolaQH403xnTCkKP4e4axy0uXzXJ_Cvmp8No7dpCRT_Q=s800-c-k-c0xffffffff-no-rj-mo"
    },
    {
      "kind": "youtube#channel",
      "title": "선바 스트리밍 다시보기",
      "channelId": "UCave0SyDDkDTMoqql8UlBqQ",
      "description": "선바 스트리밍 영상이 올라오는 채널입니다. 풀방송 좋아~",
      "thumbnailsDefaultUrl": "https://yt3.ggpht.com/ytc/AOPolaTli38M_j8SdX7oWTItiKYKwC3UzzncgzAyWGaN3g=s88-c-k-c0xffffffff-no-rj-mo",
      "thumbnailsMediumUrl": "https://yt3.ggpht.com/ytc/AOPolaTli38M_j8SdX7oWTItiKYKwC3UzzncgzAyWGaN3g=s240-c-k-c0xffffffff-no-rj-mo",
      "thumbnailsHighUrl": "https://yt3.ggpht.com/ytc/AOPolaTli38M_j8SdX7oWTItiKYKwC3UzzncgzAyWGaN3g=s800-c-k-c0xffffffff-no-rj-mo"
    }
  ]
}
```