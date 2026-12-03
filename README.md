
# SecureBank Terminal – RFID and PIN-Based ATM Transaction Simulator with PC Database Integration

<p align="center">
  <b>An Embedded Systems Project using LPC2148, RFID Authentication, PIN Verification and Linux-Based Banking Database</b>
</p>

## 📌 Project Overview

**SecureBank Terminal** is an embedded-based ATM transaction simulator developed using the LPC2148 microcontroller. It provides a secure authentication mechanism using RFID cards and PIN verification.

The system communicates with a PC-based banking database through UART serial communication. The PC-side application is developed in C and manages user information, account balances, PIN verification and transaction records using data structures and file handling.

The project demonstrates the integration of embedded systems, hardware interfaces, serial communication and database management.

## 🎯 Project Objectives

- Develop an ATM transaction simulator using the LPC2148 microcontroller.
- Implement two-level authentication using RFID and PIN verification.
- Establish serial communication between the microcontroller and a Linux-based PC.
- Perform banking operations such as balance enquiry, deposit and withdrawal.
- Implement PIN change functionality.
- Maintain transaction history using linked lists and file handling.
- Display transaction information through a 16x2 LCD.

## ✨ Key Features

- **RFID Authentication:** Identifies users through RFID cards.
- **PIN Verification:** Provides an additional authentication layer.
- **Balance Enquiry:** Displays the current account balance.
- **Cash Deposit:** Adds the entered amount to the account balance.
- **Cash Withdrawal:** Checks available balance before processing withdrawals.
- **PIN Change:** Allows users to update their banking PIN.
- **Mini Statement:** Displays the last three transactions.
- **Transaction Logging:** Maintains transaction details and timestamps.
- **UART Communication:** Enables communication between LPC2148 and the PC.
- **LCD Display:** Displays authentication status and transaction results.
- **Session Timeout:** Uses a 30-second keypad input timeout as described in the project design.

## 🛠️ Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 Microcontroller | Main processing unit |
| RFID Reader | Reads RFID card information |
| RFID Cards | User identification |
| 16x2 LCD Display | Displays system messages |
| 4x4 Matrix Keypad | PIN and transaction input |
| MAX232 | UART voltage level conversion |
| USB-to-UART Converter / DB-9 Cable | PC serial communication |
| Buzzer | Audio indication |

## 💻 Software Requirements

- Embedded C Programming
- C Programming
- Keil uVision IDE
- Flash Magic
- GCC Compiler
- Linux Operating System

## 🏗️ System Architecture

The project consists of two major sections:

### 1. Microcontroller Side (MCU)

The LPC2148 acts as the ATM front-end controller.

Responsibilities:
- Read RFID card information through UART.
- Display messages on the LCD.
- Accept PIN and transaction inputs through the keypad.
- Send authentication and transaction requests to the PC.
- Receive responses from the PC.
- Display transaction results to the user.

### 2. PC Side (Linux)

The PC-side application is developed using C programming.

Responsibilities:
- Receive RFID card information through UART.
- Validate RFID cards and PINs.
- Maintain user account information.
- Process banking transactions.
- Store account and transaction details in files.
- Maintain transaction history using linked lists.
- Send responses to the microcontroller.

## 🔄 Working Procedure

1. The user places an RFID card near the RFID reader.
2. The RFID reader sends the card information to the LPC2148.
3. The microcontroller forwards the card number to the PC through UART.
4. The PC checks whether the RFID card exists in the user database.
5. If the card is valid, the LCD prompts the user to enter a PIN.
6. The user enters the PIN using the 4x4 keypad.
7. The PC verifies the PIN against the stored user information.
8. After successful authentication, the ATM menu is displayed.
9. The user selects the required banking operation.
10. The PC processes the request and updates the account information.
11. The result is sent back to the microcontroller.
12. The LCD displays the transaction status and updated balance.

## 🏦 ATM Operations

### 1. Balance Enquiry
Retrieves and displays the user's current account balance.

### 2. Deposit
Accepts a deposit amount, updates the account balance and records the transaction.

### 3. Withdrawal
Checks the available account balance. If sufficient funds are available, the amount is deducted and the transaction is recorded.

### 4. PIN Change
Allows the authenticated user to enter and confirm a new PIN. The PC-side database is updated after successful verification.

### 5. Mini Statement
Retrieves and displays the last three transactions from the transaction history.

### 6. Exit
Ends the current session and returns the system to the initial RFID waiting state.

## 🔌 UART Communication

UART is used as the communication interface between the LPC2148 microcontroller and the Linux-based PC application.

The communication follows predefined message formats.

**MCU to PC:**

| Operation | Message Format |
|---|---|
| RFID Card | `#CARD:12345678$` |
| PIN Authentication | `#CARD:12345678#PIN:4321$` |
| Balance Enquiry | `#TXN:BALANCE#REQ$` |
| Deposit | `#TXN:DEPOSIT#AMOUNT:1000$` |
| Withdrawal | `#TXN:WITHDRAW#AMOUNT:500$` |
| PIN Change | `#PINCHANGE#NEWPIN$` |
| Mini Statement | `#MINISTMT#REQ$` |

**PC to MCU:**

| Response | Message Format |
|---|---|
| Successful Login | `@OK#LOGIN_SUCCESS$` |
| Invalid Card | `@ERR#INVALID_CARD$` |
| Invalid PIN | `@ERR#INVALID_PIN$` |
| Balance Response | `@OK#BALANCE:5300$` |
| PIN Changed | `@OK#PINCHANGED$` |
| Insufficient Balance | `@ERR#INSUFFICIENT_BALANCE$` |
| PIN Change Failed | `@ERR#PINCHANGE_FAILED$` |

## 🗃️ Database Management

The PC-side application uses C data structures and file handling to manage banking information.

**User Information:**
- RFID card ID
- User PIN
- User name
- Account balance

**Transaction Information:**
- RFID card ID
- Transaction type
- Transaction amount
- Transaction timestamp

A linked list is used to maintain transaction records and retrieve the most recent three transactions for the mini statement.

## 🔐 Security Features

- RFID-based user identification.
- PIN-based authentication.
- Account balance validation before withdrawal.
- PIN verification before banking operations.
- Error handling for invalid cards and incorrect PINs.
- Session timeout mechanism.

## 🚀 Applications

- Embedded systems learning.
- Microcontroller and peripheral interfacing.
- RFID-based authentication systems.
- UART serial communication projects.
- Banking transaction simulation.
- C programming and data structure applications.

## 🔮 Future Enhancements

- Add biometric authentication.
- Implement encrypted communication between MCU and PC.
- Add graphical monitoring on the PC.
- Improve transaction security and access control.
- Integrate a dedicated database management system.
