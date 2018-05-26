**[Offical Documentation](https://www.independentreserve.com/API#private)**


- [`PlaceLimitOrder(primaryCurrencyCode: string, secondaryCurrencyCode: string, price: number, volume: number): Promise<Order>
`](https://www.independentreserve.com/API#PlaceLimitOrder)

- [`PlaceMarketOrder(primaryCurrencyCode: string, secondaryCurrencyCode: string, volume: number): Promise<Order>
`](https://www.independentreserve.com/API#PlaceMarketOrder)

- [`CancelOrder(orderGuid: string): Promise<Order>
`](https://www.independentreserve.com/API#CancelOrder)

- [`GetOpenOrders(primaryCurrencyCode: string, secondaryCurrencyCode: string, pageIndex: number, pageSize: number): Promise<Orders>
`](https://www.independentreserve.com/API#GetOpenOrders)

- [`GetClosedOrders(primaryCurrencyCode: string, secondaryCurrencyCode: string, pageIndex: number, pageSize: number): Promise<Orders>
`](https://www.independentreserve.com/API#GetClosedOrders)

- [`GetClosedFilledOrders(primaryCurrencyCode: string, secondaryCurrencyCode: string, pageIndex: number, pageSize: number): Promise<Orders>
`](https://www.independentreserve.com/API#GetClosedFilledOrders)

- [`GetOrderDetails(orderGuid: string): Promise<Order>
`](https://www.independentreserve.com/API#GetOrderDetails)

- [`GetAccounts(): Promise<Account>
`](https://www.independentreserve.com/API#GetAccounts)

- [`GetTransactions(accountGuid: string, fromTimestampUtc: string, toTimestampUtc: string, txTypes: string[], pageIndex: number, pageSize: number): Promise<Transactions>
`](https://www.independentreserve.com/API#GetTransactions)

- [`GetDigitalCurrencyDepositAddress(primaryCurrencyCode: string): Promise<DepositAddress>
`](https://www.independentreserve.com/API#GetDigitalCurrencyDepositAddress)

- [`GetDigitalCurrencyDepositAddresses(primaryCurrencyCode: string, pageIndex: number, pageSize: number): Promise<DepositAddresses>
`](https://www.independentreserve.com/API#GetDigitalCurrencyDepositAddresses)

- [`SynchDigitalCurrencyDepositAddressWithBlockchain(depositAddress: string, primaryCurrencyCode: string): Promise<DepositAddress>
`](https://www.independentreserve.com/API#SynchDigitalCurrencyDepositAddressWithBlockchain)

- [`WithdrawDigitalCurrency(amount: number, withdrawalAddress: string, comment: string, primaryCurrencyCode: string): Promise<null>
`](https://www.independentreserve.com/API#WithdrawDigitalCurrency)

- [`RequestFiatWithdrawal(secondaryCurrencyCode: string, withdrawalAmount: number, withdrawalBankAccountName: string, comment: string): Promise<FiatWithdrawal>
`](https://www.independentreserve.com/API#RequestFiatWithdrawal)

- [`GetTrades(pageIndex: number, pageSize: number): Promise<Trades>
`](https://www.independentreserve.com/API#GetTrades)

- [`GetBrokerageFees(): Promise<BrokerageFee[]>
`](https://www.independentreserve.com/API#GetBrokerageFees)