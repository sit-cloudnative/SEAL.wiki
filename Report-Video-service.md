## Report Video Service

**prefix :** ``` /report_videos ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : int, video_id : int, message : String, created_at : String, updated_at : String }] ```|
||
| Method |   GET   |
| Route  |    /{report_video_id}    |
| Input  |    Path Variable : ```report_video_id : String```    |
| Output |``` { id : int, video_id : int, message : String, created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /video/{video_id}    |
| Input  |    Path Variable : ```video_id : String```    |
| Output |``` [{ id : int, video_id : int, message : String, created_at : String, updated_at : String }] ```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ```{video_id : int, message : String}```    |
| Output |``` { id : int, video_id : int, message : String, created_at : String, updated_at : String } ```|
| Method |   PUT   |
| Route  |    /{report_video_id}    |
| Input  |    Path Variable : ```report_video_id: String```    |
| | Body : ```{video_id : int, message : String}``` |
| Output |``` { id : int, video_id : int, message : String, created_at : String, updated_at : String } ```|
| Method |   DELETE   |
| Route  |    /{report_video_id}    |
| Input  |    Path Variable : ```report_video_id: String```    |
| Output |``` bool ```|