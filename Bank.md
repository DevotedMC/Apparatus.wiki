# Physical blocks needed:

## Bank block (lored enderchest).

A bank block which stores the central reserve in numbered accounts. For
launch I want either only diamonds or dia, iron, and xp.

On the bank block creation, a master fund is created which is the 'reserve' this is the total amount of diamonds in the bank.


## ATM block (enderchest).

This block will have a GUI allowing players to interact with it, hit it with diamonds to deposit to their account and use it to withdraw diamonds.

Upon hitting an ATM block the first time, a subgroup under the bank block is created. This is the account the user holds with the ATM. 

# Namelayer components

New permissions: MasterWithdrawal, Tax, CreateFund, AccessAccount, CreateCheck, ListAccounts

MasterWithdrawl: This permission allows the user to withdraw from anyone's specific account from an ATM. OWNERS

Tax: This permission allows the user to set the configurable taxes to be paid (either time-based or fee-based on atm usage) OWNERS

CreateFund: This permission allows the creation of government funds and to allow others to access that account. OWNERS

AccessAccount: This permission allows for a user to make an account, or access it. MEMBERS

CreateCheck: This allows a user to hit an ATM with a piece of paper and make a redeemable check. Labels the check with the amount to pull, as well as coordinates to the ATM it was made at.

ListAccounts: List all accounts and balances, either at ATM or BankBlock.

Next, the ATM aspect.

The ATM will be an enderchest, hopefully with a unique ingame particle
effect to make it look different.

Players can hit the chest with a diamond, iron, or xp bottle to deposit to
their account.

Players can use the enderchest to view or withdraw money.

If a raider breaks the ATM block it will drop 1% of the reserve capped at a
max of 50 dia dropped and slightly higher maxes for the other two
currencies.

Would a /pay 'check' be too OP at this point?