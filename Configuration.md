⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "NoIP",
   "devices": [
      {
         "hostname": "your-hostname.ddns.net",
         "username": "your-noip-email",
         "password": "your-noip-password"
      }
   ],
   "platform": "NoIP"
}
```

- ⚠️ The `"platform": "NoIP"` line **must not** be changed
- Each entry under `devices` is one No-IP hostname to keep updated with your current IP address.

## Advanced Settings (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the No-IP service. |
| `logging` | `string` | `default` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard, and also shows debug messages when Homebridge's own debug mode is on. |
| `allowInvalidCharacters` | `boolean` | `false` | Allow invalid characters in the configDeviceName. This is not recommended. |
| `autoRenewal` | `boolean` | `false` | Automatically renew free No-IP domains to prevent expiration (can be overridden per device) |
| `renewalInterval` | `number` | `25` | Number of days between automatic renewal attempts (recommended: 25 days for free accounts) |
| `preferMatter` | `boolean` | `true` | When true and Matter is available, register accessories using the Homebridge Matter API instead of HAP. |
| `enableMatter` | `boolean` | `true` | Enable Homebridge Matter support (requires Homebridge v2.0 with Matter enabled). |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `configDeviceName` | `string` | - | Device Name |
| `username` | `string` | - | NoIP Username/Email |
| `password` | `string` | - | NoIP Password |
| `ipv4or6` | `string` | `ipv4` | IPv4 or IPv6 |
| `ipProvider` | `string` | `ipinfo` | IP Provider |
| `hostname` | `string` | - | Hostname |
| `firmware` | `string` | - | Firmware Override |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the No-IP service. |
| `logging` | `string` | `default` | Overrides the plugin logging level for this device only. None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default uses the plugin logging level. |
| `autoRenewal` | `boolean` | `false` | Automatically renew the free No-IP domain to prevent expiration |
| `renewalInterval` | `number` | `25` | Number of days between automatic renewal attempts (recommended: 25 days for free accounts) |
| `delete` | `boolean` | - | Delete Device |
