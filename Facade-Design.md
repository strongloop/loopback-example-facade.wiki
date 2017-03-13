### Facade 

* **Accounts API:**
       Provides models for users to create and query all types of bank accounts
   * Data:
  ```
  {
     "AccountType": "string",
     "CustomerNumber": "string"
  }
  ```

   * before creating an account it calls the account number generator
   * Any cash deposit will be preceded by checking a CashMonitoringReport microservice
 
               URLs                                |         Desc 
   ------------------------------------------------|------------------------------------------
   POST: /RetailBanking/Accounts                   |  `AccountType = "Savings", "Checking"`  
   GET:  /RetailBanking/Accounts ?AccountNumber=   |
   POST: /RetailBanking/Debit                      | 
   POST: /RetailBanking/Credit                     |
   POST: /RetailBanking/Cheques                    |
   POST: /Retailbanking/Deposit                    |
   POST: /Loan/Accounts                            |  `AccountType = "Mortgage", "Personal"`
   GET:  /Loan/Accounts ?AccountNumber=            |
   POST: /Loan/Payments                            |
   POST: /Wholesale/Accounts                       |  `AccountType = "Pension", "International"`
   GET:  /Wholesale/Accounts ?AccountNumber=       |   
   POST: /Commercial/Accounts                      |  `AccountType = "CertificateOfDeposits", "LetterOfCredit"`
   GET:  /Commercial/Accounts ?AccountNumber=      |
   POST: /Wholesale/LetterOfCredit                 |
   POST: /Customer/CashMonitoringReport            | accessible only to tellers


* **Customer API:**
   * Provides models for users to create and query customers for all banking domains 
   * Data:
   
  ```
  {
     "Address": "string",
     "SSN": "string",
     "Identification": "string"
  }
  ```

               URLs                                |         Desc 
   ------------------------------------------------|------------------------------------------
   POST: /Personal/Customer                        |  `AccountType = "Savings", "Checking"`  
   POST: /Business/Customer                        |
   GET: /Personal/Customer ?CustomerNumber=        | 
   GET: /Business/Customer ?CustomerNumber=        |


### Microservices 

* **Account Number Generator:**
  * Creates new account numbers
  * interacts with core banking to generate account numbers
     * POST: /GenerateAccount

* **Customer:**
  * Creates new customers and queries customers
  * interacts with core banking to generate customer numbers
    * POST: /Customer
    * GET: /Customer ?CustomerNumber= &id= 
  
* **Retail Account:**
   * Creates new checking or savings account and queries retail accounts
   * after creation of an account it creates a new account summary in core banking
      * POST: /Account
      * GET: /Account ?CustomerNumber=
      * GET: /Account ?AccountNumber=
* **CashMonitoringReport:**
   * handles calls to a cash transactions monitoring system to avoid money laundering
     * POST: /Customer/CashReporting
     * GET: /Customer/CashReporting ?CustomerNumber=

* **Loan Account:**
  * Creates new loan accounts and queries loan accounts
  * after creation of an account it creates a new account summary in core banking
    * POST: /Account
    * GET: /Account ?CustomerNumber=
    * GET: /Account ?AccountNumber=

* **Transactions:**
  * submits transactions on accounts in core-banking 
  * A debit transaction in one account will result in a credit transaction in another account.
    * POST: /Transaction
    * GET: /Transaction ?AccountNumber= 
    * Implements the transactions on accounts.

* **AchTransactions:**
  * submits ACH transactions for bank to bank transfer
  * Implements ACH transactions, makes calls to ACH clearing house.
    * POST: /Transaction
    * GET: /Transaction ?AccountNumber= 
    
* **SwiftTransactions:**
  * submits swift transactions for international transfers
  * Implements call to swift gateways.
    * POST: /Transaction
    * GET: /Transaction ?AccountNumber= 
    
* **CashTransactions:**
  * handles teller transactions
  * after posting the transaction, notifies any Cash Reporting/Money Laundering/Cash monitoring system.
    * POST: /Transaction
    * GET: /Transaction ?AccountNumber= 
    
* **Account Summary:**
   * Updates summary data in core-banking, updated with monthly details for average balance, etc
     * POST: /Account
     * GET: /Account ?AccountNumber=