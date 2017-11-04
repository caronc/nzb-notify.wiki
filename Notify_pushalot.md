## Pushalot Notifications
* **Source**: https://pushalot.com (also see https://ifttt.com/pushalot)
* **Icon Support**: Yes
* **Message Format**: Text
* **Message Limit**: 32768 Characters per message

There isn't too much configuration for Pushalot notifications.  The message is basically just passed to your online Pushalot account and then gets relayed to your Microsoft device(s) from there.

### Syntax
Valid syntax is as follows:
* **palot**:://**{authorizationtoken}**

### Parameter Breakdown
| Variable    | Required | Description
| ----------- | -------- | -----------
| authorizationtoken    | Yes      | The authorization token associated with your Pushalot account.

#### Example
Send a Pushalot notification
```bash
# Assuming our {authorizationtoken} is abcdefghijklmnop-abcdefg
python ./Notify.py palot://abcdefghijklmnop-abcdefg
```
