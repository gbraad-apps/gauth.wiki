Welcome to GAuth
----------------

A simple application which generates [TOTP] (https://en.wikipedia.org/wiki/Time-based_One-time_Password_Algorithm) tokens when multi-factor authentication is used with your Google account. It implements [RFC4226](https://tools.ietf.org/html/rfc4226) ([HMAC-based OTP] (https://en.wikipedia.org/wiki/HMAC-based_One-time_Password_Algorithm)) and [RFC6238](https://tools.ietf.org/html/rfc6238) (Time-based OTP) and has been tested to work with Google Authenticator, Dropbox, Dreamhost and Amazon.

Not just to secure your GMail account, but also extremely helpful to tighten the security of your SSH connection as instructed at http://www.mnxsolutions.com/security/two-factor-ssh-with-google-authenticator.html

* [Instructions](wiki/Instructions)
* [Versions](wiki/Versions)
* [Get in touch](wiki/Get-in-touch)
* [Supported services](wiki/Supported-services)

Notice
------
No data is transmitted. All token secrets are stored locally in localStorage. Online version available at http://gauth.apps.gbraad.nl Community created application. Not affiliated with Google.