## DB Schema
### Users
| Col Name      | type     | allow null? | uniq? |
| ------------- |:--------:| :----------:|-------|
| username      | string   | false       | true |
| password_digest |string  | false       | true |
| session_token | string   | false       | true |
| img_url       | string   | true        | ? |

### Photos
| Col Name   | type   | allow null? | uniq? |
| ---------- |:-------:|:----------:|------|
| user_id    | int     | false     | false  |
| img_url    | string  | false    | true   |
| title      |string  | false      | true |
| subtitle   | string   | false     | false |
