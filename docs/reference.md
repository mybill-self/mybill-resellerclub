# ResellerClub integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `resellerclub`
- Class: `Modules\DomainProviders\ResellerClub\ResellerClubRegistrar`
- Installed path: `modules/domain_providers/resellerclub/ResellerClubRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy
- `pricing` — import TLD pricing

## Settings

- `reseller_id` (text), required — Reseller ID. Settings → Personal Information → Primary Profile in your reseller panel.
- `api_key` (password), required — API Key. Settings → API. Also whitelist this server's IP there.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
