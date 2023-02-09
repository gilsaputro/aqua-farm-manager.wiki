## High-level Design (HLD)
<p align="center">
  <img src="https://user-images.githubusercontent.com/124489863/217756867-2b39429c-bb47-4b73-98b6-ed1e3fac0ed9.png" alt="HLD drawio">
</p>

### Architecture Overview
The system will have the following components:
- **Vault** : Will store the secrets for the passwords and usernames for the dependencies.
- **API Endpoints** : Will handle the CRUD operations for the farms, ponds, and statistical information.
- **Middleware** : Will receive requests from the API Endpoints and trigger the appropriate APIs and send messages to the tracking_event topic.
- **NSQ** : A message queue that will receive messages from the tracking_event topic.
- **Consumer** : Will consume statistical messages from the tracking_event and store into Redis.
- **Redis** : A data store that will store the statistical information for each API endpoint.
- **PostgreSQL ** : Will store the data for the farms, ponds, and statistical metrics.
- **Scheduler** : Will periodically backup data statistical  from Redis to PostgreSQL.
- **Preventative System** : Before the machine starts and shutdown, it will migrate and backup data.

### Data Model
The system will store the following data:
- Farms: information about each farm (`Name (uniq)`, `Location`, `Owner`, `Area`, `Status`)
- Ponds: information about each pond (`Name (uniq)`, `Capacity`, `Depth`, `WaterQuality`, `Species`, `Status`)
- FarmPondsMapping: a mapping between farms and ponds (`FarmID`, `PondsID`)
- StatMetrics: statistics for each API endpoint (`Key`, `Request`, `UniqAgent`, `NumSuccess`, `NumError`, `Status`)
Note : Since it's using gorm it will automatic store ID, Created Date, Updated Date

### API Endpoints:

#### /v1/farm
- Method: POST (create a new farm, a decline will occur if a duplicate name exists)
- Method: GET (retrieve a list of all farms using a paging method)
- Method: PUT (update an existing farm or create it if it does not exist)
- Method: DELETE (delete an existing farm, deletion will be declined if it still has ponds)
#### /v1/farm/{id}
- Method: GET (retrieve a list of farms based on id)
- Method: DELETE (delete all farms with pond dependencies based on id)
#### /v1/pond
- Method: POST (create a new pond, a decline will occur if a duplicate name exists)
- Method: GET (retrieve a list of all ponds using a paging method)
- Method: PUT (update an existing pond or create it if it does not exist)
- Method: DELETE (delete an existing pond)
#### /v1/pond/{id}
- Method: GET (retrieve a list of pond based on id)
#### /stat
- Method: GET (retrieve the statistics for each API endpoint)