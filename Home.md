**# Question 1**
class BankAccount {
 int accountNumber;
 double balance;
 String accountType;
 double interestRate;
 BankAccount(this.accountNumber, this.balance, this.accountType, this.interestRate);
 void deposit(double amount) {
 balance += amount;
 print("Deposited \$$amount. New balance: \$$balance");
 }
 void withdraw(double amount) {
 if (amount <= balance) {
 balance -= amount;
 print("Withdrew \$$amount. New balance: \$$balance");
 } else {
 print("Insufficient funds. Withdrawal canceled.");
 }
 }
 void addInterest() {
 double interestAmount = balance * (interestRate / 100);
 balance += interestAmount;
 print("Added interest. New balance: \$$balance");
 }
 void display() {
 print("Account Number: $accountNumber");
 print("Balance: \$$balance");
 print("Account Type: $accountType");
 print("Interest Rate: $interestRate%");
 }
}
void main() {
 // Creating two instances of the BankAccount class
 var account1 = BankAccount(1, 1000.0, "Savings", 1.5);
 var account2 = BankAccount(2, 2000.0, "Checking", 2.0);
 // Performing operations on the first account
 account1.deposit(500.0);
 account1.withdraw(200.0);
 account1.addInterest();
 // Displaying information for the first account
 account1.display();
 print(""); // Adding a newline for better separation
 // Performing operations on the second account
 account2.deposit(1000.0);
 account2.withdraw(500.0);
 account2.addInterest();
 // Displaying information for the second account
 account2.display();
}


