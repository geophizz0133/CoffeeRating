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

The page is hosted as a private Claude artifact and keeps ratings in that
artifact's database (the `ratings` collection, writable only by the owner).
Pushing to this repo does not update the hosted page, and saved ratings are not
stored here. Opened as a local file, the wheel and form work but nothing can be
saved to the database.

## Changing the flavors

Headings and notes are in `CATS` in `index.html`. Each note's saved id comes
from its name, so renaming a note disconnects scores already saved under the old
name.
