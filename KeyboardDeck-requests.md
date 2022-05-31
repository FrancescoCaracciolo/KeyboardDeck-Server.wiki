KeyboardDeck requests are UDP requests that send JSON messages.

| Parameter  | Description |
| ------------- | ------------- |
| request  | *String*, Can be **keypress**, **updatemotd**, **get**, keypress is sent by the capture when a key is press, get by the app to get updates  |
| key  | *String*, letter input, always sent with send  |

## Keypress Request
A keypress request has the "request" parameter to "keypress". This is made by the capture every time a key gets pressed<br />
**Example**:
```json
{
    "request": "keypress",
    "keypress": "a",
}
```
### Response
```json
{
    "ok": true,
}

```

## Get request
This is made by the client periodically to get updates from the server<br />
**Example**:
```json
{
    "request": "get",
}
```
### Response
| Parameter  | Description |
| ------------- | ------------- |
| ok  | *bool*, true on success |
| keys  | *JSON object* (string,string), Update ID: Letter pressed  |
| motd  | *string*, not implemented yet|
**Example**:
```json
{
    "ok": true,
    "keys": {"257": "a"},
}
```

## Updatemotd Request
A updatemotd request has the "request" parameter to "updatemotd". This is made by the graphical interface if it is updated manually, or for now playing functionality.<br />
You can divide text from its subtitle with \\auth// string. This is used to distinguish Song name from its author.
<br />
**Example**:
```json
{
    "request": "motd",
    "keypress": "Never Gonna Give You Up\\auth//Rick Astley",
}
```
### Response
```json
{
    "ok": true,
}

```
