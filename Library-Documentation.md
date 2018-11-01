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
* This function return the password of the wallet
### void setPassword(String password);
* This function set the password of the wallet
### int getHolderID();
* This function returns the Holder ID
### void setHolderID(int holderID);
* This function set the holder ID of the wallet
### String getHolderAddress();
* This function returns the holder address of the wallet
### void setHolderAddress(String holderAddress);
* This function set the holder address of the wallet
### Timestamp getOpenDate();
* This function returns the open date of the wallet
### double getTotalBalance();
* This function returns the total balance of the wallet
### int getNoOfTransactionAccounts();
* This function returns the number of accounts in the wallet
### double calculateTotalBalance();
* This function iterate through every account to calculate the balance of the wallet
### int AddTransactionAccount(String name, double balance, String password);
* This function adds an Account and returns the id of this Transaction account
### void AddTransactionAccount(Account t, String password);
* This function adds an Account that already exist to the wallet
### boolean withdraw(double amount, Account t, String password);
* This function withdraw from an Account the specified amount and return a boolean to state the success or the failure of the operation
### boolean withdraw(double amount, int accountID, String password);
* This function withdraw from an Account the specified amount and return a boolean to state the success or the failure of the operation
### boolean deposit(double amount, Account t, String password);
* This function deposit from an Account the specified amount and return a boolean to state the success or the failure of the operation
### boolean deposit(double amount, int accountID, String password);
* This function deposit to an Account the specified amount and return a boolean to state the success or the failure of the operation
### boolean TransferToAccount(int fromAccountID, int toAccountID, double amount, String password);
* This function transfer from an Account to another account in the same wallet the specified amount and return a boolean to state the success or the failure of the operation
### void print();
* This function prints all attributes of the wallet
### List<Transaction> getTransactions(int accountID, int numOfTransactions, String password);
* This function returns a list of the recent transactions with a specific limit of number of transactions specified
### boolean transferToWallet(Wallet toWallet, int toAccountID, int fromAccountID, double amount, String password);
* This function transfer from a wallet to another the specified amount and return a boolean to state the success or the failure of the operation
### boolean verifyBalance(String password);
* This verifies the Balance make sure the balance is accurate by checking all the transactions and that should add up to the balance and return a boolean to specify if the balance is miscalculated for any reason
### boolean compareTo(Wallet w);
* This function compare the balance of two wallets and returns true if the current wallet has a higher balance
### Account getAccount(int id, String password);
* This function returns an account of the specified account ID
### boolean transactionReversal(int TransactionID, String password);
* This function reverse any transaction 