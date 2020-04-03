# Messages Exchanged

| CrdtStreamIn Msg | CrdtStreamOut Msg | |
| --- | --- | --- |
| CrdtInit | . |  |  |
| CrdtState | { CrdtStreamedMessage }. | |
| CrdtDelta | { CrdtStreamedMessage }. |
| Command |  CrdtReply, { CrdtStreamedMessage }. | |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

```
CrdtReply = [ CommandId ], { ClientAction } , { CrdtStateAction }, { Effects }, [ Streamed ]
CrdtStreamedMessage = [ CommandId ], { ClientAction } , { Effects }, [ EndStream ]
```