# UyPanel Update Repository

Support repository for [UyPanel](https://github.com/m4sterinfo/UyPanel): software
version manifests, update changelog, GeoLite2 databases and ISP data used by the
panel's auto-update features.

## Contents

- `versions.json` — manifest of latest reference software versions for the
  Settings → Info outdated-software alerts (fetched by the panel, 24h cache).
- `changelog.json` — release changelog shown in the panel's update notification.
- `api_server.json` — API server configuration used by diagnostics.
- GeoLite2 databases (`.mmdb`) and ISP/ASN data used for geolocation.

## Updating GeoLite2 Databases

1. Download the latest GeoLite2 City and/or ASN database package from MaxMind. A valid MaxMind account and acceptance of their license agreement may be required.
2. Upload the downloaded archive to this repository or run the provided update script (for example, `update_geolite.sh`) to automatically extract and replace the existing `.mmdb` files.
3. Verify the updated databases in a local or staging environment before deploying them to production.
4. Commit the updated files and merge the changes into the `main` branch.

## Licensing

GeoLite2 databases are provided by MaxMind and are subject to MaxMind's licensing terms. Ensure that any download, usage, or redistribution complies with the applicable license agreement.
