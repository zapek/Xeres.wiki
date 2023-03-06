# Gxs (Transfer)

Service type: none. 

This is the transfer system used by all Gxs services.

## Items

| Item | Subtype | Purpose |
| ---- | ------- | ------- |
| GxsSyncGroupRequestItem| 1  | Requests a GxsSyncGroupItem. Sent every minute.
| GxsSyncGroupItem | 2 | Contains a group id which needs to be transferred. Is typically sent within a list of many, in a transaction.
| GxsSyncGroupStatsItem | 3 | Requests or contains statistics about a group (number of posts and last timestamp).
| GxsTransferGroupItem | 4 | Contains the Gxs group data.
| GxsSyncMessageItem | 8 | XXX
| GxsSyncMessageRequestItem | 16 | Requests a GxsSyncMessageItem. Sent for every subscribed group.
| GxsTransactionItem | 64 | Controls transactions which is a way to send a collection of items.

## Transactions

[[images/gxs_transfer.png]]

## Retroshare naming
| Xeres | Retroshare |
| ----- | ---------- |
| GxsSyncGroupRequestItem | RsNxsSyncGrpReqItem |
| GxsSyncGroupItem | RsNxsSyncGrpItem |
| GxsSyncGroupStatsItem | RsNxsSyncGrpStatsItem |
| GxsTransferGroupItem | RsNxsGrp |
| GxsTransactionItem | RsNxsTransacItem |