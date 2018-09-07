## Report Video Service

**prefix :** ``` /report_videos ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : int, video_id : int, message : String, created_at : String, updated_at : String }] ```|

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{report_video_id}    |
| Input  |    -    |
| Output |``` { id : int, video_id : int, message : String, created_at : String, updated_at : String } ```|

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /video/{video_id}    |
| Input  |    -    |
| Output |``` [{ id : int, video_id : int, message : String, created_at : String, updated_at : String }] ```|

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /    |
| Input  |    -    |
| Output |``` { video_id : int, message : String } ```|

| Label  |  Value  |
|--------|---------|
| Method |   PUT   |
| Route  |    /{report_video_id}    |
| Input  |    -    |
| Output |``` { video_id : int, message : String } ```|

| Label  |  Value  |
|--------|---------|
| Method |   DELETE   |
| Route  |    /{report_video_id}    |
| Input  |    Path Variable : {report_video_id}    |
| Output |``` Boolean ```|