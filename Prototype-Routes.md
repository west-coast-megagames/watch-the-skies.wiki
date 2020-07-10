# WTS Prototype HTTP Routes
These routes can be accessed from the base hosting URL of the server to provide JSON data back to the client. Each route has a series of sub-routes for more specific functions. There are currently 3 kinds of routes
1. Game Routes - These routes trigger specific game functions/processes
2. API Routes - These routes provide basic GET/POST/PUT/DEL routes to the database for a model
3. Custom Routes - These routes were built for a specific use-case
***
* `/` - Home Routes 
* `/game` - Public Game Routes
* `/game/admin` - Private Game routes
* `/game/delete` - DB purge routes
* `/api/auth` - Login autherization API
* `/api/interceptor` - Interceptor Model API
* `/api/team` - Team Model API
* `/api/intercept` - Game route for Interception functions **[Needs to be moved]**
* `/api/zones` - Zone Model API
* `/api/country` - Zone Model API
* `/api/facilities` - Facility Model API
* `/api/sites` - Site Model API
* `/api/accounts` - Account Model API
* `/user` - User Model API
* `/api/news` - Game route for news functions **[Needs to be moved]**
* `/api/logs` - Logs Model API
* `/api/banking` - Game route for banking functions **[Needs to be moved]**
* `/api/research` - Game route for research functions **[Needs to be moved]**
* `/api/military` - Military Model API
* `/api/articles` - Article Model API
* `/api/logErrors` - Debug route for error logs
* `/api/logInfo` - Debug route for info logs
* `/tableau` - Specilized API for Noah's Tableau prototype
* `/api/control` - Game route for Controller functions **[Needs to be moved]**

# WTS Prototype Websocket Routes
The WTS Prototype currently allows for two-way web-socket connection via the JavaSript library [socket.io](https://socket.io/docs/)

***
* List coming soon