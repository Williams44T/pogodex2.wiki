# MVP Design

## Inspiration

**TL;DR**: I want to quickly generate a search string that represents a current list of lucky Pokemon I have obtained in Pokemon GO so my wife can use it to filter her Pokemon that are available for trade.

---
My wife and I both play Pokemon GO daily. One of our goals is to obtain a lucky variant of each Pokemon (where possible). Lucky pokemon are obtained by chance when trading Pokemon; each trade normally has a 5% chance of being lucky. Our strategy is to collect and keep Pokemon of which the other of us needs a lucky. So if my wife already has a lucky Pikachu, I'm not going to trade her Pikachus anymore. I can just transfer those Pikachus to free up some Pokemon storage.

Pokemon GO does provide a dex that tracks lucky Pokemon, but when it comes to filtering the Pokemon that I have for trade it is not very practical to consult this dex on my wife's phone to determine which Pokemon I can transfer. So I maintain search strings for each of us that represents a current list of lucky Pokemon that we have. After marking recently caught Pokemon as trade, they will show up in this list indicating which Pokemon my wife already has a lucky of. I can safely transfer them.

The problem is that maintaining these search strings is prone to error (I've made lots of mistakes such as misplaced commas or hyphens). I want to reduce the errors that come with manually maintaining these search strings, and I also want to allow my wife to be able to obtain a current copy of my search string whenever she wants, and vice versa. And while I'm at it I figured I might as well add a few more use cases for this app. Perhaps tracking other variants of pokemon.

## Design Overview

### Framework (Next.js)
I chose Next.js to allow me to rapidly develop this app. Plus I like using Typescript and Next JS simplifies the navigation logic for me among other simplifications.

### Auth (Firebase)
I chose Firebase for the auth service because we are using Firebase for the database as well.

### Database (Firebase)
I chose Firebase as the database because I don't need anything too complex.

#### Schemas
```
pokemon {
    dex_number number
    name string
}
```
```
dexEntries {
    id string
    user_id string
    dex_number number
    lucky boolean
}
```
```
searches {
    id string
    user_id string
    title string
    description string
    username string // can belong to any user
    prefix string
    filter string
    updated_at number
}
```
```
users {
    id string
    username string unique
}
```

### Server Hosting (Vercel)
I'm deploying this app on Vercel because they have a free tier available (Hobby Tier), and it comes wth CI/CD, performance insights, DDoS mitigation and other features out of the box. Also, Vercel build Next.js, so it fits naturally.

## Pages

### Login Page

![pogodexlogin page](https://github.com/user-attachments/assets/52d7b28c-cd2b-40ec-b76c-1d02783436fa)

This is where users are directed if they are not logged in. They can login with their email and password or choose to create an account.
I haven't looked too far into Firebase auth, but I think it will provide it's own page for login and signup. If not, I'll build a simple one like the picture above. Users will have an option to receive a password-reset email in case they forget their password.

---
### Dex Page

![pogodex dex page default](https://github.com/user-attachments/assets/bbb8508f-bb07-45ec-87eb-20aefa17e03a)

This is where users are directed after login or by manually typing in the username in the url for the dex they want to view.

Entering an invalid username will direct users to a 404 page with an error explaining that the username could not be found.

#### Pokemon List and Updating Statuses:

By default a list of all Pokemon available in Pokemon GO ordered by their dex number is displayed. Each entry includes the Pokemon's dex number, name, shiny status and lucky status. The statuses are represented with checkboxes. These checkboxes can be toggled by the owning user only. Toggling these checkboxes updates the entry in the database and, if successful, in the cache. A success message will display upon successful update. An error message will display if the update fails and the checkbox will revert to the original state.

#### Filtering Pokemon List:

The second text box users see above the list of Pokemon (with the `filter` placeholder text) is used to filter the Pokemon list. This works in much the same way that filtering in the actual Pokemon GO app does, except there is much less meta tags here, especially in this MVP.

Tags available:
- `shiny`
- `lucky`
- `<pokemon dex number>` ex. `1` or `01` or even `0001` works
- `<pokemon dex number range>` ex. `100-200` or `01-12` works
- `<pokemon name>` ex. `char` will return any Pokemon whose name starts with `char`

These tags can be combined together with a comma (`,`) to represent `OR` or an ampersand (`&`) to represent `AND`. Each tag can also be prepended with an exclamation mark (`!`) to represent `NOT`.

Here are some examples:
- `lucky`: show all Pokemon the user has a lucky of
- `lucky&shiny`: show all Pokemon the user has a lucky _and_ a shiny of
- `!shiny`: show all Pokemon the user has _no_ shiny of
- `1-151&!lucky`: show which of the first 151 Pokemon the user has _no_ lucky of
- `kanto&!lucky`: no Pokemon will show because `kanto` is not a recognized tag (yet)

The Pokemon list will re-render and the url query parameters will be updated when the user hits enter.

#### Generating Search String:

Users will see a `Get Search String` button near the top right. This will generate a list of Pokemon referenced by their dex number as defined by the current filter. If there is any text in the `prefix` text box, it will be prepended to the generated search string. This `prefix` text box is found above the `filter` text box. Here users can input any text they want prepended to their search string. They will want it to match the search syntax used by the Pokemon GO app. This makes it easy for the user to simply copy and paste the search string as is into the Pokemon GO app.

![an example of a generated search string](https://github.com/user-attachments/assets/6003016f-b6a3-4ecc-89de-d686776cdc04)

Once the user presses `Get Search String` a modal with the generated search string pops up with options to copy the string to the user's clipboard and to close the modal. Clicking outside the modal will also close the modal. The url `prefix` query parameter will also be updated when `Get Search String` is pressed.

Generation of the string will happen entirely on the client.

#### Saving Searches:

Users will see a `plus` button to the right of the `prefix` and `filter` text boxes. This button will save the search to the user's list of saved searches. This allows the user to quickly access common searches from their `saved searches` page. Success and error messages will display as appropriate after pressing the button. 

Properties to be saved with this search:
- username of the user the dex belongs to
- current text in the `prefix` box
- current text in the `filter` box will all be saved as properties of this search. 

### Saved Searches Page

![example pogodex saved searches page](https://github.com/user-attachments/assets/35af34ad-3867-4f50-a57b-c4ec3f5abbb1)

This is where users are directed when clicking the star icon at the right of the navigation bar. Users will see a list of their saved searches. Each search shows it's title and a magnifying glass icon on the right. They are ordered by the last time they were updated.

#### Using a Saved Search:

Simply clicking on the magnifying glass of any listed search will direct the user to the dex of the specified user with the `prefix` and `filter` text boxes already filled. From there the user can click on the `Get Search String` to get a search string that includes the current statuses of the target user's Pokemon.

#### Adding a Search:

Clicking on the `plus` button atop of the list of searches will bring up an add form inside a modal allowing the user create a saved search. The user will not be able to execute the search until after it is saved.

#### Editing a Search:

![example saved search edit form](https://github.com/user-attachments/assets/e746811f-6042-47f7-b8a8-3f1e3fabcb1e)

Clicking on any listed search will bring up an edit form inside a modal allowing the user to update various properties of the search:
- title (which is initially `untitled`)
- description (which is initially blank)
- username
- prefix text
- filter text

The user will have options to save the edits (checkmark), execute the search (magnifying glass), or delete the search (trash bin). The user can also forfeit changes by closing the modal with the `X` button on the top right of the modal or by clicking outside the modal. Saving the search closes the modal and (if there are actual changes) moves the search to the end of the list since they are ordered by update time.

#### Deleting a Search:

Users can delete a search via the edit form but a pop up message will ask them to confirm deletion. Once a search is deleted it cannot be recovered.

## General Pokemon Info
To reduce reliance on external services, all general non-user specific Pokemon information will be entered into Firebase via a script. In the future, a separate service will be used to make sure this list is kept up to date. That service is out of scope for this MVP.
 