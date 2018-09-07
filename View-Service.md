## View Service

**prefix :** ```/views```

| Label  |  Value  |
|--------|---------|
| Method | GET |
| Route | /video/{video_id}/count |
| Input | Path Variable : ```video_id: String``` |
| Output | ```int``` |
| Method | GET |
| Route | /user/{user_id} |
| Input | Path Variable : ```user_id: String``` |
| Output | ```[{video_id: int, time: String, created_at: String, updated_at: String}]``` |
| Method | Get |
| Route | /user/{user_id}/video/{video_id} |
| Input | Path Variable : ```user_id: String, video_id: String``` |
| Output | ```{video_id: int, time: String, created_at: String, updated_at: String}``` |
| Method | POST |
| Route | / |
| Input | Body : ```{user_id: String, video_id: int, time: String}``` |
| Output | ```{id: int, user_id: String, video_id: int, time: String, created_at: String, updated_at: String}``` |