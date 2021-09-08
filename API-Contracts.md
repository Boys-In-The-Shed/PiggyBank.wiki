# API Contracts

The list of all APIs exposed by the back-end are given below:

## `POST /payment/setup`

```
POST /payment/setup HTTP/1.1
Content-Type: application/json

{
    "amount": 120.00
}
```

If successful:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "payment_intent_id": "pi_jdfjhsa98fdojksdf",
    "client_secret": "djhSAKJh32893ndfjs..."
}
```

If invalid `amount` provided:

```
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
    "error": "<Human-readable messaging>"
}
```

If failure with Stripe:

```
HTTP/1.1 500 Internal Server Error
... Not Defined ...
```

## `GET /balance`

```
GET /balance HTTP/1.1
```

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "current_balance": 1238.42
}
```

## `POST /payment/confirm`

```
POST /payment/confirm HTTP/1.1
Content-Type: application/json

{
    "payment_intent_id": "pi_jdfjhsa98fdojksdf"
}
```

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "current_balance": 1238.42
}
```