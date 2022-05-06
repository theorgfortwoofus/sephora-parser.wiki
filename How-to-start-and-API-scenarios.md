# How to start?

To start this application you need to start docker compose by command:

`docker-compose up`


# API scenarios  

## User registration
First user needs to register himself.

`POST /user/registration`

You should pass JSON in the following format

`{
"name": "string",
"phone_number": "string"
}`

## Subscribe to product

`POST /subscription/subscribe_to_product`

You should pass JSON in the following format

`{
"phone_number": "string",
"url": string
}`

## Unsubscribe

`POST /subscription/unsubscribe_product`

You should pass JSON in the following format

`{
"product_id": int,
"user_id": int
}`

## Show all information about all subscribed products

`POST /subscription/all_subscribed_products_with_details`

You should pass JSON in the following format

`{
"phone_number": "string"
}`

## Show id of the subscribed products

`POST /subscription/all_subscribed_products_without_details`

You should pass JSON in the following format

`{
"phone_number": "string"
}`

## Delete user

`POST /user/delete_user`

You should pass JSON in the following format

`{
"user_id": int
}`
