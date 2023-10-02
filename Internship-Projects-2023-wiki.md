# Java Text-Based Games

Welcome, This comprehensive guide delves into three captivating text-based games, all implemented in Java: "Guess The Number," "Guess The Word," and "Hangman." Each game offers a distinct challenge and serves as an excellent platform for both learning and entertainment. This document provides in-depth explanations, game mechanics, and coding structures for each game.

## Table of Contents

1. [Guess The Number](#guess-the-number)
2. [Guess The Word](#guess-the-word)
3. [Hangman Game](#hangman-game)

## Guess The Number

### Overview

**Guess The Number** is a classic number-guessing game that offers players an engaging challenge. The game generates a random number within the range of 1 to 75, and players must correctly guess this number within five attempts.

### How to Play

1. Players are prompted to enter a number between 1 and 75.
2. After each guess, the program provides feedback, indicating whether the guess is too high or too low.
3. If the player successfully guesses the correct number, they emerge victorious.
4. If all five attempts are exhausted without a correct guess, the game concludes, revealing the correct number.

### Code Structure

- The `Random` class is employed to generate a random number.
- User input is managed using a `Scanner` object.
- A loop structure (typically a `while` loop) oversees the game's flow and feedback provision.
- Conditional statements (`if-else`) compare the player's guess to the randomly generated number.
- The game concludes by displaying a message that reveals the correct number if the player runs out of attempts.

## Guess The Word

### Overview

**Guess The Word** is a word-guessing game that challenges players to guess a concealed word letter by letter. The game selects a random word from a predefined list, presenting an enjoyable and educational experience.

### How to Play

1. Players guess the word by providing one letter at a time.
2. A limited number of incorrect guesses is allowed.
3. The program displays the player's progress, revealing correctly guessed letters.
4. Victory is achieved by guessing the entire word before reaching the maximum allowable incorrect guesses.
5. If the maximum incorrect guess count is reached, the game concludes.

### Code Structure

- A predefined list of words serves as the pool from which a random word is selected.
- User input is managed using a `Scanner` object.
- A loop structure controls the game's progression, tracks progress, and provides feedback.
- Progress tracking and feedback on incorrect guesses are provided within the game loop.
- The game concludes with a message indicating victory or defeat.

## Hangman Game

### Overview

**Hangman Game** is a word-guessing game infused with the excitement of the classic Hangman concept. The game selects a random word, and players must guess it letter by letter before a hangman meets his fate.

### How to Play

1. Players guess the word one letter at a time.
2. A maximum number of incorrect guesses (typically 6) is allowed.
3. The program displays the player's progress, indicating where correct letters fit in the word.
4. Victory is achieved by guessing the entire word before reaching the maximum allowable incorrect guesses.
5. If the maximum incorrect guess count is reached, the game concludes.

### Code Structure

- A predefined list of words is used for word selection.
- User input is managed using a `Scanner` object.
- A loop structure controls turns and provides feedback to the player.
- The game loop handles progress tracking, incorrect guess counting, and visualization of the hangman's fate.
- The game concludes with a message indicating victory or loss.

## Conclusion

These text-based games offer not only entertainment but also valuable learning opportunities for Java programming. Key programming concepts such as random number generation, user input handling, loop structures, and conditional statements are integral to these games. Feel free to explore, modify, and extend these games to tailor them to your preferences and learning objectives. Enjoy the journey of both gaming and coding!