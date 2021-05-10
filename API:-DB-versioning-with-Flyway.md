## Overview

Due to difficulties in managing database schema upgrades with default spring boot/hibernate tools, the use of [Flyway](https://flywaydb.org/documentation/) allows us to implement version control for our schema, which allows for painless updates and recovery.

## Bumping the schema version

A new file must be created in the `api/src/main/resources/db/${environment}` folders for the localit (local test), it (pipeline test), and prod environments.  
__The new file must be named `V${current_version+1}__update_description` for flyway to pick up the new schema update.__

## Tips for writing the schema

It can be a bit cumbersome to always have to think of the schema, then validate it against what is implemented by hibernate. An alternative to that is:
1. Make changes to your database in spring boot
2. Run the app in dev mode
3. Use pg_dump to retrieve the schema of the db in dev by running `docker exec -it $(docker ps -a -aqf "name=db") pg_dump -U postgres kimosabe`
4. Copy the relevant new tables and constraints to your new file