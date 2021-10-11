**Requirements**

- node.js 8.x, 10.x, 12.x, 14.x and 15.x
- Typescript ^3.5.x
- npm ^6.x
- Docker ^18.x - *optional* - for ease of use in development
- Docker Compose ^1.x.x - *optional* - for ease of use in development
- Private RSA key. This is used for encryption of sensitive data. If you need help on generating a private key, we recommend using `openssl` to do so. Here is a [tutorial](https://www.scottbrady91.com/OpenSSL/Creating-RSA-Keys-using-OpenSSL)

***Data Source Requirements***

- **Required** - PostgreSQL ^11.x 
- Redis ^6.x - required only if not using the in-memory cache system. We highly recommend that you use Redis over in-memory in a production environment, especially if you're planning on running Deep Lynx in a sharded environment.