# Crapette and actions

## When crapette activates

* If a card is moving
  * stop the move and return the card
* After flipping a card from the crape or the stock
  * Do nothing
* After moving a card from the player's crape or stock
  * Revert the move
* After moving a cart from the tableau to the enemy's crape, waste or to the foundation (except for a King)
  * Revert the move

## Actions that enable crapette

### Priority to the foundation

* Drawing a card from the crape if a card from the tableau can be placed on a foundation
  * Put the card back to the crape
  * Put the card from the tableau on the foundation
* Flipping a card from the crape if a card from the tableau can be placed on a foundation
  * Put the card from the tableau on the foundation
* Drawing a card from the stock if a card from the tableau can be placed on a foundation
  * Put the card in the waste
  * Put the card from the tableau on the foundation
* Flipping a card from the stock if a card from the tableau can be placed on a foundation
  * Put the card in the waste
  * Put the card from the tableau on the foundation
* Putting a card on the enemy waste instead of placing it on a foundation
  * Put the card in the foundation
* Putting a card on the enemy waste that prevents from placing a card on a foundation
  * Put the card on the tableau and place the card in the foundation
* Putting a card on the enemy crape instead of placing it on a foundation
  * Put the card in the foundation
* Putting a card on the enemy crape that prevents from placing a card on a foundation
  * Put the card on the tableau and place the card in the foundation
* Putting a card to the foundation that prevents to put more cards to the foundation (possible if more empty tableau can be made)
  * Put the card back and place the cards in the foundation

### Priority to the crape

* Drawing a card from the stock if a card from the crape can be placed
  * Put the card back to the stock
  * Show where the crape card would be placed
  * Roll back the show (can be multiple actions)
  * Put the card from the stock in the waste
* Flipping a card from the stock if a card from the crape can be placed
  * Show where the crape card would be placed
  * Roll back the show (can be multiple actions)
  * Put the card from the stock in the waste
* Putting a card on the enemy waste or the enemy crape that prevents from placing a card from the crape
  * Put the card back
  * Show where the crape card would be placed
  * Roll back the show (can be multiple actions)
  * Put the card from the stock in the waste

## Actions that don't enable crapette

* Placing a card on the tableau that could go to a foundation (since it can still be done)

## Actions that disable crapette

* Placing a king on a foundation
* Moving a card from the tableau to the tableau

Note: if a crapette could have been started before, it's too late, the enemy player has to wait for another mistake.

## To do on a validated crapette

* If the stock card was flipped, put it to the waste
* If the waste is empty and the stock was flipped, un-flip the waste
* Flip up the last card on the crape if none is up and there is still any face down
* End of turn