# Commands

The commands written on this page may change in the future. Please also check the last updated dated compared to the version your using. 

**Written for:** 0.0.1-Pre

## User commands

### Balance

```
/Balance ["player"/"bank"] [player name/player name "." bank name]
```

This will give you all your balances (one balance per currency) as well as your ``total worth`` which is the sum of all your currencies exchanged into the default currency (note that a currency may not have a exchange rate and therefore will not be in the total worth

#### Permissions

For viewing your own balance

>> eco.cmd.balance.self

For viewing other peoples balances (must have your own permission too)

>> eco.cmd.balance.other

### Bank

```
/bank create <name>
```

This will create a new account with you as the owner

#### Permissions

>> eco.cmd.bank.create

### Exchange

```
/Exchange <original currency> <new currency> <amount to exchange>
```

This will exchange one currency to another. Both currencies should have exchange rates (the currency will not be suggested if it is not exchange-able) 

#### Permissions

>> eco.cmd.exchange

### Pay

```
/Pay <account type> <account id> <currency> <amount>
```

| Name | Type |
| ---- | ---- |
| account Type | Fixed word |
| account id | Depends (see below) |
| Currency | Currency id or symbol |
| amount | number above 0 |

This will allow you to pay from your balance to another account. 

| Account Types | Account Id | Type | Example |
| ------------- | ---------- | ---- | ------- |
| Player | Player name | Online or offline player name | ``/pay player mosemister £ 50`` |

#### Permission

>> eco.cmd.pay

## Admin commands

### Add currency

```
/Currency add <symbol> <name> [single display name] [multiple display name] [short display name] [worth]
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| symbol | word | The symbol of the currency |
| name | word | The name used on the id of the currency |
| single display name | word | The name of the currency when used in singular context |
| multiple display name | word | The name of the currency when used in plural context |
| short display name | word | The short name (typically initials) of the currency |
| worth | number above 0 | The exchange rate of the currency compared to 1 |

This will add a currency into the system for plugins to use (including exchange into)

#### Permission

>> eco.cmd.currency.add

### Remove currency

```
/currency remove <currency> [exchange to]
```

This will attempt to remove a currency from the server. The conditions for removal are that no account has a balance with the currency. For this reason there is a ``exchange to`` argument that will exchange the accounts balance to that currency if detected. 

#### Permission

>> eco.cmd.currency.remove

### Set default currency

```
/Currency set default <currency>
```

| Name | Type |
| ---- | ---- |
| currency | Currency id or symbol |

This will set the specified currency to default

#### Permission

>> eco.cmd.currency.set.default

### Set exchange value

```
/Currency set exchange <currency> [value]
```

Sets the exchange value of a currency. Setting the value to 0 or not providing one will remove the exchange value

#### Permission

>> eco.cmd.currency.set.exchange

### Give Eco

```
/EcoTools give <player> <currency> <amount>
```

| Name | Type |
| ---- | ---- |
| player | Online or Offline player name |
| currency | Currency id or symbol |
| amount | number greater then 0 |

This will give the player the money specified

#### Permission

>> eco.cmd.tools.give







