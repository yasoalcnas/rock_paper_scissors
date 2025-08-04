# rock_paper_scissors
import random

print("Hello")
print("Name My Game -----> (rock, paper, scissors)")

score_player = 0
score_computer = 0
numper_item_choice_computer = [1, 2, 3]


def play():
  global score_player, score_computer
  print("""
    rock = 1
    paper = 2
    scissors = 3
    """)
  user_choice_item = int(input("Enter Your Choice Item: "))

  if user_choice_item <= 0 or user_choice_item >= 4:
    print("This number is not in the list.")
    return

  print("You Choose", user_choice_item)

  if user_choice_item == 1:
    print("You Choose", "rock")
  elif user_choice_item == 2:
    print("You Choose", "paper")
  elif user_choice_item == 3:
    print("You Choose", "scissors")

  chosen_computer = system_choice_computer_item()
  comparison(user_choice_item, chosen_computer)


def exit_game():
  print("Thank You For Playing My game")
  quit()


def system_choice_computer_item():
  list_item = ["rock", "paper", "scissors"]
  chosen_computer = random.choice(numper_item_choice_computer)
  print("Computer Chosen:", chosen_computer)

  if chosen_computer == 1:
    print("Computer Choose", list_item[0])
  elif chosen_computer == 2:
    print("Computer Choose", list_item[1])
  elif chosen_computer == 3:
    print("Computer Choose", list_item[2])

  return chosen_computer


def comparison(user_choice_item, chosen_computer):
  global score_player, score_computer
  if user_choice_item == chosen_computer:
    print("Draw", score_computer , score_player)
  elif (user_choice_item == 1 and chosen_computer == 3) or \
       (user_choice_item == 2 and chosen_computer == 1) or \
       (user_choice_item == 3 and chosen_computer == 2):
    score_player += 1
    print("You Win", "score computer= ", score_computer, ",score player= ",
          score_player)
   
  else:
    score_computer += 1
    print("You Lose", "score computer= ", score_computer, ",score player= ",
          score_player)
    
  loop_game()


def loop_game():
  while True:
    request = input("Enter Your Choice (Play = 1 or Exit = 2): ")
    if request == "2":
      exit_game()
    elif request == "1":
      play()


ask_name = input("Enter Your Name: ")
print("Welcome", ask_name)

request = input("Enter Your Choice (Play = 1 or Exit = 2): ")

if request == "1":
  play()
elif request == "2":
  exit_game()
