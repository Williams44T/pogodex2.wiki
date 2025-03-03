# MVP Design

## Inspiration
I want to quickly generate a search string that represents a current list of lucky Pokemon I have obtained in Pokemon GO so my wife can use it to filter her Pokemon that are available for trade.

My wife and I both play Pokemon GO daily. One of our goals is to obtain a lucky variant of each Pokemon (where possible). Lucky pokemon are obtained by chance when trading Pokemon; each trade normally has a 5% chance of being lucky. Our strategy is to collect and keep Pokemon that the other one of us does not have a lucky of yet. So if my wife already has a lucky Pikachu, I'm not going to trade her Pikachus anymore. I can just transfer those Pikachus to free up some Pokemon storage.

Pokemon GO does provide a dex that tracks lucky Pokemon, but when it comes to filtering the Pokemon that I have for trade it is not very practical to consult this dex on my wife's phone to determine which Pokemon I can transfer. So I maintain search strings for each of us that represents a current list of lucky Pokemon that we have. After marking recently caught Pokemon as trade, they will show up in this list indicating which Pokemon my wife already has a lucky of. I can safely transfer them.

The problem is that maintaining these search strings is prone to lots of error (I've made lots of mistakes such as misplaced commas or hyphens). I want to reduce the errors that come with manually maintaining these search strings, and I also want to allow my wife to be able to obtain a current copy of my search string whenever she wants, and vice versa. And while I'm added I figured I might as well add a few more use cases for this app. Perhaps tracking other variants of pokemon.

## Design Overview

### Framework
I chose Next JS to allow me to rapidly develop this app. I like using Typescript and Next JS simplies the navigation logic for me among other simplifications.

### Auth
I chose Firebase for the auth service because we are using Firebase for the database as well.

### Database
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
    username string
}
```

### Server Hosting
I'm deploying this app on Vercel because they have a free tier available (Hobby Tier), and it comes wth CI/CD, performance insights, DDoS mitigation and other features out of the box.