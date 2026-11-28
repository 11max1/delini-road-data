# Delini Road Data | بيانات طرق دلّيني

Public distribution repository for **Delini** offline routing data. This repository does **not** contain the Android application source, private keys, or user information.

## Current status

- Repository exists, but **no actual Iraq Valhalla routing graph has been released**.
- No signed update catalog has been published.
- The Delini app's automatic routing-data downloads are **not active yet**.

## Release process

1. Retrieve Iraq OpenStreetMap extracts from [Geofabrik](https://download.geofabrik.de/asia/iraq.html).
2. Build a Valhalla routing graph using a tested, version-pinned builder on a separate machine or CI runner.
3. Verify routing for real Iraqi routes, including across governorate boundaries.
4. Check graph compatibility, archive structure, size, and SHA-256.
5. Sign a release catalog with a private signing key stored outside the public repository. Ship the **public** verification key in the Android app.
6. Publish the graph and signed catalog as GitHub Release assets, and verify both downloads before enabling auto-updates.
7. Update Delini's Android downloader to safely handle GitHub Release HTTPS redirects and resumable downloads without relaxing signature verification.

**Do not upload secrets, authentication tokens, private signing keys, or users' location information.**

### Attribution and license

Road data derived from OpenStreetMap contributors is subject to [ODbL](https://www.openstreetmap.org/copyright). Preserve required attribution and assess derivative database obligations before publishing.

This repository does not provide verified legal road-speed limits for Iraq.
