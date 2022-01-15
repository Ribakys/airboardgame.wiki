## Tutorial to install AirBoardGame in details (for beginners and for advanced)

This is the procedure to locally install the AirBoarGame application from scratch for development purposes, or simply to have the system in your own machine and host games and games.

AirBoarGame containt two parts : a ***server part (named Backend)*** and a ***client part***.

### Prerequiste

1. You need a recent version of **Node.js** sofware. For that, you can (and should) use [nvm](https://github.com/nvm-sh/nvm)
to install and manage your Node.js environment.

2. You need to download the last version of AirBoardGame [source code](https://github.com/jrmi/airboardgame) into a local folder. For example :  download [zip file](https://github.com/jrmi/airboardgame/archive/refs/heads/master.zip) and uncompress it into a local folder.


### Configure an launch Backend server

#### First you need to install and start the server part of the application.
The server code use [Ricochet.js](https://github.com/jrmi/ricochet.js). A local
instance is installed and can be started but you can use your own instance.

To proceed, execute this code via a Console into your local folder :

```sh
cd backend
npm ci
```

If you see an error kind as : `17 vulnerabilities (7 moderate, 9 high, 1 critical)`
It's not a blocking problem, some dependencies need to be updated but it's mainly dev dependencies. However feel free to update them if necessary.
Continue to execute the next code.

```sh
cp .env.dist .env
```

Now, you have the opportunity to modify Ricochet.js configuration by editing ***.env***
file. Default values should be fine for test but remember that data are only kept in
*memory* so you loose all your changes each time you restart the ricochet server
with this default. You also must to register again your site.
See [Ricochet.js](https://github.com/jrmi/ricochet.js) documentation for more options and how to make data to persist.
However, you can use the following example for your local configuration. Edit the previously generated ***.env*** file into **backend** folder with that :
```shell
FILE_STORAGE=disk
DISK_DESTINATION=C:/My/Local/Path/To/Store/pictures

STORE_BACKEND=nedb
NEDB_BACKEND_DIRNAME=C:/My/Local/Path/To/Store/nedbdatabase
```
Where `DISK_DESTINATION` and `NEDB_BACKEND_DIRNAME` can be any existing path with write permission

#### Now you can start the ricochet server

- Method 1 :

```sh
npm run ricochet
```

```
FIXME : 
airboardgame_back@0.1.0 ricochet
USE_PINO=1 ricochetjs | pino-tiny

'USE_PINO' n’est pas reconnu en tant que commande interne
ou externe, un programme exécutable ou un fichier de commandes.
```

```
FIXME : To solve that ?

In package.json replace :
"ricochet": "USE_PINO=1 ricochetjs | pino-tiny"
by : 
"ricochet": "ricochetjs | pino-tiny"

Then with execution of : npm run ricochet, we can show that in console : 
> airboardgame_back@0.1.0 ricochet
> ricochetjs | pino-tiny

INF 22:03:52.996 Should start the server
INF 22:03:53.032 listening on 4050
```

- Method 2 :
```sh
npm run start 
```
`FIXME : This message appear : You must define a RICOCHET_SITE_KEY env variable`

```
FIXME : to solve that ? See the follow :
```
You must create the Airboardgame ricochet site by visiting your ricochet
server URL with a browser and fill the site creation form. Default Ricochet
server URL if you didn't modify configuration should be `http://localhost:4050/`.

The only important value here is `site Id` that should have the `airboardgame`
value.

Since the form is submitted, save the key from the server response and customize
`.env` file using this key to set the line containing `RICOCHET_SITE_KEY=`.

Remember to confirm the site creation by clicking the link displayed in Ricochet.js
sever logs if you use the default configuration for SMTP.


#### Now, you should start backend code modifications monitoring to generate code executed by Ricochet.js

Launch another terminal, and enter that:

```sh
npm run watch
```


#### You also need an instance of `wire.io`

So in another terminal, execute:

```sh
# /!\ Need npm >= v7
PORT=4051 npx wire.io
```

```
FIXME : this error appear :
PORT=4051 : Le terme «PORT=4051» n'est pas reconnu comme nom d'applet de
commande, fonction, fichier de script ou programme exécutable. Vérifiez
l'orthographe du nom, ou si un chemin d'accès existe, vérifiez que le chemin
d'accès est correct et réessayez.
Au caractère Ligne:1 : 1
+PORT=4051 npx wire.io
     +CategoryInfo          : ObjectNotFound: (PORT=4051:String) [], CommandNotF
   oundException
    + FullyQualifiedErrorId : CommandNotFoundException
```


```
FIXME : some tests...
```

1.`Console execution of : npm install wire.io`
```


Return this error :

npm WARN old lockfile
npm WARN old lockfile The package-lock.json file was created with an old version of npm,
npm WARN old lockfile so supplemental metadata must be fetched from the registry.
npm WARN old lockfile
npm WARN old lockfile This is a one-time fix-up, please be patient...
npm WARN old lockfile
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR!
npm ERR! While resolving: airboardgame_back@0.1.0
npm ERR! Found: dotenv@8.6.0
npm ERR! node_modules/dotenv
npm ERR!   dotenv@"^8.2.0" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! peer dotenv@"~10.0.0" from wire.io@3.1.2
npm ERR! node_modules/wire.io
npm ERR!   wire.io@"*" from the root project
npm ERR!
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force, or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
npm ERR!
npm ERR! See C:\Users\MyName\AppData\Local\npm-cache\eresolve-report.txt for a full report.
npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\MyName\AppData\Local\npm-cache\_logs\2022-01-15T20_43_34_036Z-debug-0.log
```

2.`Console execution of : npx wire.io`
```

This install wire.io, then automatically open file cli.js containing :

import startServer from './startServer.js';
import dotenv from 'dotenv';

dotenv.config();

export const SOCKET_PATH = process.env.SOCKET_PATH || '/socket.io';
export const SOCKET_COMPAT = ['1', 'true'].includes(process.env.SOCKET_COMPAT);
export const PORT = process.env.PORT || 4000;

if (SOCKET_COMPAT) {
  console.log(Socket.io 2.X compatibility is enabled);
}

startServer({
  socketIOConfig: { path: SOCKET_PATH, allowEIO3: SOCKET_COMPAT },
  port: PORT,
});
```

See [wire.io](https://github.com/jrmi/wire.io) documentation for more information
on how to configure it.


#### To test access to server

We can use `http://<yourserver>/socket.io/` and to see the result. Then `<yourserver>`  can be IP address previouly specified.


### Configure and launch Client

In another terminal, go back to project root and execute:

```sh
cd <project_root>/
npm ci
```

If you see an error kind as : `21 vulnerabilities (12 moderate, 9 high)`
It's not a blocking problem, some dependencies need to be updated but it's mainly dev dependencies. However feel free to update them if necessary.
Continue to execute the next code.
```
cp .env.dist .env
```

Edit the `.env` file to fit your needs. Default should be fine if you didn't
modify server configuration.

Then you can start the client:

```sh
npm start
```

Now you should have four terminals:

* the one with Ricochet.js server instance. Backend logs can be found here
* one terminal with auto build on change for backend files
* another with `wire.io` server running
* and a last one with React frontend server

```
FIXME : this seems to be functioning. Into backend, we fix with method 1 :  removing USE_PINO=1 and we don't defined a RICOCHET_SITE_KEY. We don't launch a terminal with wire.io

We can see the two basic test games that are offered. But when you click one of the two, a black screen appears with a red rotation animation in the center. And nothing else happens.
```




### External connexion

We can use [ngrok](https://ngrok.com/) to test external connexion.

In both files ***.env*** and ***backend/.env***, we modify IP Adress from localhost to :
```Shell
SERVER_HOST=192.168.0.37
```


### Connect to AirGames
