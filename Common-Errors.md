Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check your No-IP credentials and that the hostname exists in your No-IP account
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the hostname is listed and active in your No-IP account

## Common Log Messages

- **"Invalid username password combination."** or **"error: badauth"** - check your No-IP username and password
- **"Hostname supplied does not exist under specified account..."** or **"error: nohost"** - the hostname is not in that No-IP account. Check the spelling, and that you used the right account
- **"Username is blocked due to abuse..."** or **"error: abuse"** - No-IP has blocked the account. Contact No-IP
- **"Not Able To Retreive IPv4 Address"** / **"... IPv6 Address"** - the service used to look up your public IP address did not answer. Try another **IP Provider** in the settings

The short `error: ...` form is what v4.2.8 and earlier show. In Matter mode, these replies from No-IP only show in the debug log.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-noip/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-noip/issues/new/choose) and include your Homebridge log
