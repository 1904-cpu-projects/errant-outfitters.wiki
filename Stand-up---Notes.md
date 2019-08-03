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
###
## 8/3

### Thom's Update
  - Testing for routes (user)
  - uploaded this moring
  - Jest running slow
  	- Routes appear to be working
  - Issues with syncAndSeed function timing out test

### Schuyler's Update
	- 4 tests created
	- Pull request incoming

### Sam's Update
  - Updates to models, some validation added, default values added

### Nick's Update
  - Putting together front-end
  	* wireframe divs as current placeholders
  	* 2 flexbox divs, ability to add 3rd later
  - redux store implemented
  - Create and update project page
  	* Create - anything that needs to be done
  	* Move cards to reflect progress

### Proposed next steps:
    * reducers for store slices
    * individual front-end components
    	- single product view
    	- all product view
    * login aspect
    * pen & paper, map association between models, without guest model
