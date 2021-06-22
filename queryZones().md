This method will get you direct access to the [Cloudflare SDK](https://github.com/cloudflare/cloudflare-php)

To make a call do this: `$this-cloudflare->queryZones()` then the method you want to do.

## List of Methods
* `addZone(string $name, bool $jumpStart = false, string $organizationID = ''): \stdClass`
  * [Cloudflare API](https://api.cloudflare.com/#zone-create-zone)
* `activationCheck(string $zoneID): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-zone-activation-check)
* `pause(string $zoneID): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-edit-zone)
* `unpause(string $zoneID): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-edit-zone)
* `getZoneById(string $zoneId): \stdClass`
  * [Cloudflare API](https://api.cloudflare.com/#zone-zone-details)
* `listZones(string $name = '', string $status = '', int $page = 1, int $perPage = 20, string $order = '', string $direction = '', string $match = 'all'): \stdClass`
  * [Cloudflare API](https://api.cloudflare.com/#zone-list-zones)
* `getZoneID(string $name = ''): string`
  * returns first zone's id from listZones($name)
* `changeDevelopmentMode(string $zoneID, bool $enable = false): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-development-mode-setting)
* `getCachingLevel(string $zoneID): string`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-get-cache-level-setting)
* `setCachingLevel(string $zoneID, string $level = 'aggressive'): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-settings-change-cache-level-setting)
* `cachePurgeEverything(string $zoneID): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-purge-all-files)
* `cachePurge(string $zoneID, array $files = null, array $tags = null, array $hosts = null): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-purge-files-by-url)
* `deleteZone(string $identifier): bool`
  * [Cloudflare API](https://api.cloudflare.com/#zone-delete-zone)