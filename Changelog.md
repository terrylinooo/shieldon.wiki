### 0.3.0

- Introducing a new login form.
- Add more messenger modules such as Slack, SMTP, RocketChat, etc.

### 0.2.0

- A new page in firewall panel - operation status - which shows how many requests have been blocked by components and filters in current data circle.
- Add new checking rule in TrustedBot component - now, TrustedBot can identify fake search engine bots and block them in current data circle.

![image](https://user-images.githubusercontent.com/11989371/72684607-0871fd80-3b1d-11ea-9100-6e8612843a26.png)

- Add system information: CPU and memory usage in notification messages.
- Fix bug: Pass command to Iptables firewall when a user reached the `Deny Attempts` limit not working.
- Add new translation strings.
- Add `BashScriptTest` class for unit testing the bash script.

![](https://i.imgur.com/pc3xI00.jpg)

### 0.1.6

- Fix bug: fileDriver does not support ipv6 address.

### 0.1.5

- Add cache for parsing large action log files.

### 0.1.3

- New `Messenger modules` section on the overview page.

### 0.1.2

- Add "Reset" buttons for `action logs` and `data circle`.
- Beautify message modals.

Suggestion: Every time you update this library to the latest version, it is better to reset `data circle` to rebuild new data circle tables.

### 0.1.1

- Localization for zh_TW and zh_CN
- Fix the static files URL for Firewall Panel UI.

### 0.1.0

- Notification modules: LineNotify, Telegram, SendGrid.
- System firewall UI: Iptables manager, Ip6tables manager.
- More Firewall Panel settings.

Rename composer package name from `terrylinooo/shieldon` to `shieldon/shieldon`.
The version number reset to `0.1.0`, avoiding to confuse with the old package name.
