# Simple-calculator
A simple calculator made in C++ code. The bottom line is that you put the first number first, then choose an arithmetic action (+ - * / &amp; — binary; % ^ ! — unary;), if your chosen action is binary, then you need to enter the second number. Written by a 14-year-old, during his third C++ lesson. The idea and the essence were invented by him.
#include <iostream>
#include <cmath>

int main() {
    double number;
    char operation;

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
