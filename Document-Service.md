## Document Service

**prefix :** ```/documents```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route | /subject/{subject_id} |
| Input | Path Variable : ```subject_id: String``` |
| Output | ```[{id: int, subject_id: int, path: String, created_at: String, updated_at: String}]``` |
| Method | POST |
| Route | / |
| Input | Body : ```{subject_id: int, path: String}``` |
| Output | ```{subject_id: int, path: String}``` |
| Method | DELETE |
| Route | /{document_id} |
| Input | Path Variable : ```document_id: String``` |
| Output | ```boolean``` |