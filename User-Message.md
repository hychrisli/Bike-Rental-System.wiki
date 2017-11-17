Sample User Message

```json

{
    "transaction_id": "UUID",
    "user": {
        "id": "abc"
    },
    "station": {
        "id": "sjsu",
        "address": "santan clara street",
        "end_time": 2
    },
    "type": "reservation"
}

```

* Alternatively
  * TOPIC_RESERVATION
  * SUB_RESERVATION
  * After successful balance check
```json
{
    "transaction_id": "UUID",
    "user_id": "abc",
    "station_id" : 1,
}
```