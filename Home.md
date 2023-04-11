## Nodes:
- [Message](https://github.com/chatbot-smooth/menuflow/wiki/Message#message)
- [Switch](https://github.com/chatbot-smooth/menuflow/wiki/Switch#switch)
- [Input](https://github.com/chatbot-smooth/menuflow/wiki/Input#input)
- [HTTPRequest](https://github.com/chatbot-smooth/menuflow/wiki/HTTPRequest#httprequest)
- [CheckTime](https://github.com/chatbot-smooth/menuflow/wiki/CheckTime#checktime)
- [Media](https://github.com/chatbot-smooth/menuflow/wiki/Media#media)
- [Email](https://github.com/chatbot-smooth/menuflow/wiki/Email#email)
- [Location](https://github.com/chatbot-smooth/menuflow/wiki/Location)

## Jinja environment constants
- customer_room_id
- customer_mxid
- bot_mxid

They can be used as follows:
```
{{ customer_room_id }} -> @room_id:example.com
{{ customer_mxid }} -> @user_id:example.com
{{ bot_mxid }} -> @menuflowbot:example.com
```
