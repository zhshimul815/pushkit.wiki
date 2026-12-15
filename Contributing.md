PushKit is open source and contributions are welcome. This page summarises the workflow; the repository's CONTRIBUTING.md is the canonical version.

## Local setup
```bash
git clone https://github.com/zhshimul815/pushkit.git
cd pushkit
npm install
npm run dev
```

## Before opening a pull request
- Run `npm run typecheck` and `npm run lint`.
- Run the test suite: `npm run test:webpush`.
- Keep commits focused on a single change or feature.
- Update documentation and types whenever you change APIs or schemas.
- Do not introduce runtime analytics, phone-home code, or third-party tracking scripts. PushKit respects user privacy and self-hosting autonomy — an install serves its owner's sites only, with no public sign-up.

## Reporting bugs and ideas
- Bugs: open an issue using the Bug Report template.
- Feature requests: open an issue with the Feature Request template, or start a discussion under GitHub Discussions.

Project overview and showcase: https://meetblogging.tech/open-source/pushkit/