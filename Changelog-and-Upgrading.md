# Changelog and Upgrading

PushKit keeps a changelog in the repository (`CHANGELOG.md`), following Keep a Changelog format and Semantic Versioning. Every release gets an entry in the same commit that ships it.

## Before upgrading

1. Read the changelog entries between your version and the target version.
2. Export a backup from Settings (sites, subscribers with keys, campaigns, templates as one JSON file).
3. Note any new database migrations listed in the release notes — for example, migration `0006_v130_features.sql` added the columns and counters for the 1.3.0 features.

## Upgrading

1. Pull or redeploy the new version.
2. Apply any new D1 migrations.
3. Verify the dashboard loads and send a test push to yourself.
4. Check the subscribe widget on your site — the SDK is served by your install, so readers pick up the new version automatically.

## Version notes worth knowing

- 1.3.0: reader topics, opt-in funnel analytics, local-time scheduling, personalisation tokens, outbound event webhooks, per-campaign TTL (1 hour to 4 weeks) and keep-on-screen option. R2 became optional — deploys work card-free with notification images as public URLs.
- 1.2.0: the floating bell button became optional per site.
- 1.1.0: the subscribe widget replaced the old custom opt-in prompts; the browser's native permission prompt is never restyled.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also Deployment and Troubleshooting.