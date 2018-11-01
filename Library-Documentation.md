### List<TransactionStatement> getTransactions();
* This function return a list of all Transaction that occurred in this wallet 
* Transaction includes : transactionID; type; amount; toAccountID; fromAccountID;walletID; status
### Map<Integer, Account> getTransactionAccounts();
* This function return a hash map of the all the accounts in the wallet with the key the account ID
### int getWalletID();
* This return the wallet ID
### String getHolderName();
* This return the holder name
### void setHolderName(String holderName);
* This set the Holder Name
### String getPassword();
* This return the password of the wallet
### void setPassword(String password);
* This set the password of the wallet
### int getHolderID();
### void setHolderID(int holderID);
### String getHolderAddress();
### void setHolderAddress(String holderAddress);
### Timestamp getOpenDate();
### double getTotalBalance();
### int getNoOfTransactionAccounts();
### double calculateTotalBalance();
### int AddTransactionAccount(String name, double balance, String password);
### void AddTransactionAccount(Account t, String password);
### boolean withdraw(double amount, Account t, String password);
### boolean withdraw(double amount, int accountID, String password);
### boolean deposit(double amount, Account t, String password);
### boolean deposit(double amount, int accountID, String password);
### boolean TransferToAccount(int fromAccountID, int toAccountID, double amount, String password);
### void print();
### List<Transaction> getTransactions(int accountID, int numOfTransactions, String password);
### boolean transferToWallet(Wallet toWallet, int toAccountID, int fromAccountID, double amount, String password);
### boolean verifyBalance(String password);
### boolean compareTo(Wallet w);
### Account getAccount(int id, String password);
### boolean transactionReversal(int TransactionID, String password);