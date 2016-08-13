In order to send welcome emails, we need to configure the controller app to use an SMTP server. For simplicity's sake, we will use the free SMTP server that Gmail provides. This page guides you through how to do this:

1. [Create a new Gmail account][gmail_signup_url] to serve as the `FROM` address for your application's emails

2. Turn on [Gmail access for less secure apps][google_less_secure_setting_url] so that your app will be able to send emails on your behalf

3. Go to the _Forwarding/IMAP_ tab in your [Gmail settings][gmail_settings_url] and make sure IMAP is enabled. This ensures emails are properly copied into your sent folder.

4. Lastly, your Gmail username and password must be copied to the service you are using for deployment. Here are some common options:
	- **CF CLI**: Update the environment variables in your `manifest.yml` file or in your app dashboard's *Runtime* --> *Environment Variables* section after deployment.
	- **DevOps Open Toolchain**: When configuring your toolchain, set the email parameters in the Delivery Pipleine section.
	- **Travis CI**: Go to the *Settings* tab for your repo and update the environment variables there.
	- **`.env.local`**: If you would like to test this functionality while developing locally, copy the values into this file.

Your app should now be capable of sending welcome emails to any end users that include their email address during signup.

**Note**: Be aware that [Google restricts the number of messages sent per day][gmail_smtp_limit]. The restriction is applied over a rolling 24-hour period and your count is renewed at the end of each period.

<!--Links-->
[gmail_signup_url]: https://accounts.google.com/signup
[gmail_settings_url]: https://mail.google.com/mail/u/1/#settings/fwdandpop
[google_less_secure_setting_url]: https://www.google.com/settings/security/lesssecureapps
[gmail_smtp_limit]: https://support.google.com/a/answer/2956491#sendinglimitsforrelay