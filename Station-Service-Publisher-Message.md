Publish

* Topic name: TOPIC_CONFIRMATION
* Subscription name: SUB_CONFIRMATION
* Recipient: User Service, Aggregator
* Message 1: 
  * Successful Reservation
```json
{  
   "transaction_id":"UUID",
   "user_id":"abc",
   "is_reserved":"true",
   "bike_id":1, 
   "station_id":1,
}
```
* Message 2
  * Unsuccessful Reservation
```json
{  
   "transaction_id":"UUID",
   "user_id":"abc",
   "is_reserved":"false",
   "bike_id":0, 
   "station_id":0,
}

```

Completion message is sent after Check-In to User Service
* Completion Message
  * Topic: TOPIC_COMPLETION
  * Sub: SUB_COMPLETION
```json
{
   "transaction_id":"UUID",
   "user_id":"abc",
   "grand_total": 123,
}