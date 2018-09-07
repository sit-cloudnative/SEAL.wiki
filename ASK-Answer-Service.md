## ASK Answer Service

**prefix :** ``` /ask_answers ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{ask_answer_id}    |
| Input  |    -    |
| Output |``` { id : int, ask_question_id : int, user_id : String, answer : String, created_at : String, updated_at : String } ```|

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /ask_question/{ask_question_id}    |
| Input  |    -    |
| Output |``` [{ id : int, ask_question_id : int, user_id : String, answer : String, created_at : String, updated_at : String }] ```|

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /    |
| Input  |    -    |
| Output |``` { ask_question_id : int, user_id : String, answer : String} ```|

| Label  |  Value  |
|--------|---------|
| Method |   PUT   |
| Route  |    /{ask_answer_id}    |
| Input  |    -    |
| Output |``` { ask_question_id : int, user_id : String, answer : String} ```|

| Label  |  Value  |
|--------|---------|
| Method |   DELETE   |
| Route  |    /{ask_answer_id}    |
| Input  |    Path Variable : ask_answer_id : int    |
| Output |``` Boolean ```|