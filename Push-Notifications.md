_This feature has not been released, yet._

## Send messages from a Workflow
The **GuiHttp** application provides a Service `xmcp.yggdrasil.MessageBusUtils.Publish`, which can be called inside of Workflows to send messages to the **Message Bus**.

### Message
**Type**: `xmcp.yggdrasil.Message`

**Fields**:  
`Context: String` - What is the message about, e. g. "Order Progress Update"  
`Correlation: String` - String to correlate events with a subscription, e. g. "OrderProgressUpdate_<OrderId>" (_Attention: also supports wild cards_)  
`Event: xmcp.yggdrasil.Event` - Payload to transfer along with the message  
`Persistent: bool` - _true_ means that the event will also be sent to a user logging in after the event occurred.  
`Product: String` - Origin of the message, e. g. the name of your project. _Attention: Must not be "Xyna" which is used for internal communication only.

## Poll messages from Xyna

### Request
`GET [...]/projectEvents/[UUID]`

### Response
`xmcp.yggdrasil.GetEventsResponse` - same as `events` endpoint. The `updates[]` field is always filled with sub classes of the abstract `xmcp.yggdrasil.ProjectEvent`

To receive events via this endpoint, you first have to specify which types of events you're interested in. This is done with a subscription endpoint.

## Subscribe to specific event types

### Request
`POST [...]/subscribeProjectEvents/[UUID]`. 
`Payload: Message` - defines the subscription by specifying `context`, `correlation` and `product`

## Unsubscribe from specific event types
If you don't need to know about specific event types, unsubscribe from them.

### Request
`POST [...]/unsubscribeProjectEvents/[UUID]`  
`Payload: Message` - see _subscribeProjectEvents_

## UUID
Value must be unique for each browser tab as long as a session exists.