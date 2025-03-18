# MVP Design

## Inspiration
(TLDR) I want to quickly generate a search string that represents a current list of lucky Pokemon I have obtained in Pokemon GO so my wife can use it to filter her Pokemon that are available for trade.

My wife and I both play Pokemon GO daily. One of our goals is to obtain a lucky variant of each Pokemon (where possible). Lucky pokemon are obtained by chance when trading Pokemon; each trade normally has a 5% chance of being lucky. Our strategy is to collect and keep Pokemon that the other one of us does not have a lucky of yet. So if my wife already has a lucky Pikachu, I'm not going to trade her Pikachus anymore. I can just transfer those Pikachus to free up some Pokemon storage.

Pokemon GO does provide a dex that tracks lucky Pokemon, but when it comes to filtering the Pokemon that I have for trade it is not very practical to consult this dex on my wife's phone to determine which Pokemon I can transfer. So I maintain search strings for each of us that represents a current list of lucky Pokemon that we have. After marking recently caught Pokemon as trade, they will show up in this list indicating which Pokemon my wife already has a lucky of. I can safely transfer them.

The problem is that maintaining these search strings is prone to error (I've made lots of mistakes such as misplaced commas or hyphens). I want to reduce the errors that come with manually maintaining these search strings, and I also want to allow my wife to be able to obtain a current copy of my search string whenever she wants, and vice versa. And while I'm at it I figured I might as well add a few more use cases for this app. Perhaps tracking other variants of pokemon.

## Design Overview

### Framework (NextJS)
I chose Next JS to allow me to rapidly develop this app. Plus I like using Typescript and Next JS simplifies the navigation logic for me among other simplifications.

### Auth (Firebase)
I chose Firebase for the auth service because we are using Firebase for the database as well.

### Database (Firebase)
I chose Firebase as the database because I don't need anything too complex.

#### Schemas
```
pokemon {
    dex_number number
    name string
    description string
}
```
```
dexEntries {
    id string
    user_id string
    dex_number number
    caught boolean
    lucky boolean
}
```
```
users {
    id string
    username string unique
}
```

### Server Hosting (Vercel)
I'm deploying this app on Vercel because they have a free tier available (Hobby Tier), and it comes wth CI/CD, performance insights, DDoS mitigation and other features out of the box.

## Navigation

### `/home`
This is where users are directed to if they are not logged in.``

It displays options to:
- view a dex by username
- login
- signup

---
### `/dex/<username>`
![example of pogodex dex page](/wiki_images/pogodex_dex_page.png)
This is where users are directed to after login or after deciding to view the dex of a user from `/home`.

Entering an invalid username will direct users to a 404 page with an error explaining that the username could not be found.

By default it displays a grid of all Pokemon available in Pokemon GO ordered by their dex number and represented by a card containing an image of the Pokemon and the Pokemon's name below the image. The image will be silhouetted if the user has not caught this Pokemon yet.

The user will see two filter options above the grid:

1. The first option will be a dropdown menu full of checkbox items: `caught`, `shiny`, `lucky`, `all`. To be thorough I'll explain each possible combination using the first letters of each item. A capital letter represents a checked item and a lower-cased letter represents an unchecked item (ex. `C` shows that `caught` is chekced and `c` shows that `caught` is unchecked).

 - `CslA`: (default) Shows all Pokemon available in PoGo with the users uncaught Pokemon silhouetted.
 - `cslA`: Shows all Pokemon available in PoGo with the users _caught_ Pokemon silhouetted.
 - `CSlA`: Shows all Pokemon available in PoGO with the users uncaught shinies silhouetted.**
 - `cSlA`: Shows all Pokemon available in PoGo with the users _caught_ shinies silhouetted.**
 - `CSLA`: Shows all Pokemon available in PoGo with the users uncaught shiny-lucky Pokemon silhouetted.**
 - `cSLA`: Shows all Pokemon available in PoGo with the users _caught_ shiny-lucky Pokemon silhouetted.**
 - `CsLA`: Shows all Pokemon available in PoGo with the users uncaught luckies silhouetted.**
 - `csLA`: Shows all Pokemon available in PoGo with the users _caught_ luckies silhouetted.**
 - `Csla`: Shows only Pokemon that the user has caught.
 - `CSla`: Shows only shines that the user has caught.
 - `CsLa`: Shows only luckies that the user has caught.
 - `CSLa`: Shows only shiny-lucky Pokemon that the user has caught.
 - `cSla`: Shows only shines that the user has _not_ caught.**
 - `csLa`: Shows only luckies that the user has _not_ caught.**
 - `cSLa`: Shows only shiny-lucky Pokemon that the user has _not_ caught.**
 - `csla`: Shows only Pokemon that the user has _not_ caught.
 
** This MVP will not take note of Pokemon who don't have their shiny variant available yet in PoGo, nor will it take note of Pokemon which cannot be traded, such as mythical Pokemon, and therefore cannot be lucky.

Chosen filter options will display in the url (ex. `/dex/<username>?lucky=true`).

2. The second filter option will be a text input box allowing the user to search Pokemon by name, case-insensitive. Each keystroke will re-render the grid (not the Pokemon cards themselves though) based on Pokemon name prefixes that match the user input. If the Pokemon doesn't exist in the filtered list based on the first filter then it will not show up no matter what is typed in the text input. ex. If the user has decided to only show Pokemon that they have caught, and they have _not_ caught Pikachu, typing `pika` in the text input box will not display a Pikachu.

There will be a button in the top right that allows users to generate a search string that represents the current displayed list of Pokemon. This generated search string will be copied to the users clipboard. Generation of the string will happen entirely on the client.

There will be a home button in the top left allowing the user to navigate to `/home`.

---
### `/dex/<username>/pokemon/<pokemon_name>`
Clicking on a Pokemon card in the dex view will lead here. It displays a modal containing an image and details of the Pokemon. The image will _not_ be silhouetted, even if the user hasn't caught this Pokemon yet. The details include a description of the pokemon, notes about it's evolution(s), and the lucky variant status for the given user. The user can toggle the caught status and the lucky variant status on or off. After closing the modal by clicking anywhere outside the modal any changes will be reflected in the shown Pokemon list (as well as the database of course).

## Assets
To reduce reliance on external services, all general Pokemon information will be manually entered into Firebase. The images of each Pokemon will be packaged with the app. In the future, a separate service will be used to make sure this list is kept up to date. That service is out of scope for this MVP.
 