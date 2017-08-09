## Properties
* `url` The URL of the user's profile
* `private` Whether or not the user's profile is private
* `persona` The display-name of the user
* `name` The real name of the user
* `aliases` The past display-names of the user
* `location` The location of the user
* `date` The creation-date of the user
* `avatar` The URL of the user's avatar (profile picture)
* `status` The status of the user; returns a dictionary
  * `main` online, offline, in-game, etc.
  * `game` if in-game, the game
  * `last` if offline, when the user was last online
* `level` The level of the user
* `favBadge` The favourite badge of the user; returns a dictionary
  * `name` The display-name of the badge
  * `desc` The description of the badge
  * `xp` The experience earned with the badge
* `counts` The counter object for the user; returns a dictionary
  * `badges`
  * `games`
  * `screenshots`
  * `videos`
  * `workshopitems`
  * `reviews`
  * `guides`
  * `artwork`
  * `groups`
  * `friends`
* `badges` The earned badges of the user; returns an array of badge objects
* `games` The purchased games of the user; returns a dictionary of appids of game objects
* `recents` The recently played games of the user; returns an array of game names
* `wishlist` The wish-listed items of the user; returns dictionary of appids
## Methods
* `getPrivate` *See above*
* `getPersona` *See above*
* `getName` *See above*
* `getAliases` *See above*
* `getLocation` *See above*
* `getDate` *See above*
* `getAvatar` *See above*
* `getStatus` *See above*
* `getLevel` *See above*
* `getFavBadge` *See above*
* `getCounts` *See above*
* `getBadges` *See above*
* `getGames` *See above*
* `getRecents` *See above*
* `getWishlist` *See above*