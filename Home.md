# Welcome to the Blackjack-11 wiki!

### TASKS & USER STORIES

**Deal initial hands to both player and dealer, and webpage setup(DANIEL)**

Card: As a user, I want to receive two cards at the start of the game, so that I can start playing BlackJack.

Conversation: Two cards will be dealt to the player, and the dealer

Confirmation: The user will be able to see the two cards

**Player should be able to hit, stay or double down, split, or fold (JAYDEEP)**

Card: As a player, I want to be able to hit or stay to increase my chances of winning or double down to win or lose twice as much money.

Conversation: There will be buttons at the bottom of the game page that allow the user to hit, stay, or double their bet. 

Confirmation: The user will be able to hit, stay or double down.

**The dealer should play following "Dealer Rules", and game should arrive at a resolution (win-lose-draw) (SHOTARO)**

Card: As a user, I want the dealer to end the game

Conversation: 
- Dealer will show their hand
- Dealer will then add their cards (Ace = 11)
- If points < 17, dealer will hit for cards
- If points >= 17, dealer will hold
- Will have to check if points goes over 21, if it goes over, player wins
- If player points = dealer points, its a tie

Confirmation:
- Show the dealer’s hand
- Add points of dealer’s hands
- If dealer’s points < 17, add one cards
- If dealer’s points >=17, compare dealer points with player points
- Announce winner at the end of final compare

**Initial Bet (Anti) (WILLIAM)**

Card: As a user, I want to be able to place bets, so that I can have a chance to win or lose

Conversation: There will be buttons at the bottom to allow the user to bet whatever they wish to bet

Confirmation: The user will be able to bet and play the game


### PROPOSED UML CLASS DIAGRAM:
![](https://github.com/cs361-W16/Blackjack-11/blob/master/images/uml1.png)

### IMPLEMENTED UML CLASS DIAGRAM:
![](https://github.com/cs361-W16/Blackjack-11/blob/master/images/implementedUML.png)

### PAPER PROTOTYPES

**Blank State**
![](https://github.com/cs361-W16/Blackjack-11/blob/master/images/BlankState.jpg)

**Regular State**
![](https://github.com/cs361-W16/Blackjack-11/blob/master/images/RegularState.jpg)

**Error State**
![](https://github.com/cs361-W16/Blackjack-11/blob/master/images/ErrorState.jpg)
