import random

print("===================================")
print("WELCOME TO NUMBER GUESSING GAME")
print("===================================")

best_score = None

while True:

    print("\nChoose Difficulty")
    print("1. Easy (1-20)")
    print("2. Medium (1-50)")
    print("3. Hard (1-100)")

    choice = input("Enter your choice (1/2/3): ")

    if choice == "1":
        start = 1
        end = 20

    elif choice == "2":
        start = 1
        end = 50

    elif choice == "3":
        start = 1
        end = 100

    else:
        print("Invalid Choice")
        continue

    secret_number = random.randint(start, end)

    attempts = 0

    while True:

        guess = int(input(f"\nGuess a number between {start} and {end}: "))

        attempts += 1

        if guess < secret_number:
            print("Too Low!")

        elif guess > secret_number:
            print("Too High!")

        else:
            print("Congratulations! You guessed correctly.")
            break

    print("\nAttempts:", attempts)

    if best_score is None or attempts < best_score:
        best_score = attempts
        print("New Best Score!")

    print("Best Score:", best_score)

    play = input("\nDo you want to play again? (yes/no): ")

    if play.lower() != "yes":
        print("\nThank you for playing!")
        break


