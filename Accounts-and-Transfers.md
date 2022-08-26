TigerBeetle uses small, fixed-size data structures to represent accounts and transfers. While accounts are mutable (balances need to be updated) their flags should not be changed after account creation. Transfers are always immutable.

## Account Flags

| Flag                             | Type        | Description |
| -----------                      | ----------- | ----------- |
| linked                           | bool        | Is the account linked to another account.      |
| debits_must_not_exceed_credits   | bool        | Total debit transfer may not exceed credits.|
| credits_must_not_exceed_debits   | bool        | Total credit transfer may not exceed debits. |

When the `linked` flag is specified, it links an event with the next event in the batch, to create a chain of events. This event chain has no predetermined length. The chain ends when it connects to an event that does not have a linked flag set. Therefore, the last event in a batch never has the `linked` flag set as this would leave a chain open-ended. The events in the chain will either all succeed or all fail together. An example would be the creation of an account that also includes sub-accounts. A batch may comprise multiple chains as well as individual events. Different chains and events in a batch can succeed or fail independently. But events linked together in one chain will share the same fate. Events within a chain are executed within order. If all events succeed, the end of the chain is reached and all events will be completed. However, if an event in a chain fails it will get a unique error that explains why it failed and all other events in the chain will get a `.linked_event_failed` error. Any events that succeeded in the chain will be rolled back so that none of those events will be completed.

`debits_must_not_exceed_credits` and `credits_must_not_exceed_debits` are two flags that define net balance limits. These two flags are mutually exclusive and cannot both be set as true. If you set `debits_must_not_exceed_credits` then the net credit balance must always exceed the net debit balance. Specifically, this means that the sum of posted credits must be greater than the combined total of posted debits plus pending debits. Pending credits are not considered in this equation because pending transactions run the risk of timing out or becoming void. Likewise, if you set `credits_must_not_exceed_debits` then posted debits must be greater than posted credits plus pending credits.

## Transfer Flags

| Flag                 | Type        | Description |
| -----------          | ----------- | ----------- |
| linked               | bool        | Is the transfer linked to another transfer.|
| pending              | bool        | The two-phase transfer is in a pending state.|
| post_pending_transfer| bool        | Post the pending two-phase transfer. |
| void_pending_transfer| bool        | Void the pending two-phase transfer. |

The `linked` transfer flag works in much the same way as the `linked` accounts flag. It links an event with the next event in the batch, to create a chain of events. An example would be a transfer that involves a service fee. The events in the chain will either all succeed or all fail together. So if the transfer fails then no service fees would be charged either.

TigerBeetle supports both single-phase and two-phase transfers. Single-phase transfers are always posted. Whereas, two-phase transfers start in a pending state and are then either posted or voided. An example of a two-phase transfer would be an order for a grocery delivery. The shop will reserve the full amount for all of the food items that were ordered. However, it is possible that some items may be out of stock. The final amount will be known only after the shopping is complete. At that point, the transfer will be posted with the final amount (which can be less than or equal to the reserved amount). It is also possible that the order could be canceled before shopping began, in which case that transfer would simply be voided.

The `pending`, `post_pending_transfer`, and `void_pending_transfer` flags all apply exclusively to two-phase transfers. The `pending` flag marks a transfer as a two-phase transfer. A pending transfer will either timeout, or a second transfer will decide its final state with a `post_pending_transfer` or `void_pending_transfer` flag. This second transfer will have its own ID and will also reference the ID of the original pending transfer.

There are some implementation details that are worth knowing when using two-phase transfers:
- When a transfer has the `pending` flag set it also requires a timeout to ensure that money can never be indefinitely reserved. Conversely, if the `pending` flag is not set then the timeout for the transfer must be zero because single-phase transfers are always posted immediately.
- Transfers with the `pending` flag should set the pending_id field to zero. This is because the pending_id field is used for referencing a pending transfer during the second stage of the two-phase transfer, i.e. this field is used by the second transfer that either posts or voids the first.
- The `post_pending_transfer` or `void_pending_transfer` flags are mutually exclusive and cannot both be set as true.
- `posting`/`voiding` transfers are used to provide resolution for a `pending` transfer. As such the `pending` flag should not also be set since these transfers are not themselves pending.
- `posting`/`voiding` transfers must have a timeout of zero.
- When using the `post_pending_transfer` or `void_pending_transfer` flag you need a pending_id to reference the initial `pending` transfer. You should also set the ledger and code fields to zero to honor the fields set on the original `pending` transfer. The amount can be set to zero to inherit the amount from the pending transfer, or it can be set between zero and the original reserved amount in cases where the final amount is less than the reserved amount.
- The user_data field is allowed to differ across `pending` and `posting`/`voiding` transfers.
- The debit and credit accounts of the `posting`/`voiding` transfer must match the debit and credit accounts of the `pending` transfer.

## Scaling account balances and transfer amounts

To maximize precision and efficiency, TigerBeetle `Account` balances and `Transfer` amounts are unsigned 64-bit integers.

Often we think of currencies as fractional amounts. However, TigerBeetle only considers integer amounts. To represent a fractional currency to an integer, map the smallest useful unit of the fractional currency to `1`. Consider all amounts in TigerBeetle as a multiple of that unit. Applications may rescale the integer amounts as necessary when rendering or interfacing with other systems. (But as much as possible, calculations should be performed on the integers to avoid loss of precision due to e.g. floating-point). This way the TigerBeetle database stores information precisely and efficiently, while applications can still present these amounts to users in a way that they are familiar with seeing them.

Examples:
- In USD, `$1 = 100 cents`, so `$123.45 USD` is represented as `12345`.
- In XRP, `0.000001 XRP = 1 drop`, so `1 XRP` is represented as `1000000`.
- The other direction works as well. If the smallest useful unit of a currency is `10,000,000 ¤`, then that can be scaled down to `1` in TigerBeetle. The 64-bit representation defines the precision, but not the scale.

Each `Account` and `Transfer` should be tagged with a `ledger` value that corresponds to a currency. Distinct `ledger` values represent distinct currencies. TigerBeetle does not permit transfers between accounts with mismatched `ledger`s.