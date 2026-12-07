# beam-erlangsters-org

The source code of the BEAM/Erlang website at [beam.erlangsters.org](https://beam.erlangsters.org). It introduces
the modern distribution, its shared VM relationship with the independent
Erlang/OTP distribution, the package workflow that belongs to BEAM/Erlang, current capabilities, and longer-term ideas.

The community site is [erlangsters.org](https://erlangsters.org) (`erlangsters/erlangsters-org`).

- Developed and tested with Node.js 26. Requires Node.js 22.12 or newer.
- Uses the [Vue.js 3.x](https://v3.vuejs.org/) UI framework.
- Uses the [Bootstrap 5.x](https://getbootstrap.com/) UI library.
- Designed for all screen sizes.
- Publish target is Cloudflare Workers & Pages. `wrangler.jsonc` configures the static production build. Connect this Git repository in Cloudflare so a push to `master` deploys. That connection is still to be set up.
- No versioning is used, updated as needed.

It's written by the Erlangsters community and is released under the MIT
license.

## Local development

```sh
nvm use 26
npm ci
npm run dev
npm run build
npm run preview
```

Learn navigation comes from `src/articles/index.yml`; article filenames preserve
existing `/learn/…` URLs. The `/download` route provides getting-started guidance
until verified release artifacts can be offered. Historical news retains its
original routes and is labelled as upstream/community material.

Keep ideas in their topical articles, with implemented behavior distinguished
from future directions and open questions. The source repositories own technical
contracts and acceptance evidence. Review command examples against maintained
fixtures, and check source availability before promising a public build workflow.

For a content change, build the site and check all article routes, internal links,
command tabs, mobile navigation and light/dark rendering. Runtime tests are not
required for website-only changes.
