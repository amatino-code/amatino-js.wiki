[Documentation](https://github.com/amatino-code/amatino-js/wiki/Documentation) > Transaction

A Transaction is an exchange of value between two or more [Accounts](https://github.com/amatino-code/amatino-js/wiki/Account). For example, the raising of an invoice, the incrurring of a liability, or the receipt of a payment. Many Transactions together, each touching the same Account, form an Account Ledger, and the cumulative sum of the Transactions form an Account Balance.

Transactions are composed of [Entries](https://github.com/amatino-code/amatino-js/wiki/Entry), each of which includes a debit or credit (The fundamental [Sides](https://github.com/amatino-code/amatino-js/wiki/Side)). The sum of all debits and credits in all the Entries that compose a Transaction must always equal zero.

Transactions may be retrieved and created in arbitrary units, either a Global Units or Custom Units. Amatino will transparently handle all unit conversions. For example, a Transaction could be created in Australian Dollars, touch an Account denominated in Pounds Sterling, and be retrieved in Bitcoin.