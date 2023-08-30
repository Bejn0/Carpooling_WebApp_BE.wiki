## Core/Main

I have two functions written in core file, **start-server** and **stop-server**, and one atom. Atom is needed in order to save the created instance of the server when start-server function is called, so that it can later be stopped and started again in REPL. There is no need to kill the REPL every time the server has to be stopped.
Main function just starts the server. Server listens on **port 3001**.

![Core](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/cf229a9d-6fed-4246-8fd1-b387d6e41061)

## Database connection

For storing data **Postgres** is being used. Database name is postgres and the port on which postgres server listens is **5432**.

![Database](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/8fef19c2-dfbe-43eb-9cef-dfc6b62041fa)

## Encrypt 

Simple encrypt and verify functions, from the clojurewerkz.scrypt.core namespace, are being used for encrypting passwords before saving them to the database and later for verifying that entered password, after it has been encrypted, matches the one saved in the database.

![Encrypt](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/26d2ab90-22d8-4fb4-a54a-5de094e363e6)

## Handler

Firstly the routes, which are being imported from other files, are being defined and then Handler named **app**. I am wrapping it with **wrap-cors** and **wrap-defaults** middlewares. _Wrap-cors_ allows me to modify the following: from which origins requests will be accepted, allowed methods and headers. The **api-defaults** configuration from _wrap-defaults_ will add support for url encoded parameters.

![Handler](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/d59d1a9b-3ee4-42af-b6ed-0b100c9b1ae2)
