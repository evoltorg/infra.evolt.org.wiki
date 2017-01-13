## GitHub Pages

GitHub Pages is used to host the main **evolt.org** website.  The Jekyll repository is hosted on the `evoltorg` GitHub organisation account.

Roles:
* Web Hosting (`weo`)

Billing:
* None (free)

## `tron`

`tron` is the last of the previous generation of **evolt.org** infrastructure.  It is a dedicated server hosted at SoftLayer (née ThePlanet) in Dallas, TX, USA.

Roles:
* ~~Primary DNS nameserver~~ (deprecated)
* ~~Secondary DNS nameserver~~ (deprecated)
* ~~Mailing Lists (`css-discuss.org`)~~ (deprecated)

Billing:
* `treasurer`

## `cerf`

`cerf` is the primary server in the current generation of **evolt.org** infrastructure.  It is a virtual machine hosted at Digital Ocean (in evolt's account), in their `nyc1` (New York, NY, USA) region.  All other servers relay outgoing mail via `cerf`.

Roles:
* Secondary DNS nameserver
* Mailing Lists (`evolt.org`)
* E-mail (`evolt.org`, `mail.evolt.org`, `lists.evolt.org`)
* Web Hosting (`leo`, `deo`)

Billing:
* `neuro`

## `postel`

`postel` is the primary DNS nameserver in the current generation of **evolt.org** infrastructure.  It is a virtual machine hosted at Digital Ocean (in evolt's account), in their `sgp1` (Singapore) region.

Roles: 
* Primary DNS nameserver

Billing:
* `neuro`

## `taylor`

`taylor` is the `beo` web server in the current generation of **evolt.org** infrastructure.  It is a virtual machine hosted at Digital Ocean (in neuro's account), in their `nyc1` (New York, NY, USA) region.

Roles:
* Web Hosting (`beo`)

Billing:
* `neuro`

## `archer.zensoft.net`

`archer` hosts a mirror of `beo`'s Browser Archive.  It's is a virtual machine hosted in neuro's AWS account, in their `eu-west-1` (Dublin, Ireland) region, backed by AWS S3 for storage and AWS CloudFront for performance / caching.

Roles:
* Web Hosting (`beo` archive)

Billing:
* `neuro`