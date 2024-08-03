Service type: 20

Is used for tunnels, file transfers, searches, ...

## Items

| Item | Subtype | Purpose |
| ---- | ------- | ------- |
| TurtleStringSearchRequestItem| 1 | Used to do a string search for a file |
| TurtleFileSearchResultItem | 2 | Used to provide the results of a file search |
| TurtleTunnelRequestItem | 3 | Used for opening a tunnel |
| TurtleTunnelResultItem | 4 | Used for acknowledging that a tunnel has been opened |
| TurtleRegExpSearchRequestItem | 9 | Used to do a regexp search for a file |
| TurtleGenericSearchRequestItem | 11 | Used to do searches in a generic way |
| TurtleGenericSearchResultItem | 12 | Used to provide a result for a generic search |


## Turtle transfers

## Retroshare naming
| Xeres | Retroshare |
| ----- | ---------- |
| TurtleStringSearchRequestItem | RsTurtleStringSearchRequestItem |
| TurtleFileSearchResultItem | RsTurtleSearchResultItem |
| TurtleTunnelRequestItem | RsTurtleOpenTunnelItem |
| TurtleTunnelResultItem | RsTurtleTunnelOkItem |
| TurtleFileRequestItem | RsTurtleFileRequestItem |
| TurtleFileDataItem | RsTurtleFileDataItem |
| TurtleRegExpSearchRequestItem | RsTurtleRegExpSearchRequestItem |
| TurtleGenericDataItem | RsTurtleGenericDataItem |
| TurtleGenericSearchRequestItem  | RsTurtleSearchRequestItem |
| TurtleGenericSearchResultItem  | RsTurtleSearchResultItem |
| TurtleFileMapItem | RsTurtleFileMapItem |
| TurtleFileMapRequestItem | RsTurtleFileMapRequestItem |
| TurtleChunkCrcItem | RsTurtleChunkCrcItem |
| TurtleChunkCrcRequestItem | RsTurtleChunkCrcRequestItem |
| TurtleGenericFastDataItem | RsTurtleGenericFastDataItem |
