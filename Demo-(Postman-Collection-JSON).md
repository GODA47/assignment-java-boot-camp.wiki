[User Login and myPage](https://www.postman.com/collections/3efcea47b6888d5d58ba)

URL | Method |  Header | Body |
---|---|---|---
`/login`| POST  |  `Content-Type: application/json`| `{"username":"GODA", "password":"1234"}`
`/user/myPage`| GET| `Content-Type: application/json` `Authorization: {{access_token}}`  | 

** the access_token for user `GODA` is `1`

[Product Keyword Search and Product info page](https://www.getpostman.com/collections/9e6fdccdbf7c55225f17)

URL | Method | Header 
---|---|---
`/search?keyword=Adidas`| GET |`Content-Type: application/json` 
`/product/2`| GET |`Content-Type: application/json` 

[Add Product to Cart and View Cart Summary](https://www.getpostman.com/collections/53218fe6c5afc2ef4f74)
 URL | Method | Header | Body
---|---|--- |---
`/cart/add`| POST |`Content-Type: application/json` `Authorization: 1` | `{"productId":2 , "quantity":2}`
`/cart/add`| POST |`Content-Type: application/json` `Authorization: 1` | `{"productId":1 , "quantity":3}`
`/cart`| GET |`Content-Type: application/json` `Authorization: 1` | 