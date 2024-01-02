DOMAIN: http://localhost:3000/

BASE URI: `/api/v1`

# Message Box
List:
- 001 - POST /messages

## 001 - POST /messages
HTTP Request: `POST /messages`

Parameters: none

Request Body:
```
{
  "userInput": "userInput"
}
```


Response Example:
```json
  {
    "id": 102,
    "content": "Hello, how are you?",
    "createdTime": 723648168743,
  },
```
