# Lab Assignment 7 Upload your solution file in your GitHub Account

CIMB Savings Account Decorator

**Ricky Joe Sanglay**  
BS Computer Science

## Problem statement

CIMB is a digital bank that offers GSave and UpSave savings accounts.   As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%.
The benefits of the typical savings account is the same with the "Standard Savings Account" as compared to other banks.

The GSave account offers an interest rate of 2.5%.
Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%.
Benefits include the "Standard Savings Account" plus "with Insurance".

Develop a decorator pattern approach that will implement the given UML diagram:

![UML class diagram from the assignment handout](UML-Class-Diagram.png)

## Compile and run

Open this folder in a terminal with the JDK on your PATH. No external libraries are required.

```powershell
javac -d out BankAccount.java BankAccountDecorator.java SavingsAccount.java GSave.java UpSave.java Cimb.java
java -cp out Cimb
```

The demo prints the original balance of 10000.0 for each account and the projected balances of 10100.0, 10250.0, and 10400.0 for Savings Account, GSave, and UpSave.

The implementation uses the UML spelling `BankAccountDecorator` and stores the account number as a `String`. The setter accepts the integer used in the supplied driver. `showBenefits()` returns the text shown in the expected output. `setBankAccount(BankAccount)` is the public interface setter that supplies the wrapped account.
