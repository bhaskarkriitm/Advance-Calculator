# Advance-CalculatoR
#Calculator Project in C++ (Console-based, fully functional)
#include <iostream>
#include <cmath>
using namespace std;

// Function for factorial
long long factorial(int n) {
    if (n < 0) return -1;
    long long fact = 1;
    for (int i = 1; i <= n; i++)
        fact *= i;
    return fact;
}

int main() {
    int choice;
    double a, b;

    do {
        cout << "\n====== ADVANCED CALCULATOR ======\n";
        cout << "1. Addition (+)\n";
        cout << "2. Subtraction (-)\n";
        cout << "3. Multiplication (*)\n";
        cout << "4. Division (/)\n";
        cout << "5. Power (x^y)\n";
        cout << "6. Square Root\n";
        cout << "7. Log (base 10)\n";
        cout << "8. Natural Log (ln)\n";
        cout << "9. Sin\n";
        cout << "10. Cos\n";
        cout << "11. Tan\n";
        cout << "12. Factorial\n";
        cout << "0. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {

        case 1:
            cout << "Enter two numbers: ";
            cin >> a >> b;
            cout << "Result = " << a + b << endl;
            break;

        case 2:
            cout << "Enter two numbers: ";
            cin >> a >> b;
            cout << "Result = " << a - b << endl;
            break;

        case 3:
            cout << "Enter two numbers: ";
            cin >> a >> b;
            cout << "Result = " << a * b << endl;
            break;

        case 4:
            cout << "Enter two numbers: ";
            cin >> a >> b;
            if (b != 0)
                cout << "Result = " << a / b << endl;
            else
                cout << "Error: Division by zero\n";
            break;

        case 5:
            cout << "Enter base and exponent: ";
            cin >> a >> b;
            cout << "Result = " << pow(a, b) << endl;
            break;

        case 6:
            cout << "Enter number: ";
            cin >> a;
            if (a >= 0)
                cout << "Result = " << sqrt(a) << endl;
            else
                cout << "Error: Negative input\n";
            break;

        case 7:
            cout << "Enter number: ";
            cin >> a;
            if (a > 0)
                cout << "Result = " << log10(a) << endl;
            else
                cout << "Error: Invalid input\n";
            break;

        case 8:
            cout << "Enter number: ";
            cin >> a;
            if (a > 0)
                cout << "Result = " << log(a) << endl;
            else
                cout << "Error: Invalid input\n";
            break;

        case 9:
            cout << "Enter angle in radians: ";
            cin >> a;
            cout << "Result = " << sin(a) << endl;
            break;

        case 10:
            cout << "Enter angle in radians: ";
            cin >> a;
            cout << "Result = " << cos(a) << endl;
            break;

        case 11:
            cout << "Enter angle in radians: ";
            cin >> a;
            cout << "Result = " << tan(a) << endl;
            break;

        case 12:
            int n;
            cout << "Enter integer: ";
            cin >> n;
            if (n >= 0)
                cout << "Result = " << factorial(n) << endl;
            else
                cout << "Error: Negative number\n";
            break;

        case 0:
            cout << "Exiting Calculator...\n";
            break;

        default:
            cout << "Invalid choice! Try again.\n";
        }

    } while (choice != 0);

    return 0;
}
