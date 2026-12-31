# Simple Calculator

A small C++ console calculator. Enter a number, then an arithmetic operation.

## Operations

**Binary** (require a second number):
- `+` — addition
- `-` — subtraction
- `*` — multiplication
- `/` — division
- `&` — remainder (division with remainder)
- `^` — power (exponentiation)

**Unary** (no second number needed):
- `%` — percent (number / 100)
- `!` — factorial

## Usage

1. Enter the first number.
2. Enter an operation.
3. If the operation is binary, enter the second number.

Type `?` as the operation to see the list of operations.

## How to run

Compile with any C++ compiler, for example:

    g++ calculator.cpp -o calculator
    ./calculator

Or paste the code into any online C++ compiler and run it.

## Notes

- Division by zero is handled with an error message.
- Remainder by zero is handled with an error message.
- `0` to a non-positive power is reported as undefined.
- Factorial is intended for non-negative integers only.
- Enter a number first, then type `?` as the operation to see the list.

## About

Written while learning C++ (day 3). First mini-project.

## Before the code

Don't forget to connect the libraries and add double and char at the beginning. For those who don't understand, just paste this in front of the code:

'#include <iostream>'
'#include <cmath>'

int main() {
    double number;
    char operation;

## Code

    std::cout << "Число: ";
    std::cin >> number;

    std::cout << "Операция (? — список): ";
    std::cin >> operation;

    if (operation == '?') {
        std::cout << "+ - * / & % ^ !\n";
        return 0;
    }

    if (operation == '%') {
        std::cout << "Ответ: " << number / 100 << "\n";
        return 0;
    }

    if (operation == '!') {
        double result = 1;
        int n = (int)number;
        for (int i = 1; i <= n; i++) {
            result = result * i;
        }
        std::cout << "Ответ: " << result << "\n";
        return 0;
    }

    double secondNumber;
    std::cout << "Второе число: ";
    std::cin >> secondNumber;

    if (operation == '+') {
        std::cout << "Ответ: " << number + secondNumber << "\n";
    } else if (operation == '-') {
        std::cout << "Ответ: " << number - secondNumber << "\n";
    } else if (operation == '*') {
        std::cout << "Ответ: " << number * secondNumber << "\n";
    } else if (operation == '/') {
        if (secondNumber == 0) {
            std::cout << "Делить на ноль нельзя.\n";
        } else {
            std::cout << "Ответ: " << number / secondNumber << "\n";
        }
    } else if (operation == '&') {
        if (secondNumber == 0) {
            std::cout << "Делить на ноль с остатком нельзя.\n";
        } else {
            std::cout << "Ответ: " << std::fmod(number, secondNumber) << "\n";
        }
    } else if (operation == '^') {
        if (number == 0 && secondNumber <= 0) {
            std::cout << "Неопределённо.\n";
        } else {
            std::cout << "Ответ: " << std::pow(number, secondNumber) << "\n";
        }
    } else {
        std::cout << "Неизвестная операция.\n";
    }

    return 0;
}
