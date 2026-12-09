
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>
#include <time.h>
#include <ctype.h>
#include <string.h>

// Function declarations
void user();
void delay(int number_of_seconds);
void clearInputBuffer();
bool isDuplicateGuess(int guesses[], int count, int guess);

void EasyDifficulty();
void MediumDifficulty();
void HardDifficulty();

// Global variables
int Min = 1;
int EasyMax = 20, MediumMax = 50, HardMax = 100;

int main()
{
    srand(time(NULL));

    printf("+===-*---------**---------*-===+\n");
    printf("    THE NUMBER GUESSING GAME\n");
    printf("+===-*---------**---------*-===+\n");

    user();

    while (true)
    {
        int DifficultyChoice = 0;

        printf("\nEnter the number of the chosen difficulty:\n");
        printf("[1] Easy [2] Medium [3] Hard\n-> ");

        if (scanf("%d", &DifficultyChoice) != 1)
        {
            printf("Invalid input! Please enter a number.\n");
            clearInputBuffer();
            continue;
        }

        switch (DifficultyChoice)
        {
            case 1:
                EasyDifficulty();
                break;

            case 2:
                MediumDifficulty();
                break;

            case 3:
                HardDifficulty();
                break;

            default:
                printf("Invalid choice!\n");
                break;
        }
    }

    return 0;
}

// Clear invalid keyboard input
void clearInputBuffer()
{
    int ch;

    while ((ch = getchar()) != '\n' && ch != EOF);
}

// Check for duplicate guesses
bool isDuplicateGuess(int guesses[], int count, int guess)
{
    for (int i = 0; i < count; i++)
    {
        if (guesses[i] == guess)
        {
            return true;
        }
    }

    return false;
}

// Username system
void user()
{
    char username[50];
    int usernameLimit = 20;

    while (true)
    {
        printf("\nPlease enter your username: ");

        if (fgets(username, sizeof(username), stdin) == NULL)
            return;

        username[strcspn(username, "\n")] = '\0';

        size_t usernameLength = strlen(username);

        if (usernameLength > usernameLimit)
        {
            printf("Exceeded the character limit [Maximum 20].\n");
        }
        else if (usernameLength == 0)
        {
            printf("Username cannot be empty.\n");
        }
        else
        {
            break;
        }
    }

    printf("Hello, %s!\n", username);
    delay(1);
}

// Delay function
void delay(int number_of_seconds)
{
    clock_t start_time = clock();

    while (clock() - start_time < number_of_seconds * CLOCKS_PER_SEC);
}

// EASY DIFFICULTY
void EasyDifficulty()
{
    int Guess;
    int Attempts = 10;

    int usedGuesses[10];
    int guessCount = 0;

    int EasyBot = rand() % (EasyMax - Min + 1) + Min;

    printf("The bot is thinking a number...\n");
    delay(1);

    while (Attempts > 0)
    {
        printf("\nEnter your guess: ");

        if (scanf("%d", &Guess) != 1)
        {
            printf("Invalid input! Enter a number.\n");
            clearInputBuffer();
            continue;
        }

        delay(1);

        if (Guess > EasyMax || Guess < Min)
        {
            printf("\nYou are outside the range...\n");
            continue;
        }

        // NEW: Check duplicate guesses
        if (isDuplicateGuess(usedGuesses, guessCount, Guess))
        {
            printf("\nYou already guessed this number! Try another.\n");
            printf("Attempts left: %d\n", Attempts);
            continue;
        }

        // Save new guess
        usedGuesses[guessCount] = Guess;
        guessCount++;

        if (Guess > EasyBot)
        {
            printf("\nToo high!\n");
            Attempts--;
        }
        else if (Guess < EasyBot)
        {
            printf("\nToo low!\n");
            Attempts--;
        }
        else
        {
            printf("\nYou guessed it!!\n");
            break;
        }

        printf("Attempts left: %d\n", Attempts);
    }

    if (Attempts == 0)
        printf("Game over! The number was %d.\n", EasyBot);

    printf("Your attempts left: %d\n", Attempts);
}

// MEDIUM DIFFICULTY
void MediumDifficulty()
{
    int Guess;
    int Attempts = 7;

    int usedGuesses[7];
    int guessCount = 0;

    int MediumBot = rand() % (MediumMax - Min + 1) + Min;

    printf("The bot is thinking a number...\n");
    delay(1);

    while (Attempts > 0)
    {
        printf("\nEnter your guess: ");

        if (scanf("%d", &Guess) != 1)
        {
            printf("Invalid input! Enter a number.\n");
            clearInputBuffer();
            continue;
        }

        delay(1);

        if (Guess > MediumMax || Guess < Min)
        {
            printf("\nYou are outside the range...\n");
            continue;
        }

        // NEW: Check duplicate guesses
        if (isDuplicateGuess(usedGuesses, guessCount, Guess))
        {
            printf("\nYou already guessed this number! Try another.\n");
            printf("Attempts left: %d\n", Attempts);
            continue;
        }

        // Save new guess
        usedGuesses[guessCount] = Guess;
        guessCount++;

        if (Guess > MediumBot)
        {
            printf("\nToo high!\n");
            Attempts--;
        }
        else if (Guess < MediumBot)
        {
            printf("\nToo low!\n");
            Attempts--;
        }
        else
        {
            printf("\nYou guessed it!!\n");
            break;
        }

        printf("Attempts left: %d\n", Attempts);
    }

    if (Attempts == 0)
        printf("Game over! The number was %d.\n", MediumBot);

    printf("Your attempts left: %d\n", Attempts);
}

// HARD DIFFICULTY
void HardDifficulty()
{
    int Guess;
    int Attempts = 3;

    int usedGuesses[3];
    int guessCount = 0;

    int HardBot = rand() % (HardMax - Min + 1) + Min;

    printf("The bot is thinking a number...\n");
    delay(1);

    while (Attempts > 0)
    {
        printf("\nEnter your guess: ");

        if (scanf("%d", &Guess) != 1)
        {
            printf("Invalid input! Enter a number.\n");
            clearInputBuffer();
            continue;
        }

        delay(1);

        if (Guess > HardMax || Guess < Min)
        {
            printf("\nYou are outside the range...\n");
            continue;
        }

        // NEW: Check duplicate guesses
        if (isDuplicateGuess(usedGuesses, guessCount, Guess))
        {
            printf("\nYou already guessed this number! Try another.\n");
            printf("Attempts left: %d\n", Attempts);
            continue;
        }

        // Save new guess
        usedGuesses[guessCount] = Guess;
        guessCount++;

        if (Guess > HardBot)
        {
            printf("\nToo high!\n");
            Attempts--;
        }
        else if (Guess < HardBot)
        {
            printf("\nToo low!\n");
            Attempts--;
        }
        else
        {
            printf("\nYou guessed it!!\n");
            break;
        }

        printf("Attempts left: %d\n", Attempts);
    }

    if (Attempts == 0)
        printf("Game over! The number was %d.\n", HardBot);

    printf("Your attempts left: %d\n", Attempts);
}
