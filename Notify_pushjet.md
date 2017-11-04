## Pushjet Notifications
* **Source**: https://pushjet.io/
* **Icon Support**: No
* **Message Format**: Text
* **Message Limit**: 32768 Characters per message

### Syntax
Valid syntax is as follows:
* **pjet**:://**{apikey}**@**{host}**
* **pjet**:://**{apikey}**@**{host}**:**{port}**
* **pjets**:://**{apikey}**@**{host}**
* **pjets**:://**{apikey}**@**{host}**:**{port}**

### Parameter Breakdown
| Variable    | Required | Description
| ----------- | -------- | -----------
| apikey     | Yes      | The API Key associated with your Pushjet account.
| host       | Yes      | The Pushjet server.
| port       | No       | The port Pushjet is listening on. By default the port is **80** for **pjet://** and **443** for all **pjets://** references.

#### Example
Send a Pushjet notification:
```bash
# Assuming our {apikey} is abcdefghijklmnop-abcdefg
# Assuming our {hostname} is pushjet.server.local
python ./Notify.py pjet://abcdefghijklmnop-abcdefg@pushjet.server.local
```
