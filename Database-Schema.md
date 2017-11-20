## DB Schema
### Users
| Col Name      | type     | allow null? | uniq? |
| ------------- |:--------:| :----------:|-------|
| username      | string   | false       | true |
| password_digest |string  | false       | true |
| session_token | string   | false       | true |
| img_url       | string   | true        | ? |

