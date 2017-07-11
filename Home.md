# Welcome to the "Steam Library Roulette" wiki!

Spec sheet following example shown [here](http://www.vordweb.co.uk/example_website_specification.htm)

## 1.0: Overview of web site requirement
This site/application will perform the following functions:
* Website will utilize the [Steam API](https://steamcommunity.com/dev)
* Using an [OpenID Library](http://openid.net/developers/libraries/), users will be able to sign into their steam account so that the website can access their [game library](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetOwnedGames_.28v0001.29) and [friend's list](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetFriendList_.28v0001.29).
* A user will be able to click on a button which will generate a random game to play.
* An alternate option will be able to scan the library for games, generating a list of genres covered by that game. A user will be able to narrow down games based on genre for the "roulette" to pick from.
* Another option will be to select a friend (or friends), and generate a list of games that are shared by all accounts.
* Website will use [Laravel](https://laravel.com/) and [PHP](http://php.net/)

## 2.0: List of Pages
### 2.1: "Home" Page
The home page will give an overview of the service, but mostly will provide the means to log in
### 2.2: Roulette Page
The "Roulette" page is where a random game is generated. This is also the default page after logging in. The page is split into two halves, one half dedicated to visually dedicated to the randomizer, with the other half of the page dedicated to allowing a user to narrow things down.
### 2.3: Sauna Page
The "Sauna" page is where you initially go through your friends list, and select people you want to compare libraries with. Once the friends are selected, then you play "roulette" with games that have known co-op modes that both accounts share.
### 2.4: About Page
This page gives details about the creators and such. It will also include a link to the repository (?)

## 3.0: Style and layout
### 3.1: Overall Style
The site style should heavily incorporate [Steam's](http://store.steampowered.com/) color schemes.
### 3.2: Navigation
On all pages except for the "Home" page, there should be a navigation bar included at the top of each page. 

