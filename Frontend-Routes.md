User-facing routes

## `/login`

Log In Page


## `/signup`

Sign Up page


## `/home`


The landbase generator itself will be hosted on this route and will not require auth to access 


## `/mydecks`

Authentication required to access

Renders a list of any saved decks the current user has. Includes links to make a new deck or edit any existing one.

## `/mydecks/:id`

A detail page for a specific deck

## `/mydecks/edit/:id`

The edit route for a users specific deck