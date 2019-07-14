PetTracker is capable of filtering species in the world map and rivals in the journal using simple text searches. As in most search engines, typing plain text will leave the engine to understand what you are looking for, by perform a smart search. And, most of the times, that is all you need.

But there are situations were you may want to make more specific searches. For example, typing "banana" will find any species with "banana" in their name, but typing "dragon" will find both species that have "dragon" in their name, as well any species in the "dragon" category.

## What is Searched
The proprieties searched are different for species and rivals.

### Species
* Name
* Family (Dragon, Mechanical,... etc)
* Source (Vendor, Battle,... etc)
* Ability Names
* Flavor Text
* Best Pet Rarity (highest owned rarity)
* Best Pet Level (highest level of highest owned rarity)

### Rivals
* Name
* Zone
* Pet Names
* Average Rarity
* Average Pet Level
* Quest Status (see bellow)
* Quest Item/Currency Reward Names

## Search Operators
* `!` - Negates a search. For example, `!dragon` will find all species that are **NOT** classified as dragons.
* `|` - Joins two searches. Typing `uncommon|rare` will find all pets of uncommon **OR** rare rarity.
* `&` - Intersects two searches. For instance, `dragon&epic` will find all dragon species of epic rarity.
* `>`, `<`, `<=`, `=>` - Performs comparisons on numerical searches. For example, typing `>15` will find all rivals with average level **HIGHER** than 15.

## Keywords
### Quality
### Quest Status
