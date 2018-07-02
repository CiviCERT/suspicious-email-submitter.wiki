Welcome to Suspicious Email Submitter, or SES, for short. This browser extension will help you submit suspicious emails from your browser to a MISP server. To use the extension, you will need a [configuration file](https://github.com/CiviCERT/suspicious-email-submitter/wiki/Configuration-Files) from an organization running a MISP server. Once you have your configuration file, follow the steps below to get started.

* Install the extension from the [Chrome Webstore](https://chrome.google.com/webstore/detail/suspicious-email-submitte/bbnpmodflbdhkjmcjklhckkmopnfjkab) or [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/suspicious-email-submitter/). After installing, the Settings page should appear.
![](https://user-images.githubusercontent.com/1039940/41910599-6e1c2048-794a-11e8-974e-b07434ca973a.png)
* Drag and drop your configuration file onto the Settings page, or click 'Choose File' to select it.
* While viewing a suspicious email, click the button in your browser action bar (to the right of the address bar).
![](https://user-images.githubusercontent.com/1039940/41913735-636975ea-7951-11e8-82c8-e9700c48df17.png)
* Review the email content to make sure it is correct. When viewing a thread with multiple emails on the page, the extension will capture the first "expanded" message in the thread.
![](https://user-images.githubusercontent.com/1039940/41913736-6385c6be-7951-11e8-9251-f6fb808d69a0.png)
* Click 'Send' on the popup to submit the email to the MISP server.
