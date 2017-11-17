Publish

* Topic: Topic_Reservation
* Subscription: Sub_Reservation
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

* Completion Messge
```json
{
   "transaction_id":"UUID",
   "user_id":"abc",
   "grand_total": 123,
}