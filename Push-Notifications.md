_This feature has not been released, yet._

## Send messages from a Workflow
The **GuiHttp** application provides a Service `xmcp.yggdrasil.MessageBusUtils.Publish`, which can be called inside of Workflows to send messages to the **Message Bus**.

### Message
Input: `xmcp.yggdrasil.Message`  
Fields:  
`Context: String` - What is the message about, e. g. "Order Progress Update"  
`Correlation: String` - String to correlate events with a subscription, e. g. "OrderProgressUpdate_<OrderId>" (_Attention: also supports wild cards_)  
`Event: xmcp.yggdrasil.Event` - Payload to transfer along with the message  
`Persistent: bool` - _true_ means that the event will also be sent to a user logging in after the event occurred.  
`Product: String` - Origin of the message, e. g. the name of your project. _Attention: Must not be "Xyna" which is used for internal communication only.