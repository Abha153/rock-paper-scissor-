# rock-paper-scissor-
its basic  rock paper scissor loop

import random
computer = random.choice(["rock", "paper", "scissors"])
you = input("enter your choice; rock, paper, scissors: ")

if you == computer:
    print("It's a tie!")
elif you == "rock" and computer == "scissors":
    print("You win! Rock beats scissors.")
elif you == "paper" and computer == "rock":
    print("You win! Paper beats rock.")
elif you == "scissors" and computer == "paper":
    print("You win! Scissors beats paper.")
else:
    print("Computer wins!")

print(f'computer chose :{computer}')
