```
import cloudflare_v4

cf = cloudflare_v4.Cloudflare('email', 'token', debug)

zone_id = cf.zones.get({ "status": "active", "name": 'bar.com' })[0].get('id')

print cf.zones.dns_records.get(zone_id, { "name": 'foo' })
```