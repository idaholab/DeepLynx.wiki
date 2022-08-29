### **Build From Source**
_________
#### **Requirements**

-   node.js 14.x, 15.x, 16.x, 17.x
-   Typescript ^4.x.x
-   npm ^6.x


**_Data Source Requirements_**

These requirements are for a native install of PostgreSQL. You can alternatively build the database using docker as found in step 6a of [this guide](Building-DeepLynx).

- **Required** - PostgreSQL ^12.x
- **Required** - `pg-crypto` Postgres extension (automatically included with Postgres > 12 and in the Docker images)
- [TimescaleDB Postgres Extension](https://www.timescale.com/) - needed for raw data retention and time-series data