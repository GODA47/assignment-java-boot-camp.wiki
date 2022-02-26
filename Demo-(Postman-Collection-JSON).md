[User Login and myPage](https://www.postman.com/collections/3efcea47b6888d5d58ba)

URL | Method |  Header | Body |
---|---|---|---
`/login`| POST  |  `Content-Type: application/json`| `{"username":"GODA", "password":"1234"}`
`/user/myPage`| GET| `Content-Type: application/json`  `Authorization: {{access_token}}`  | 

** the access_token for user `GODA` is `1`

[Product Keyword Search and Product info page](https://www.getpostman.com/collections/9e6fdccdbf7c55225f17)

URL | Method | Header 
---|---|---
`/search?keyword=Adidas`| GET |`Content-Type: application/json` 
`/product/2`| GET |`Content-Type: application/json`  