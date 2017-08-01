# The User Object
## Properties
* `url` The URL of the user's profile
* `persona` The display-name of the user
* `name` The real name of the user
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
  * ``
  * ``
  * ``
  * ``
  * ``