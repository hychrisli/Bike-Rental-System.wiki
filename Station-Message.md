Publish

* Topic: Topic_Reservation
* Subscription: Sub_Reservation
* Recipient: User Service, Aggregator
* Message 1: 
  * Successful Reservation
```json
{  
   "transaction_id":"UUID",
   "user":{  
      "id":"abc"
   },
   "is_reserved":"true",
   "timeout":"",
   "bike":{  
      "bike_id":1
   },
   "station":{  
      "station_id":1,
      "address":"San Jose"
   }
}
```
* Message 2
  * Unsuccessful Reservation
```json
{  
   "transaction_id":"UUID",
   "user":{  
      "id":"abc"
   },
   "is_reserved":"false",
   "bike":{  

   },
   "station":{  

   }
}

```
