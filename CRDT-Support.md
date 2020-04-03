# Messages Exchanged

| CrdtStreamIn Msg | CrdtStreamOut Msg | |
| --- | --- | --- |
| CrdtInit | ; |  |  |
| CrdtState | { CrdtStreamedMessage }; | |
| CrdtDelta | { CrdtStreamedMessage }; |
| Command |  CrdtReply, { CrdtStreamedMessage }; | |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

```
CrdtReply = [ CommandId ], { ClientAction } , { CrdtAction }, { Effects }, [ Streamed ]

CrdtStreamedMessage = 
```