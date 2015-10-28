# Proposed json messaging api
* No caps except in error, or message field.
* More rules

```json
{
    "message_id":"Unique id of message. Format: TBD",
    "sender_id":"Unique id of sender. Either server-{someid} or client-{someid}. someid format TBD",
    "time":"Unix time of when message was sent",
    "request":"Type of request from client, or response from server",
    "status":"Status of request result. Either success, %done, error, or initrequest",
    "error":"Error message if status is error, null otherwise",
    "payload":"Message payload in json format or null",
    "message":"Optional message"
}
```

## Examples of different scenarios.

**Client requesting id:**
Client:
```json
{
    "message_id":"0",
    "sender_id":"client-new",
    "time":"90373849483",
    "request":"newid",
    "status":"initrequest",
    "error":"null",
    "payload":"null",
    "message":"Requesting new ID"
}
```
Server:
```json
{
    "message_id":"483",
    "sender_id":"server-34943",
    "time":"90373849493",
    "request":"newid",
    "status":"success",
    "error":"null",
    "payload":"newID",
    "message":"Sending new ID"
}
```
Samples:

[Get ID](http://pastebin.com/91XSGbyy)

[Let list of graphs](http://pastebin.com/EqL39fZZ)

[Get graph by name](http://pastebin.com/qntSWV0e)