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