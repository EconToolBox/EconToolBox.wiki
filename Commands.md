# Commands

The commands written on this page may change in the future. Please also check the last updated dated compared to the version your using. 

**Written for:** 0.0.1-Pre

## User commands

### Balance

> /Balance

| Other ways |
| ---------- |
| /Bal |

This will give you all your balances (one balance per currency) as well as your ``total worth`` which is the sum of all your currencies exchanged into the default currency (note that a currency may not have a exchange rate and therefore will not be in the total worth

#### Permissions

For viewing your own balance

>> eco.cmd.balance.self

For viewing other peoples balances (must have your own permission too)

>> eco.cmd.balance.other

### Exchange

> /Exchange <Original currency> <New currency> <Amount to exchange>

This will exchange one currency to another. Both currencies should have exchange rates (the currency will not be suggested if it is not exchange-able) 

#### Permissions

>> eco.cmd.exchange

### Pay

> /Pay <Account type> <Account id> <currency> <amount>

This will allow you to pay from your balance to another account. 

| Account Types | Account Id | Example |
| ------------- | ---------- | ------- |
| Player | Player name | ``/pay player mosemister £ 50`` |

#### Permission

>> eco.cmd.pay

