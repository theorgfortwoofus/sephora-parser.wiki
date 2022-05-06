# How to start?

To start this application you need to start docker compose by command:

`docker-compose up`


# API scenarios  

## User registration
First user needs to register himself.

```
curl -i -X POST  -H "Content-Type: application/json" -d '{"name": string, "phone_number": string}' 127.0.0.1:8000/user/registration
```

You should pass JSON in the following format

```
{  
"name": string,  
"phone_number": string  
}
```

## Subscribe to product

```
curl -i -X POST  -H "Content-Type: application/json" -d '{"phone_number": string, "url": string}' 127.0.0.1:8000/subscription/subscribe_to_product
```

You should pass JSON in the following format

```
{
"phone_number": string,
"url": string
}
```

## Unsubscribe

```
curl -i -X POST  -H "Content-Type: application/json" -d '{"product_id": int, "user_id": int}' 127.0.0.1:8000/subscription/unsubscribe_product
```

You should pass JSON in the following format

```
{
"product_id": int,
"user_id": int
}
```

## Show all information about all subscribed products

```
curl -i -X POST  -H "Content-Type: application/json" -d '{"phone_number": "string"}' 127.0.0.1:8000/subscription/all_subscribed_products_with_details
```

You should pass JSON in the following format

```
{
"phone_number": "string"
}
```

## Show id of the subscribed products

```
curl -i -X POST  -H "Content-Type: application/json" -d '{"phone_number": "string"}' 127.0.0.1:8000/subscription/all_subscribed_products_without_details
```

You should pass JSON in the following format

```
{
"phone_number": "string"
}
```

## Delete user

```
curl -i -X POST  -H "Content-Type: application/json" -d '{"user_id": int}' 127.0.0.1:8000/user/delete_user
```

You should pass JSON in the following format

```
{
"user_id": int
}
```
