## 7/30
* Business : Adventures' Shop (DnD/fantasy)
 - Errant Outfitters 

* Models: what they look like, how they relate
  - Gear (what we are selling)
    * Adventure themes
    * Separate model for inventory management ❓ 
  - User (keep track of guest users and registered users)
    * Associations:
      - hasMany(Archive) - purchase history
  - Shopping Cart 🛒
    * Associations:
      - User
      - Gear
  - Session
    * try to isolate from other models
    * able to destroy without affecting data
  - Archive
    * transaction history

* Logging In / User Tracking
  - If session dies/is deleted, how do we solve that?

* Express
  - Route mock-up
    * /gear
      - display to user
      - update after 'checkout'
    * /user
      - guest user
      - user with login
    * /archive
       - purchase history
       - uses Archive model
       - update after 'checkout'
    * /login
    * /cart

* User Profile - Front End
  - display user info
  - purchase history
## 8/1 6:15PM
* Create our own Zoom room
* Define goals:
	- working models
	- data base created
	- data base seed
	- base routes
*Weekends goals:
	- begin components
