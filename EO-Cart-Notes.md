]
# Table of Contents

1.  [Errant Outfitters - How our cart works](#org90a9700)
    1.  [Quick top level run down](#orga5d6114)
        1.  [First our cart model needs the following](#org3e0d47f)
        2.  [How do we handle a guest with items in the cart then logging in as a user?](#orgba99bd0)
        3.  [What happens if the guestsessionSID expires](#orgfa6f473)
        4.  [What happens when the user/guest clicks "buy"?](#org6581c0c)
        5.  [What happens when the user/guest deletes a specific product from their cart?](#org873020d)
    2.  [I have not intention of defining in this short writeup](#org681b064)


<a id="org90a9700"></a>

# Errant Outfitters - How our cart works

Our Cart database model will act as an "in flux" intermediary for the supposed eventual purchase of products
The Cart rows should not be considered concrete data, but flows with the state of the User/Guest making their
own decisions. Our cart needs to accomodate that in particular ways.

The outcome, though, is that when a User/Guest clicks the "buy" button, that all the rows that are related to
the User/Guest are then transfered to the Transactions table. The Transactions table is should be considered
a concrete table where all the rows are effectively immutable.


<a id="orga5d6114"></a>

## Quick top level run down


<a id="org3e0d47f"></a>

### First our cart model needs the following

-   A column for a userId
-   A column for a guestSessionSID
-   A column for the quantity of product
-   A column for the productId

These can be handled by association, or explicity set.
When a user/guest click an "Add to cart button" on the client side

-   The productId, and userId (if exists) is sent to the server with quantity
-   The server then performs a lookup on req.session to see if the userId exists
    -   If the userId does not exist then the user is a guest and we create a new row in the cart with guessSessionSID set
    -   If the userId does exist then the userId is set on the cart row

Between userId, and guestsessionsid only one should ever be set.


<a id="orgba99bd0"></a>

### How do we handle a guest with items in the cart then logging in as a user?

Perform a lookup on the guesstSessionSID using find all
Update all rows returned setting guestSessionSID to null, and userId to the logged in userId attached to the req.session


<a id="orgfa6f473"></a>

### What happens if the guestsessionSID expires

The guests cart is not recoverable, the session time to expire should be set sufficiently long enough to allow guests to
come back and continue using the cart. We should not have any intent to store arbitrary data forever though. So&#x2026;
Sorry dude. Start over.

If on the other hand, the session expires for a user. The Cart information persists when the log in again in the future.


<a id="org6581c0c"></a>

### What happens when the user/guest clicks "buy"?

Perform a lookup on the Cart table for all occurances of the guesstSessionSID, or userId based on req.session user is logged in
Perform whatever transaction would take place with the user/guest purchase information.

-   If the transaction is successful - 
    -   Delete all the rows in the Cart table that are associated with that user/guest
    -   Create new entries in the Transactions table showing that the transaction was completed for the user/guest


<a id="org873020d"></a>

### What happens when the user/guest deletes a specific product from their cart?

Just do that. Delete the row based on req.session user is logged in, or not.


<a id="org681b064"></a>

## I have not intention of defining in this short writeup

-   What should exist in the Transactions Table
-   How we intend to remove Cart rows when a session expires and the SID has rows associated with it
-   What validations are necessary to perform a transaction based on cart purchases
-   How we should handle user/guest card or purchase method information
-   Wow we handle any shipping requirements from the user/guest and where do we ship to

These things should be addressed elsewhere I believe.

