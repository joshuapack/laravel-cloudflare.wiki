This method will get you direct access to the [Cloudflare SDK](https://github.com/cloudflare/cloudflare-php)

To make a call do this: `$this-cloudflare->queryDNS()` then the method you want to do.

## List of Methods
* `addRecord(string $zoneID, string $type, string $name, string $content, int $ttl = 0, bool $proxied = true, string $priority = '', array $data = []): bool`
  * [Cloudflare API](https://api.cloudflare.com/#dns-records-for-a-zone-create-dns-record)
* `listRecords(string $zoneID, string $type = '', string $name = '', string $content = '', int $page = 1, int $perPage = 20, string $order = '', string $direction = '', string $match = 'all'): \stdClass`
  * [Cloudflare API](https://api.cloudflare.com/#dns-records-for-a-zone-list-dns-records)
* `getRecordDetails(string $zoneID, string $recordID): \stdClass`
  * [Cloudflare API](https://api.cloudflare.com/#dns-records-for-a-zone-dns-record-details)
* `getRecordID(string $zoneID, string $type = '', string $name = ''): string`
  * loops through listRecords and returns id
* `updateRecordDetails(string $zoneID, string $recordID, array $details): \stdClass`
  * [Cloudflare API](https://api.cloudflare.com/#dns-records-for-a-zone-update-dns-record)
* `deleteRecord(string $zoneID, string $recordID): bool`
  * [Cloudflare API](https://api.cloudflare.com/#dns-records-for-a-zone-delete-dns-record)