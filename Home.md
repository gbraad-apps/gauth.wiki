Welcome to GAuth Authenticator
------------------------------

A simple application which generates TOTP tokens when multi-factor authentication is used with your Google account. It implements RFC4226 (HMAC-based OTP) and has been tested to work with Google Authenticator, Dropbox, Dreamhost and Amazon.

Not just to secure your GMail account, but also extremely helpful to tighten the security of your SSH connection as instructed at http://www.mnxsolutions.com/security/two-factor-ssh-with-google-authenticator.html

Instructions
------------
Enter the secret you have been given by the service for which you want to have the OTP generated. Acccount name is whatever you want to remind your secret by, eg. the site name or email address. The generated 6 character key is the response you will need to enter when asked for. Be aware the time on your desktop or phone should be synchronized. When this is off by a minute it could fail to login.

If you are using Google, do not use an application-specific passwords to generate a response. They are not meant to be used this way.

Versions
--------
* [Deployed test version](http://gauth.apps.gbraad.nl "Test version")
* [PhoneGap builds for WebOS and Android](http://build.phonegap.com/apps/135419/share "PhoneGap Build")
* [Extension for
Chrome](https://chrome.google.com/webstore/detail/ilgcnhelpchnceeipipijaljkblbcobl?utm_source=chrome-ntp-icon
"Chrome extension")
* [Mozilla Marketplace](https://marketplace.mozilla.org/app/gauth-authenticator/ "Mozilla webapp")
* [node-webkit package](https://github.com/downloads/gbraad/html5-google-authenticator/gauth-v0.9b36-1b25caae.nw "node-webkit package")

Get in touch
------------
Please let me know about any problems before you make a review in the store since I cannot answer you there. Send an email or [report an issue](https://github.com/gbraad/html5-google-authenticator/issues/new). You can find the contact info in the about dialog.

Have you got some idea? Share it with me. Consider a [donation](https://flattr.com/thing/717982/GAuth-Authenticator) if you find this software useful.

Notice
------
No data is transmitted. All token secrets are stored locally in localStorage. Online version available at http://gauth.apps.gbraad.nl Community created application. Not affiliated with Google.