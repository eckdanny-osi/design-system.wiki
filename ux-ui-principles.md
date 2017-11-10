DRAFT

## deletion of data principles
* Clearly inform the user if and how they are effecting data in the database (i.e. deleting a record from the database, detaching information).
* Make the user confirm destructive actions, as well as provide a failsafe (i.e. 'cancel').
## save and autosave principles
* Edit and save information on a card by card basis. If saving information on a card level while filling out a form, the data is saved locally. Once the user submits the form, the data will be saved to the database.
* Autosave could be detrimental to optimistic concurrency. Unless it is tested, do not autosave. 
## optimistic concurrency principles
* Inform users when they might be effected by optimistic concurrency before they are effected.
* How to deal with data conflicts is still in progress.
## error vs reward messaging
* Inform users about an error before failing.
* Passively inform the user about successes (e.g. form successfully submitted, data saved). 
## iconography guidelines
* Use vector over bitmap graphics.
* Currently using the icon font [FontAwesome](http://fontawesome.io/).
