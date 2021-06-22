This method will get you direct access to the [Cloudflare SDK](https://github.com/cloudflare/cloudflare-php)

To make a call do this: `$this-cloudflare->queryZoneSettings()` then the method you want to do.

## List of Methods
* `getMinifySetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-minify-setting)
* `getRocketLoaderSetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-rocket-loader-setting)
* `getAlwaysOnlineSetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-always-online-setting)
* `getEmailObfuscationSetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-email-obfuscation-setting)
* `getServerSideExcludeSetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-server-side-exclude-setting)
* `getHotlinkProtectionSetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-hotlink-protection-setting)
* `getBrowserCacheTtlSetting($zoneID)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-browser-cache-ttl-setting)
* `updateBrowserCacheTtlSetting($zoneID, $value)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-browser-cache-ttl-setting)
* `updateMinifySetting($zoneID, $html, $css, $javascript)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-minify-setting)
* `updateRocketLoaderSetting($zoneID, $value)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-rocket-loader-setting)
* `updateAlwaysOnlineSetting($zoneID, $value)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-always-online-setting)
* `updateEmailObfuscationSetting($zoneID, $value)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-email-obfuscation-setting)
* `updateHotlinkProtectionSetting($zoneID, $value)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-hotlink-protection-setting)
* `updateServerSideExcludeSetting($zoneID, $value)`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-server-side-exclude-setting)