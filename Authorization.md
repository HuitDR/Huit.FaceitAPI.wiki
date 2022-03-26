# Authorization 
### Authorization for the API is carried out by using


`APIFaceit Api = new APIFaceit(new Authorization("<Your API Token>"));`

## Get Methods
### the next step is to get a group of methods for example:


`Players players = Api.GetObject<Players>();`

`Matches matches = faceita.GetObject<Matches>();`

### after this step, you can call method for **GetData**

`PlayerDetails details = players.GetPlayer("<Your nickname from faceit>")`

from entity **details** we can take data from _​/players_ (nickname, steamid, PlayerId(_it is necessary for most API methods related to players_) and etc.)

