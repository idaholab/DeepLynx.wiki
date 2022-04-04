**Requirements**

- node.js 8.x, 10.x, 12.x, 14.x, 15.x, 16.x, 17.x
- Typescript ^4.x.x or greater
- npm ^7.x or greater
- Docker ^18.x or greater - *optional but recommended* - for ease of use in development
- Private RSA key. This is used for encryption of sensitive data. If you need help on generating a private key, we recommend using `openssl` to do so. Here is a [tutorial](https://www.scottbrady91.com/OpenSSL/Creating-RSA-Keys-using-OpenSSL).

***Data Source Requirements***

- **Required** - PostgreSQL ^12.x 
- **Required** - `pg-crypto` Postgres extension (automatically included with Postgres > 12 and in the Docker images)
- [TimescaleDB Postgres Extension](https://www.timescale.com/)  - OPTIONAL - needed for raw data retention and time-series data
- Redis ^6.x - OPTIONAL - required only if not using the in-memory cache system. We highly recommend that you use Redis over in-memory in a production environment, especially if you're planning on running DeepLynx in a clustered environment.