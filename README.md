# BLACKJACK-GAME
In class project title: Blackjack
Student Developer: Zeynep Ceylin Gençay 250416008

Course Info
Course Code and Name: EEM2005 - Programming
Academic Temp: Full 2026-2027
Instructor: Asisst Prof. Dr. Ulya Bayram (@ubayram)
University: Çanakkale Onsekiz Mart University
Faculty: Faculty of Engineering
Departmant: Electrical and Electronic Engineering

DESCRIPTION
Blackjack is a card game that requires a certain amount of skill based on a certain amount of luck. This is a single player game written in python and you play against a computer controlled dealer. Each round is called a hand. Each hand starts with a fresh 52-card deck. The goal of the game is to beat the dealer's hand by scoring 21 or as close to 21 as you can get without going over.

Card Values
- Cards numbered 2 through 10 are worth their face value.
- Jacks, queens, and kings are worth 10 points each.
- An ace is worth 11 unless that would take your total over 21. In that case, it counts as 1. For example, if you draw an ace, an 8, and a 5, your hand is worth 14 because the ace counts as 1.

HOW TO PLAY
You start each hand with two cards. The game shows your both cards and their total. If your total is below 21, you can enter "A" to draw another card or if you think your total is alright and if you want to keep the cards you can also enter "D" but it will end your turn. If your total goes over 21, you bust and lose the hand. If you reach exactly 21 or choose to stand, the dealer plays next. The dealer draws two cards and keeps drawing until its total reaches at least 17.

- If dealer goes over 21, you win
- If both totals are 21 or below, the higher total wins.
- If both totals are equal, the hand is a tie. This includes when both you and the dealer have 21.

Your hand total decides who wins the current hand. Your game score carries over between hands and determines when you lose a life. You start with 100 points and 3 lives. Winning a hand adds a random 10 to 30 points to your score, and losing a hand subtracts a random 10 to 30 points. A tie leaves your score unchanged. If your score reaches zero or below, you lose one life. If you still have lives left, your score resets to 100. After you lose all three lives, enter yes to start a new game or no to exit.

REQUIREMENTS AND HOW TO RUN THE GAME
to run the game, open BLACKJACK.jpynb in Jupyter Notebook and run the cell. You can run the game on vscode (you have to dowload jupyter notebook and python to run or you can run it on their website (https://jupyter.org/try-jupyter/lab/))
