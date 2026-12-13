# Multi-Site

One PushKit install runs web push for every site you own — there is no per-site install and no public sign-up; one install serves your own sites only, with one owner account plus staff the owner invites.

## Per-site isolation

Each site has:

- Its **own VAPID key pair**, generated on create and rotatable by the owner
- Its **own opt-in prompt**: title, text, Allow / Not now labels, shown after a delay in seconds or at a scroll percentage
- Its **own subscriber list, feed, and webhook secret**

Sites are rows in the D1 database, so the number of sites is not capped by the install.

## Related

- Adding a site to a website: [[Website Integration]]
- PushKit overview and showcase: https://meetblogging.tech/open-source/pushkit/