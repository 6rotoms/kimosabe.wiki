## Overview

The following are some rules to keep in mind when developing the API.

### Code structure

In general we would like to keep the API design separated into 4 different layers:
  
1. Controller - layer that processes HTTP requests/responses and serializes relevant information to pass on to Service layer
2. Service - layer that processes user's requests, and either returns requested data or updates appropriate data using the Repository layer.
3. Repository - layer that communicates with the databases (postgres/redis) to fetch required data, or update records. The repositories return data from our Model layer.
4. Model - layer that defines the data that is stored in the Repository layer. These objects are what map to the structure of the SQL tables/redis entries.

Each of these layers have their respective packages under src/.
