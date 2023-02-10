## Postgres
<p align="center">
  <img src="https://user-images.githubusercontent.com/124489863/217983490-1aab979f-3ade-4521-a2b9-a5143b7be6f0.png" alt="Model">
</p>

### Farms Struct
- Represents a database table that will store farm information.
- Relationship with Ponds:
  - A farm can have zero to ten ponds.

### Ponds Struct
- Represents a database table that will store pond information.
- Relationship with Farms:
  - A pond can only belong to one farm.

### FarmPondsMapping Struct
- Represents a database table that will store the mapping information between Farms and Ponds.

### StatMetrics Struct
- Represents a database table that will store the metrics information.

## Redis Database
- A NoSQL database that will store path stat metrics information.
- Information is stored as key-value pairs.
- The key will be a combination of the method and path, and the value will be a Redis hash map that contains the following fields:
  - Request (Count_Req)
  - UniqAgent (Count_UA)
  - NumSuccess (Count_Success)
  - NumError (Count_Error)
- The Request field stores the total number of requests made to a particular path.
- The UniqAgent field stores the number of unique agents that made requests to a particular path.
- The NumSuccess field stores the number of successful requests made to a particular path.
- The NumError field stores the number of unsuccessful requests made to a particular path.
