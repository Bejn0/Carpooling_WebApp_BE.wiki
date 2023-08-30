## Core/Main

I have two functions written in core file, **start-server** and **stop-server**, and one atom. Atom is needed so I can save created instance of the server when start-server function is called, so I can later stop it and start it over again in REPL, no need to kill the REPL every time I need to stop the server.
Main function just starts the server. Server listens on **port 3001**.

![Core](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/cf229a9d-6fed-4246-8fd1-b387d6e41061)

## Database connection

For storing the data I am using **Postgres**, database name is postgres and the port on which postgres server listens is **5432**.

![Database](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/8fef19c2-dfbe-43eb-9cef-dfc6b62041fa)

## Encrypt 

Simple encrypt and verify functions, using the clojurewerkz.scrypt.core namespace, used for encrypting passwords before saving them to database and later to verify that entered password after encryption matches the one saved in database.

![Encrypt](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/26d2ab90-22d8-4fb4-a54a-5de094e363e6)

## Handler

The place in which handler form core file was written. Here I am defining routes, which are being imported from other files, and then I am defining Handler named **app**. I am wrapping it with **wrap-cors** and **wrap-defaults** middlewares. _Wrap-cors_ allows me to modify from which origins I am willing to accept requests and what methods are allowed, as well as headers. The **api-defaults** configuration from _wrap-defaults_ will add support for urlencoded parameters.

![Handler](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/d59d1a9b-3ee4-42af-b6ed-0b100c9b1ae2)
