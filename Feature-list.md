## MVP features

#### 1. User accounts
* Create a user account
* delete a user account
* login/logout functionality

#### 2. Landbase Generator
* Given user input should generate a landbase
* The generator should support multicolor lands in decks of up to two colors
* If a user wants to generate a landbase for a deck with more than two colors then it will only generate the distribution of basic lands

#### 3. Saved Decks
* A user should be able to create, save, edit, and delete decks
* Decks should contain the needed information for a landbase to be generated
* decks should have an additional notes sections

## Bonus Features

#### 1.Import Deck Lists
* A user should be able to create a new 'Saved Deck' from an existing deck list they have

#### 2. Autogenerate User Input From Deck List Data
* Using a provided deck list, either written or imported, the app should be able to pull the card information needed to generate a landbase
** this will likely use either the MTGJSON api or the TCGplayer api if possible

#### 3. Support Specific Rare Lands
* The app will generate a list with specific rare lands like "Scolding Tarn"

#### 4. Additional Criteria: Budget
* After implementing Rare Land support an option to generate a landbase depending on budget should be implemented
* Initially this feature will have three options: low-cost, mid-cost, high-cost

#### 5. Multicolor land support for decks with more than two colors
