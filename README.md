# Coffee Rating

A coffee tasting log built around a round flavor wheel. Score each flavor note
from 0 to 5, add notes for each heading, and save, search and reopen past
ratings.

The whole app is one file, `index.html`, with no build step.

## Scoring

- A note scored 0 counts as not tasted and is left out of the averages.
- A main heading's score is the average of its tasted notes. Notes listed in
  `LOWERS` in `index.html` (such as Bitterness, Burnt and Cardboard) are
  subtracted instead of added.
- Heading scores run from -5 to 5. Striped areas on the wheel lower the rating.
- The overall rating in the center is the average of the headings with a tasted
  note, plus 5, so it runs from 0 to 10 and 5 is neutral.

## Where it runs

- **Public page:** <https://geophizz0133.github.io/CoffeeRating/>, published from
  `main` with GitHub Pages. Ratings are saved in the visitor's own browser
  (`localStorage`), on that device only, and are lost if its site data is cleared.
  A local copy of `index.html` works the same way.
- **Claude page:** the owner's private copy, hosted as a Claude artifact, keeps
  ratings in that artifact's database. Pushing here does not update it.

No ratings are stored in this repo.

## Copies on your computer

Past ratings has two buttons:

- **Save to a folder** (Chrome and Edge, public page): pick a folder and each
  rating is written there as its own `.json` file. Saving again updates those
  files. Deleting a rating in the app does not delete its file.
- **Save to a file** (Safari, Firefox, phones and the Claude page): browsers there
  do not allow writing to a folder, so all ratings are saved as one `.json` file.

**Load from files** adds ratings from either kind of file. Ratings already on the
page are left as they are.

## Changing the flavors

Headings and notes are in `CATS` in `index.html`. Each note's saved id comes
from its name, so renaming a note disconnects scores already saved under the old
name.
