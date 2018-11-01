# **At a high level the library needs to solve the following business needs**
* Track a user’s account balance
* Manage account transactions in the form of debits (withdrawals) and credits (deposits).
* Allow a user to transfer money to another user/account.
* Keep a history of last N transactions.
# **System requirements**
* A virtual wallet is used to access one or more transaction accounts. A user can have multiple transaction accounts. For the sake of this tech challenge, a user will have a single wallet and all access to the transaction account(s) needs to be provide by the wallet interface.
* The library should provide clear public endpoints to
* Create a new wallet for a user
* Return current account balance
* Perform a withdrawal transaction on an account
* Perform a deposit transaction on an account
* Perform a transfer from one account to another account
* Return last N transactions for an account
* A transaction is identified with a globally unique identifier and has a timestamp attribute indicating when the
transaction occurs.
* A withdrawal transaction is one that reduces the account balance with the given transaction amount.
* A deposit transaction is one that increases the account balance with the given transaction amount.
* At any given time the library should ensure that no further withdrawal transactions can be made if the account
balance goes to $0
* The library needs to handle all the operations correctly if the library is accessed in a concurrent manner. e.g.
multiple concurrent access to withdrawal, deposit & reversal transactions need to ensure that the user balance is
maintained correctly.
* Design and implement appropriate Java classes demonstrating good Object-Oriented Design principles.
* Define and implement appropriate exception classes.
* Include appropriate unit/integration tests coverage including any concurrent usage of library
* Make sure to document the public interfaces appropriately.
* You can consider using an appropriate in-memory store for persisting the relevant records.
* There are no restrictions on how data is stored as as long as system constraints are not violated.
* There are no restrictions on usage of any open source frameworks e.g.Spring, Hibernate etc
* There is no specific requirements to build any form of user interface for this tech challenge.

 