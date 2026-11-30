import random

WORDS = ["python", "computer", "program", "science", "college"]

def play_hangman():
    word = random.choice(WORDS)
    guessed_letters = []
    wrong_guesses = 0
    max_wrong_guesses = 6

    print("===== CODEALPHA HANGMAN GAME =====")
    print("Guess the hidden word one letter at a time.")
    print("You have 6 incorrect guesses.\n")

    while wrong_guesses < max_wrong_guesses:
        display_word = ""
        for letter in word:
            if letter in guessed_letters:
                display_word += letter + " "
            else:
                display_word += "_ "

        print("\nWord:", display_word)
        print("Incorrect guesses:", wrong_guesses, "/", max_wrong_guesses)
        print("Guessed letters:", ", ".join(guessed_letters) if guessed_letters else "None")

        guess = input("Enter one letter: ").lower().strip()

        if len(guess) != 1 or not guess.isalpha():
            print("Please enter exactly one alphabet letter.")
            continue

        if guess in guessed_letters:
            print("You already guessed that letter. Try another.")
            continue

        guessed_letters.append(guess)

        if guess in word:
            print("Correct guess!")
            if all(letter in guessed_letters for letter in word):
                print("\nCongratulations! You guessed the word:", word)
                return
        else:
            wrong_guesses += 1
            print("Wrong guess!")

    print("\nGame over! The word was:", word)

if __name__ == "__main__":
    play_hangman()
