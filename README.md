# Mastering Asterisk — Skunkworks Academy reference

**Status:** Curriculum reference under review; no accepted container image or provisioned live runtime is supplied by this repository.

## Supported baseline

Asterisk 22.12.0 LTS is the proposed first AST-102 runtime candidate, based on the upstream November 2026 release listing. Asterisk 24 LTS is the forward-compatibility target. Verify current security advisories, source provenance, SHA-256, build prerequisites and runtime acceptance before every cohort. Asterisk 18 is end-of-life; the legacy SIP channel driver was removed in Asterisk 21. PJSIP is the supported teaching standard.

## Learning pathway and ownership

| Resource | Purpose |
|---|---|
| [Mastering Asterisk course outline](https://github.com/skunkworks-academy/www/blob/main/asterisk/course-outline.md) | Curriculum, outcomes, lesson routes and Academy learning pillars |
| [AST-101 PBX Foundations](https://github.com/skunkworks-academy/labs-guides/tree/main/tracks/asterisk/AST-101) | Independent design exercise |
| [AST-102 Installation and Configuration](https://github.com/skunkworks-academy/labs-guides/tree/main/tracks/asterisk/AST-102) | Draft independent live practical, config generator, rubric and evidence |
| [Runtime acceptance contract](docs/runtime-acceptance.md) | Instructor build, isolation, evidence and release gates |

No cumulative final project. Later ARI, conferencing, voicemail, security and troubleshooting assessments remain separately planned. The lab guide owns executable configuration; do not maintain a conflicting second copy.

## Reference architecture

~~~text
Private per-learner sandbox (no Internet or PSTN)
  synthetic client 1000 ---- SIP/RTP ----+
  synthetic client 1001 ---- SIP/RTP ----+--> Asterisk 22 LTS / PJSIP
  synthetic client 1002 ---- SIP/RTP ----+    internal context
                                             endpoint -> auth + AoR -> contact
                                             local instructor CLI
~~~

Use an isolated disposable Ubuntu VM with unprivileged Asterisk, restricted SIP/RTP, distinct random credentials and no public port exposure. AST-102 disables HTTP, ARI and AMI. No production infrastructure or real call provider is needed. The previous README advertised Docker Compose and a configured ARI server; the expected Dockerfile, compose files and root configuration paths were not present in the inspected repository, so no runnable image or command is claimed.

## ARI — later independent module (planned)

The Asterisk REST Interface exposes channels, bridges and Stasis applications. An eventual isolated AST-107 starter must enable authenticated, authorised ARI only within its separate management boundary, use a verified TLS or loopback-only design, inject secrets at runtime, and implement negative authorisation and call-scope tests. No credentials or exposed listener is supplied here.

Example of the conceptual POST /channels query parameters represented as JSON for readability (not an HTTP request body or runnable AST-102 operation):

~~~json
{
  "endpoint": "PJSIP/1000",
  "extension": "1001",
  "context": "internal",
  "priority": 1,
  "timeout": 20
}
~~~

The eventual lab must verify the official POST /channels API, permissions, endpoint registration, context and bounded call lifecycle. Do not enable ARI merely to run AST-102.

## Official resources

- [Asterisk versions](https://docs.asterisk.org/About-the-Project/Asterisk-Versions/)
- [Official source downloads](https://downloads.asterisk.org/pub/telephony/asterisk/)
- [Installing from source](https://docs.asterisk.org/Getting-Started/Installing-Asterisk/Installing-Asterisk-From-Source/)
- [PJSIP configuration relationships](https://docs.asterisk.org/Configuration/Channel-Drivers/SIP/Configuring-res_pjsip/PJSIP-Configuration-Sections-and-Relationships/)
- [PJSIP authentication](https://docs.asterisk.org/Configuration/Channel-Drivers/SIP/Configuring-res_pjsip/PJSIP-Authentication/)
- [Asterisk 22 ARI channels API](https://docs.asterisk.org/Asterisk_22_Documentation/API_Documentation/Asterisk_REST_Interface/Channels_REST_API/)

## Licence

See [LICENSE](LICENSE). Skunkworks Academy learning content is subject to its applicable publication and assessment policies.
