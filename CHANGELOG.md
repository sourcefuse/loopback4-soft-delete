## Release [v13.1.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v13.0.0..v13.1.0) December 28, 2026
Welcome to the December 28, 2026 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [feat(deps): accept loopback 8 support ](https://github.com/sourcefuse/loopback4-soft-delete/commit/04fcdd7ad6f2fca254f6f8b51bef062587963de1) was commited on December 28, 2026 by [Shubham Goel](mailto:77316187+shubhamgoel1997@users.noreply.github.com)
    
      - Drop the LoopBack 7 ranges and require the LoopBack 8 line, matching the
      
      - loopback4-* extensions that already moved as minor releases. No source changes.
      
      - - dependencies: @loopback/core ^8.0.1 and @loopback/rest ^16.0.1
      
      - - peers: @loopback/boot, @loopback/context and @loopback/repository
      
      -  ^9.0.1
      
      - - dev dependencies: boot, context and repository move to the
      
      -  LoopBack 8 line, so the tests and the lockfile run on LoopBack 8
      
      - - root overrides for core, repository, rest, boot and context so the
      
      -  package&#39;s own install resolves one copy, because @loopback/sequelize
      
      -  0.8.x still peers on @loopback/core ^7 and @loopback/repository ^8
      
      - Apps still on LoopBack 7 should stay on 13.0.0. @loopback/sequelize stays at
      
      - ^0.8. The built output is unchanged.
      
      - [GH-322](https://github.com/sourcefuse/loopback4-soft-delete/issues/322)
      
      - ## Description
      
      - Moves `loopback4-soft-delete` to the LoopBack 8 line. No source files change.
      
      - 13.0.0 pins `@loopback/core` ^7 and `@loopback/rest` ^15 and peers on
      
      - `@loopback/boot`, `@loopback/context` and `@loopback/repository` ^8. In a
      
      - LoopBack 8 app npm installs a second copy of `@loopback/core` or stops with
      
      - `ERESOLVE`.
      
      - What changes (`package.json` and `package-lock.json` only):
      
      - - dependencies: `@loopback/core` `^8.0.1`, `@loopback/rest` `^16.0.1`
      
      - - peers: `@loopback/boot`, `@loopback/context` and
      
      - `@loopback/repository` `^9.0.1`
      
      - - dev dependencies: `boot`, `context` and `repository` move to the LoopBack 8
      
      - line, so the tests run on one LoopBack 8 copy
      
      - - root `overrides` for `@loopback/core`, `repository`, `rest`, `boot` and
      
      - `context`, so the package&#39;s own install resolves one copy
      
      - This matches the `loopback4-*` extensions that moved to LoopBack 8 only as
      
      - minor releases.
      
      - Known limitation: `@loopback/sequelize` 0.8.x (and 0.9.x) still peers on
      
      - `@loopback/core` ^7. A LoopBack 8 app that uses the `/sequelize` subpath still
      
      - needs consumer overrides for `@loopback/sequelize` itself. Overrides in this
      
      - package don&#39;t apply to consumers.
      
      - `@loopback/sequelize` stays at ^0.8.
      
      - Fixes #&lt;issue&gt;
      
      - ## Type of change
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [x] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested ?
      
      - - [x] `npm ci`, `lb-tsc` build, lint and `npm test` (230 tests passing) on
      
      - Node.js 22 with npm 10, Node.js 24 with npm 11 and Node.js 26 with npm 11. `npm
      
      - ls` is clean.
      
      - - [x] The lockfile resolves one copy each of `@loopback/core` 8.0.2,
      
      - `repository` 9.0.2, `rest` 16.0.2, `boot` 9.0.2 and `context` 9.0.2.
      
      - - [x] The built output (JS, type declarations and source maps, excluding tests)
      
      - is byte-identical to a build of master.
      
      - - [x] In a fresh LoopBack 7 app, 13.0.0 and this build install the same way:
      
      - one `@loopback/core` copy (7.0.15), identical `npm ls`, identical TypeScript
      
      - 5.9 compile output, and identical output from a small script using
      
      - `SoftCrudRepository` (create, delete by id, find, hard delete).
      
      - - Not tested: Postgres, or a generated service end to end.
      
      - ## Checklist:
      
      - - [x] Performed a self-review of my own code
      
      - - [x] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [x] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v13.0.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v12.0.1..v13.0.0) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(deps)!: compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-soft-delete/commit/a1e00028c507d97a4d0a1752b5a773a61b45dcbb) was commited on December 10, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - ## Description
      
      - Fixes #320
      
      - This compiles the package with the TypeScript 7 native compiler and adds 
      
      - Node.js 26 to the supported engines and the CI matrix. No source files change.
      
      - The runtime stays on LoopBack 7. The LoopBack 8 packages still peer on
      
      - `@loopback/core` `^7`, so moving now would nest a second LoopBack copy in every
      
      - LoopBack 7 app. The LoopBack 8 move comes in a separate release.
      
      - BREAKING CHANGE: Yes
      
      - Consumers see two changes. `engines` now includes Node.js 26, and the package
      
      - is built with TypeScript 7. The published declaration files are byte-identical
      
      - to 12.0.1, and the dependencies, peer dependencies and exports are unchanged,
      
      - so TypeScript 5.9 consumers compile as before.
      
      - What changes:
      
      - - Dev tooling moves to `@loopback/build` 13, `@loopback/testlab` 9 and
      
      - `@types/node` 22 (from 16).
      
      - - `@loopback/eslint-config` 17 is listed explicitly. `.eslintrc.js` extends it,
      
      - but it only came in through `@loopback/build` 12 before.
      
      - - `lb-tsc` runs on `@typescript/native` 7.0.2. eslint and editors use
      
      - `typescript` aliased to `@typescript/typescript6`.
      
      - - typescript-eslint moves to `~8.72.2`. From 8.73 it peers on the TypeScript
      
      - 7.1 dev builds, which breaks `npm ls`.
      
      - - `engines` and the CI matrix add Node.js 26 (`22 || 24 || 26`).
      
      - - `src/release_notes/` is added to `.eslintignore`. typescript-eslint 8 reports
      
      - a parse error for JavaScript files outside the TypeScript project. The release
      
      - workflow (`release.yaml`) runs these scripts with node, so they are not
      
      - compiled or published.
      
      - ## Known limitation
      
      - LoopBack 7 declares `engines: 20 || 22 || 24`, so npm on Node.js 26 prints
      
      - EBADENGINE warnings for the `@loopback/*` packages. These are warnings only.
      
      - Install, build and tests work, and nothing fails unless
      
      - `engine-strict` is set. They go away with LoopBack 8.
      
      - ## Type of change
      
      - - [x] Breaking change (fix or feature that would cause existing functionality
      
      - to not work as expected)
      
      - ## How has this been tested?
      
      - - `lb-tsc` build and lint are clean with TypeScript 7.0.2.
      
      - - `npm test` passes 230 tests on Node.js 22, 24 and 26, the same count as
      
      - master.
      
      - - `npm ls` is clean. `npm ci` works on npm 10 and npm 11.
      
      - - The published declaration files are byte-identical to 12.0.1. Four compiled
      
      - `.js` files differ only in how the compiler declares its temporary variables.
      
      - - A fresh LoopBack 7 app on Node.js 26 installs this build the same way as
      
      - 12.0.1 (no peer warnings, no invalid entries, one `@loopback/core`), a
      
      - TypeScript 5.9 consumer compile matches 12.0.1, and a sample app using the
      
      - repositories, mixins, component and the `/sequelize` subpath runs the same on
      
      - Node.js 24 and 26.
      
      - - End to end, in an `sl`-generated notification service
      
      - (`@sourceloop/notification-service` 20, `@sourceloop/core` 21) on Node.js 26
      
      - and 22, with tokens from a real login through the monorepo auth service. Each
      
      - run used 12.0.1 and then this build, with identical results:
      
      - - 45 of 45 checks through the service API and Postgres: delete by id and by
      
      - filter, deleted rows hidden from find, findById, count and relations, updates
      
      - on deleted rows returning 404, rows kept with `deleted` and
      
      - `deleted_on` set, and hard delete.
      
      - - 126 of 126 direct library checks: the in-memory, transactional and sequelize
      
      - repositories on Postgres, and the mixins.
      
      -  - The service&#39;s other notification and vault flows behave the same.
      
      - ## Checklist
      
      - - [x] Performed a self-review of my own code
      
      - - [x] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
      - - [ ] Any dependent changes have been merged and published in downstream 
      
      - modules
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [fix(deps): clear 34 trivy findings in the lockfile ](https://github.com/sourcefuse/loopback4-soft-delete/commit/5c17316f8e30487e86d01c7a44d2ae223771dd6d) was commited on November 20, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - ## Description
      
      - This clears the 34 open Trivy findings in `package-lock.json`. Three are 
      
      - critical. The rest are high or medium. The change is a lockfile update plus two
      
      - `overrides` lines in `package.json`. No source code changes.
      
      - Most packages move within their existing semver ranges, so the dependencies in
      
      - `package.json` stay as they are. Two packages need an override, because
      
      - something pins them below the fixed version:
      
      - - `qs` is overridden to `^6.16.1`. Express 4 and body-parser pin qs to 6.15.x,
      
      - so an in-range update can&#39;t reach the fix.
      
      - - `minimatch@&gt;=10` is overridden to `^11.0.1`. Only the copies that ask for ^10
      
      - move. Copies that ask for ^9 or ^3 keep their versions.
      
      - The other packages are updated in range with `npm update
      
      - --package-lock-only`. Fixed versions:
      
      - | Package | Fixed in |
      
      - |---|---|
      
      - | fast-uri | 3.1.9 |
      
      - | handlebars | 4.7.10 |
      
      - | proxy-addr | 2.0.8 |
      
      - | js-yaml | 4.3.2 (3.15.2 for the 3.x copies) |
      
      - | msgpack5 | 6.1.0 |
      
      - | undici | 6.29.1 |
      
      - | body-parser | 1.20.9 (2.4.0 for the 2.x copy) |
      
      - | brace-expansion | 1.1.22, 2.1.8, 5.0.13 |
      
      - | qs | 6.17.1 |
      
      - | minimatch | 11.0.9 |
      
      - I tried `minimatch@&gt;=7` first. It also moved the root minimatch 9.0.9 that
      
      - mocha, typescript-estree and rimraf use. That created new nested copies and
      
      - more drift, so I narrowed the override to `&gt;=10`.
      
      - ### Not covered
      
      - - `uuid` 8.3.2 is still flagged. It comes in through hyperid and
      
      - `@loopback/context`, and it wasn&#39;t in the 34 findings this PR targets. I left
      
      - it alone. It can be a follow-up if you want it in scope.
      
      - - The npm copies bundled under `semantic-release/npm` (brace-expansion 5.0.7,
      
      - minimatch 10.2.5, undici 6.27.0) are dev-only, and an override can&#39;t reach
      
      - them. They stay as they are.
      
      - Fixes #316
      
      - ## Type of change
      
      - - [x] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested ?
      
      - - `npx npm@10 ci --ignore-scripts` installs cleanly. I used npm 10 on purpose,
      
      - because npm 11 lockfiles can fail a CI `npm ci`.
      
      - - `npm ls --all` reports no invalid dependencies.
      
      - - `npm test` passes: clean, build, 230 tests, prettier and eslint all green.
      
      - - Trivy scan of `package-lock.json` at medium and above: the 34 findings drop
      
      - to 0. The only remaining hit is the unmailed `uuid` 8.3.2 noted above.
      
      - No new tests were added, since the change is to the dependency tree and the
      
      - existing suite covers the runtime paths.
      
      - ## Checklist:
      
      - - [x] Performed a self-review of my own code
      
      - - [x] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [x] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated (no API change)
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-soft-delete/commit/eeb07e3477677b20b57fb311cecc1f4501408313) was commited on August 26, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - ## Description
      
      - The workflows in this repo emit a Node.js 20 deprecation warning on every run:
      
      - ``` Node.js 20 is deprecated. The following actions target Node.js 20 but are
      
      - being forced to run on Node.js 24: actions/checkout@v4, actions/setup-node@v4
      
      - ```
      
      - GitHub has removed Node 20 from its runners and force-runs Node 20 actions on
      
      - Node 24. Builds still succeed, but the annotation appears on every run and
      
      - becomes a hard failure once the compatibility shim is dropped.
      
      - This moves every affected first-party action onto a major that declares
      
      - `using: node24`, and raises any `node-version` still below 24.
      
      - **Action pins**
      
      - | File | Was | Now |
      
      - | --- | --- | --- |
      
      - | `.github/workflows/main.yaml` | `actions/checkout@v4` |
      
      - `actions/checkout@v5` |
      
      - | `.github/workflows/main.yaml` | `actions/setup-node@v4` |
      
      - `actions/setup-node@v5` |
      
      - | `.github/workflows/release.yaml` | `actions/checkout@v4` |
      
      - `actions/checkout@v5` |
      
      - | `.github/workflows/release.yaml` | `actions/setup-node@v4` |
      
      - `actions/setup-node@v5` |
      
      - | `.github/workflows/stale.yml` | `actions/stale@v1` |
      
      - `actions/stale@v11` |
      
      - | `.github/workflows/sync-docs.yaml` | `actions/checkout@v4` |
      
      - `actions/checkout@v5` |
      
      - | `.github/workflows/sync-docs.yaml` | `actions/checkout@v4` |
      
      - `actions/checkout@v5` |
      
      - | `.github/workflows/trivy.yaml` | `actions/checkout@v4` |
      
      - `actions/checkout@v5` |
      
      - **Node versions**
      
      - | File | Was | Now |
      
      - | --- | --- | --- |
      
      - | `.github/workflows/release.yaml` | `&#39;22&#39;` | `&#39;24&#39;` |
      
      - Each target major was verified to declare `using: node24` by reading its
      
      - `action.yml` at the pinned tag.
      
      - **Deliberately unchanged**
      
      - - Multi-version test matrices that already include Node 24 are left as-is —
      
      - collapsing them would drop Node 22 coverage rather than fix a deprecation.
      
      - - SHA-pinned third-party actions (e.g.
      
      - `aquasecurity/trivy-action@&lt;sha&gt;`) are untouched; SHA pinning is correct 
      
      - practice and unrelated to the Node runtime.
      
      - Fixes #305
      
      - ## Type of change
      
      - - [x] Bug fix (non-breaking change which fixes an issue)
      
      - ## How Has This Been Tested?
      
      - - [x] All changed workflow files validated as parseable YAML
      
      - - [x] Each target action major confirmed to declare `using: node24` in its
      
      - `action.yml`
      
      - - [x] Bumps confirmed drop-in for the inputs actually used (no input renames or
      
      - removals across these majors)
      
      - - [x] Local pre-commit hook (test + lint) run as part of committing
      
      - Scope of this change: 5 file(s) — 5 files changed, 9 insertions(+), 9 
      
      - deletions(-). CI configuration only; no application source touched.
      
      - The warning can be confirmed gone by running a workflow and checking the run
      
      - summary&#39;s **Annotations** section.
      
      - ## Checklist:
      
      - - [x] Performed a self-review of my own code
      
      - - [x] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes — n/a, CI
      
      - configuration only, no code paths changed
      
      - - [x] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated — n/a
      
      - - [x] Any dependent changes have been merged and published in downstream 
      
      - modules
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.0.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v12.0.0..v12.0.1) August 11, 2026
Welcome to the August 11, 2026 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(deps): upgrade undici fixing five security advisories ](https://github.com/sourcefuse/loopback4-soft-delete/commit/fec4d21608705a4990befb189581822c79fbea7e) was commited on August 11, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - ## Summary This PR upgrades the undici dependency from ^6.24.0 to ^6.28.0 to 
      
      - address five known security advisories in the previous version.
      
      - ## Issue
      
      - [GH-300](https://github.com/sourcefuse/loopback4-soft-delete/issues/300)
      
      - ## Changes Bumped undici version in package.json. Updated package-lock.json 
      
      - accordingly.
      
      - ## Testing
      
      - - [x] Verified package-lock.json regenerates cleanly with the new version.
      
      - - [x] Verified Build and Test.
      
      - - [x] No functional or behavioral changes are expected since this is a 
      
      - dependency version bump only.
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.0.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v11.1.0..v12.0.0) June 16, 2026
Welcome to the June 16, 2026 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [refactor(chore): remove Node js 20 support ](https://github.com/sourcefuse/loopback4-soft-delete/commit/93493a0f6d4d833363ef6a910f3c80473efb42d4) was commited on June 16, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - remove Node js 20 support
      
      - BREAKING CHANGE: yes
      
      - GH-296
      
      - ## Description
      
      - Please include a summary of the change and which issue is fixed. Please also
      
      - include relevant motivation and context. List any dependencies that are
      
      - required for this change.
      
      - Fixes # (issue)
      
      - ## Checklist:
      
      - - [x] Performed a self-review of my own code
      
      - - [x] npm test passes on your machine
      
      - ### Build:
      
      - &lt;img width=&#34;620&#34; height=&#34;153&#34; alt=&#34;Screenshot 2026-06-11 at 6 06 53 PM&#34; 
      
      - src=&#34;https://github.com/user-attachments/assets/bdfa4971-469a-47dd-8915-536e4b6c5873&#34;
      
      - /&gt;
      
      - ### Test:
      
      - &lt;img width=&#34;670&#34; height=&#34;169&#34; alt=&#34;Screenshot 2026-06-11 at 6 07 07 PM&#34; 
      
      - src=&#34;https://github.com/user-attachments/assets/0d87de4f-d267-48d7-b9fd-b783d3118326&#34;
      
      - /&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v11.0.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v10.0.3..v11.0.0) September 8, 2025
Welcome to the September 8, 2025 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-soft-delete/commit/0934943a1678308db793d96676a97011811a9720) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - BREAKING CHANGE: yes
      
      - ## Description
      
      - node and loopback packages version upgrade
      
      - Fixes # (issue)
      
      - GH-255
      
      - ## Type of change
      
      - Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [x] Breaking change (fix or feature that would cause existing functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested ?
      
      - Please describe the tests that you ran to verify your changes. Provide 
      
      - instructions so we can reproduce. Please also list any relevant details for
      
      - your test configuration
      
      - - [ ] Test A
      
      - - [ ] Test B
      
      - ## Checklist:
      
      - - [x] Performed a self-review of my own code
      
      - - [x] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [[Snyk] Security upgrade loopback-datasource-juggler from 5.0.9 to 5.1.3 ](https://github.com/sourcefuse/loopback4-soft-delete/commit/9c7cb1a7b889104b479a2acb9ae1c6baf09e009c) was commited on December 13, 2024 by [devyaniofficial](mailto:59907368+devyaniofficial@users.noreply.github.com)
    
      - ![snyk-top-banner](https://redirect.github.com/andygongea/OWASP-Benchmark/assets/818805/c518c423-16fe-447e-b67f-ad5a49b5d123)
      
      - ### Snyk has created this PR to fix 1 vulnerabilities in the npm
      
      - dependencies
      
      - of this project.
      
      - #### Snyk changed the following file(s):
      
      - - `package.json`
      
      - - `package-lock.json`
      
      - #### Vulnerabilities that will be fixed with an upgrade:
      
      - |  | Issue | Score | 
      
      - :-------------------------:|:-------------------------|:-------------------------
      
      - ![medium
      
      - severity](https://res.cloudinary.com/snyk/image/upload/w_20,h_20/v1561977819/icon/m.png
      
      - &#39;medium severity&#39;) | Improper Input Validation
      
      - &lt;br/&gt;[SNYK-JS-NANOID-8492085](https://snyk.io/vuln/SNYK-JS-NANOID-8492085)
      
      - | &amp;nbsp;&amp;nbsp;**601**&amp;nbsp;&amp;nbsp;
      
      - ---
      
      - &gt; [!IMPORTANT]
      
      - &gt;
      
      - &gt; - Check the changes in this PR to ensure they won&#39;t cause issues with
      
      - your
      
      - project.
      
      - &gt; - Max score is 1000. Note that the real score may have changed since
      
      - the PR
      
      - was raised.
      
      - &gt; - This PR was automatically created by Snyk using the credentials of a
      
      - real
      
      - user.
      
      - ---
      
      - **Note:** _You are seeing this because you or someone else with access
      
      - to this
      
      - repository has authorized Snyk to open fix PRs._
      
      -  For more information: &lt;img
      
      - src=&#34;https://api.segment.io/v1/pixel/track?data=eyJ3cml0ZUtleSI6InJyWmxZcEdHY2RyTHZsb0lYd0dUcVg4WkFRTnNCOUEwIiwiYW5vbnltb3VzSWQiOiJlZGM5YjY4NS03MWU1LTQ4Y2UtOTRkOC0yZTk2OWM1NjM4ODMiLCJldmVudCI6IlBSIHZpZXdlZCIsInByb3BlcnRpZXMiOnsicHJJZCI6ImVkYzliNjg1LTcxZTUtNDhjZS05NGQ4LTJlOTY5YzU2Mzg4MyJ9fQ==&#34;
      
      -  width=&#34;0&#34; height=&#34;0&#34;/&gt;
      
      - 🧐 [View latest project
      
      - report](https://app.snyk.io/org/ashishkaushik/project/8f38c78d-7c6f-4428-b63a-24296037953a?utm_source&amp;#x3D;github&amp;amp;utm_medium&amp;#x3D;referral&amp;amp;page&amp;#x3D;fix-pr)
      
      - 📜 [Customise PR
      
      - templates](https://docs.snyk.io/scan-using-snyk/pull-requests/snyk-fix-pull-or-merge-requests/customize-pr-templates?utm_source=github&amp;utm_content=fix-pr-template)
      
      - 🛠 [Adjust project
      
      - settings](https://app.snyk.io/org/ashishkaushik/project/8f38c78d-7c6f-4428-b63a-24296037953a?utm_source&amp;#x3D;github&amp;amp;utm_medium&amp;#x3D;referral&amp;amp;page&amp;#x3D;fix-pr/settings)
      
      - 📚 [Read about Snyk&#39;s upgrade
      
      - logic](https://docs.snyk.io/scan-with-snyk/snyk-open-source/manage-vulnerabilities/upgrade-package-versions-to-fix-vulnerabilities?utm_source=github&amp;utm_content=fix-pr-template)
      
      - ---
      
      - **Learn how to fix vulnerabilities with free interactive lessons:**
      
      - 🦉 [Improper Input
      
      - Validation](https://learn.snyk.io/lesson/improper-input-validation/?loc&amp;#x3D;fix-pr)
      
      - [//]: #
      
      - &#39;snyk:metadata:{&#34;customTemplate&#34;:{&#34;variablesUsed&#34;:[],&#34;fieldsUsed&#34;:[]},&#34;dependencies&#34;:[{&#34;name&#34;:&#34;loopback-datasource-juggler&#34;,&#34;from&#34;:&#34;5.0.9&#34;,&#34;to&#34;:&#34;5.1.3&#34;}],&#34;env&#34;:&#34;prod&#34;,&#34;issuesToFix&#34;:[&#34;SNYK-JS-NANOID-8492085&#34;],&#34;prId&#34;:&#34;edc9b685-71e5-48ce-94d8-2e969c563883&#34;,&#34;prPublicId&#34;:&#34;edc9b685-71e5-48ce-94d8-2e969c563883&#34;,&#34;packageManager&#34;:&#34;npm&#34;,&#34;priorityScoreList&#34;:[601],&#34;projectPublicId&#34;:&#34;8f38c78d-7c6f-4428-b63a-24296037953a&#34;,&#34;projectUrl&#34;:&#34;https://app.snyk.io/org/ashishkaushik/project/8f38c78d-7c6f-4428-b63a-24296037953a?utm_source=github&amp;utm_medium=referral&amp;page=fix-pr&#34;,&#34;prType&#34;:&#34;fix&#34;,&#34;templateFieldSources&#34;:{&#34;branchName&#34;:&#34;default&#34;,&#34;commitMessage&#34;:&#34;default&#34;,&#34;description&#34;:&#34;default&#34;,&#34;title&#34;:&#34;default&#34;},&#34;templateVariants&#34;:[&#34;updated-fix-title&#34;,&#34;priorityScore&#34;],&#34;type&#34;:&#34;auto&#34;,&#34;upgrade&#34;:[&#34;SNYK-JS-NANOID-8492085&#34;],&#34;vulns&#34;:[&#34;SNYK-JS-NANOID-8492085&#34;],&#34;patch&#34;:[],&#34;isBreakingChange&#34;:false,&#34;remediationStrategy&#34;:&#34;vuln&#34;}&#39;
      
      - ---------
      
      -  Co-authored-by: snyk-bot &lt;snyk-bot@snyk.io&gt;
      
      - Co-authored-by: Yesha Mavani
      
      - &lt;yesha.mavani@sourcefuse.com&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.3](https://github.com/sourcefuse/loopback4-soft-delete/compare/v10.0.2..v10.0.3) December 13, 2024
Welcome to the December 13, 2024 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/12eb7a572e6373941552154eb673065aeed1f86d) was commited on December 13, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - ## Description
      
      - loopback version update
      
      -  Fixes # (issue)
      
      - ## Type of change
      
      -  Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing
      
      - functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested?
      
      -  Please describe the tests that you ran to verify your changes. Provide
      
      - instructions so we can reproduce. Please also list any relevant details
      
      - for
      
      - your test configuration
      
      - - [ ] Test A
      
      - - [ ] Test B
      
      - ## Checklist:
      
      - - [ ] Performed a self-review of my own code
      
      - - [ ] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
      - - [ ] Any dependent changes have been merged and published in downstream
      
      - modules
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.3](https://github.com/sourcefuse/loopback4-soft-delete/compare/v10.0.2..v10.0.3) December 13, 2024
Welcome to the December 13, 2024 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/12eb7a572e6373941552154eb673065aeed1f86d) was commited on December 13, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - ## Description
      
      - loopback version update
      
      -  Fixes # (issue)
      
      - ## Type of change
      
      -  Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing
      
      - functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested?
      
      -  Please describe the tests that you ran to verify your changes. Provide
      
      - instructions so we can reproduce. Please also list any relevant details
      
      - for
      
      - your test configuration
      
      - - [ ] Test A
      
      - - [ ] Test B
      
      - ## Checklist:
      
      - - [ ] Performed a self-review of my own code
      
      - - [ ] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
      - - [ ] Any dependent changes have been merged and published in downstream
      
      - modules
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.2](https://github.com/sourcefuse/loopback4-soft-delete/compare/v10.0.1..v10.0.2) June 4, 2024
Welcome to the June 4, 2024 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-soft-delete/commit/872417cbb26d16c9cfd65e0c037ce86cccd11408) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-213
      
      - ## Description
      
      - loopback version updates
      
      -  Fixes #213 
      
      - ## Type of change
      
      -  Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing
      
      - functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested ?
      
      -  Please describe the tests that you ran to verify your changes. Provide
      
      - instructions so we can reproduce. Please also list any relevant details
      
      - for
      
      - your test configuration
      
      - - [ ] Test A
      
      - - [ ] Test B
      
      - ## Checklist:
      
      - - [ ] Performed a self-review of my own code
      
      - - [ ] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v10.0.0..v10.0.1) May 15, 2024
Welcome to the May 15, 2024 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [fix(ci-cd): add step to generate changelog ](https://github.com/sourcefuse/loopback4-soft-delete/commit/71b4cee62adda9a71300b11605651d591e3ca500) was commited on May 15, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - add the missing ci checks for pr
      
      -  GH-211
      
      - ## Description
      
      -  add step to generate changelog
      
      - add the missing ci checks for pr
      
      -  Fixes #211 
      
      - ## Type of change
      
      -  Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing
      
      - functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## Checklist:
      
      - - [ ] Performed a self-review of my own code
      
      - - [ ] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [docs(chore): copy the Readme to root as well ](https://github.com/sourcefuse/loopback4-soft-delete/commit/426d83fe9506a2c8c7e2e3391346545cc98a755b) was commited on May 13, 2024 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - GH-209
      
      - ## Description
      
      -  Copy the Readme to root as well
      
      -  Fixes #209 
      
      - ## Type of change
      
      -  Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing
      
      - functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## How Has This Been Tested ?
      
      -  Please describe the tests that you ran to verify your changes. Provide
      
      - instructions so we can reproduce. Please also list any relevant details
      
      - for
      
      - your test configuration
      
      - - [ ] Test A
      
      - - [ ] Test B
      
      - ## Checklist:
      
      - - [ ] Performed a self-review of my own code
      
      - - [ ] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(ci-cd): update readme path in sync docs action ](https://github.com/sourcefuse/loopback4-soft-delete/commit/6213bf36e69f2a818b4b87622c1a0e6e612359bb) was commited on March 14, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - since the readme moved to docs folder
      
      -  GH-00
      
      - ## Description
      
      -  update readme path in sync docs action
      
      -  Fixes # (issue)
      
      - ## Type of change
      
      -  Please delete options that are not relevant.
      
      - - [ ] Bug fix (non-breaking change which fixes an issue)
      
      - - [ ] New feature (non-breaking change which adds functionality)
      
      - - [ ] Breaking change (fix or feature that would cause existing
      
      - functionality
      
      - to not work as expected)
      
      - - [ ] Intermediate change (work in progress)
      
      - ## Checklist:
      
      - - [ ] Performed a self-review of my own code
      
      - - [ ] npm test passes on your machine
      
      - - [ ] New tests added or existing tests modified to cover all changes
      
      - - [ ] Code conforms with the style guide
      
      - - [ ] API Documentation in code was updated
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v8.0.0..v8.0.1) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [fix: upgrade loopback-datasource-juggler from 4.28.5 to 4.28.6 ](https://github.com/sourcefuse/loopback4-soft-delete/commit/d8f6f941891dec714e342a89149e0616d52d3009) was commited on July 14, 2023 by [akshatdubeysf](mailto:77672713+akshatdubeysf@users.noreply.github.com)
    
      - Snyk has created this PR to upgrade loopback-datasource-juggler from 4.28.5 to
      
      - 4.28.6.
      
      -  See this package in npm:
      
      - https://www.npmjs.com/package/loopback-datasource-juggler
      
      -  See this project in Snyk:
      
      - https://app.snyk.io/org/ashishkaushik/project/8f38c78d-7c6f-4428-b63a-24296037953a?utm_source=github&amp;utm_medium=referral&amp;page=upgrade-pr
      
      -  Co-authored-by: snyk-bot &lt;snyk-bot@snyk.io&gt;
      
  
  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-soft-delete/issues/161) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-soft-delete/commit/118cfdffa9b8cb17f3265c39b1a7911434897d32) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-161
      
  
  - [Loopback versions update](https://github.com/sourcefuse/loopback4-soft-delete/issues/151) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/38f12be1be8b8cb079fca6b76a2297096e532108) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - * chore(deps): loopback version update
      
      -  loopback version update
      
      -  GH-151
      
      - * chore(deps): loopback version update
      
      -  loopback version update
      
      -  GH-151
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.3.2..v8.0.0) June 7, 2023
Welcome to the June 7, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/a06818f131d6fe58a88275b9daf3ddc891be06d8) was commited on June 1, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - * chore(deps): loopback version update
      
      -  Loopback version update
      
      -  GH-151
      
      - * docs(sequelize): reflect sequelize package change in readme
      
      -  from loopback4-sequelize to @loopback/sequelize
      
      -  GH-151
      
      - ---------
      
      -  Co-authored-by: Shubham P &lt;shubham.prajapat@sourcefuse.com&gt;
      
  
  - [Remove support for node v14](https://github.com/sourcefuse/loopback4-soft-delete/issues/155) :- [feat(chore): remove support for node v14 ](https://github.com/sourcefuse/loopback4-soft-delete/commit/566ea02a765d27232dd4141a5057b373d43e56ee) was commited on May 11, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - Version 14 of Nodejs reaches its end of life
      
      -  BREAKING CHANGE:
      
      - End of life of Node v14
      
      -  GH-155
      
  
  - [License and Copyright Headers’ Year Upgradation](https://github.com/sourcefuse/loopback4-soft-delete/issues/153) :- [chore(maintenance): update license and copyright headers ](https://github.com/sourcefuse/loopback4-soft-delete/commit/941c18c0eaca817596804931fd477a485cdaf81c) was commited on May 4, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - Update license and copyright headers in all files
      
      -  GH-153
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.3.2](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.3.1..v7.3.2) April 24, 2023
Welcome to the April 24, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback versions update](https://github.com/sourcefuse/loopback4-soft-delete/issues/151) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/7939e2756e11aa2e382c132d03e4aadb57f5f309) was commited on April 24, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-151
      
  
  - [Sonar Quality Gate Fix](https://github.com/sourcefuse/loopback4-soft-delete/issues/128) :- [fix(chore): fix sonar code smells ](https://github.com/sourcefuse/loopback4-soft-delete/commit/940579e0e88d2b3f1a51f1ad1c967c2a92bde52e) was commited on April 19, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - resolves. sonar code smells to improve quality gate
      
      -  GH-128
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.3.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.3.0..v7.3.1) April 7, 2023
Welcome to the April 7, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [Methods like: &lt;code&gt;findAll&lt;/code&gt;, &lt;code&gt;deleteHard&lt;/code&gt;, &lt;code&gt;deleteByIdHard&lt;/code&gt; etc. have no documentation.](https://github.com/sourcefuse/loopback4-soft-delete/issues/148) :- [fix(docs): add details of additional methods provided ](https://github.com/sourcefuse/loopback4-soft-delete/commit/3e6fe391b91147d562bd5731a3527ae960975bb5) was commited on April 7, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - such as for findAll, countAll, deleteHard etc.
      
      -  GH-148
      
  
  - [sync test cases across repositories](https://github.com/sourcefuse/loopback4-soft-delete/issues/146) :- [test(repository): add missing test cases for `countAll` ](https://github.com/sourcefuse/loopback4-soft-delete/commit/cfe00981aa54757e2a2041ec1e876ea0f26a3f8d) was commited on April 7, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - adds unit test cases for transactional, soft-crud and sequelize soft crud repo
      
      -  GH-146
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.3.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.2.3..v7.3.0) April 7, 2023
Welcome to the April 7, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [Add countAll to get count of rows including soft deleted rows like findAll](https://github.com/sourcefuse/loopback4-soft-delete/issues/144) :- [feat(repository): add `countAll` method ](https://github.com/sourcefuse/loopback4-soft-delete/commit/1cc19b950ba1106c89b176fdbaa8c20012f9bc64) was commited on April 6, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - adds countAll function in soft crud base repositories to
      
      - support counting all
      
      - entries including soft deleted ones
      
      -  GH-144
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.3.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.2.3..v7.3.0) April 6, 2023
Welcome to the April 6, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [Add countAll to get count of rows including soft deleted rows like findAll](https://github.com/sourcefuse/loopback4-soft-delete/issues/144) :- [feat(repository): add `countAll` method ](https://github.com/sourcefuse/loopback4-soft-delete/commit/1cc19b950ba1106c89b176fdbaa8c20012f9bc64) was commited on April 6, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - adds countAll function in soft crud base repositories to
      
      - support counting all
      
      - entries including soft deleted ones
      
      -  GH-144
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.2.3](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.2.2..v7.2.3) March 17, 2023
Welcome to the March 17, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [explicitly setting &lt;code&gt;deleted&lt;/code&gt; column to &lt;code&gt;false&lt;/code&gt; strips out other fields in the response](https://github.com/sourcefuse/loopback4-soft-delete/issues/142) :- [fix(repository): remove imposing behaviour of fields ](https://github.com/sourcefuse/loopback4-soft-delete/commit/c6781894d5d21e7d194cc20809f10add0c074400) was commited on March 17, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - which was setting deleted to true for each soft-delete query
      
      - it is not required to run conditions
      
      -  GH-142
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.2.2](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.2.1..v7.2.2) March 10, 2023
Welcome to the March 10, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version update](https://github.com/sourcefuse/loopback4-soft-delete/issues/137) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/054b81ad62a1b05c3faa0701f4b98fb583df774b) was commited on March 10, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-137
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.2.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.2.0..v7.2.1) March 1, 2023
Welcome to the March 1, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [v7.2.0 throws error when loopback4-sequelize is not installed](https://github.com/sourcefuse/loopback4-soft-delete/issues/135) :- [fix(sequelize): remove default export of sequelize repository ](https://github.com/sourcefuse/loopback4-soft-delete/commit/d81d7fee8cd7a4b4c62927f2f4bcec900f806151) was commited on March 1, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - and add directory import syntax when using sequelize
      
      -  GH-135
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.2.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.1.2..v7.2.0) February 28, 2023
Welcome to the February 28, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [Add support for Sequelize as base repository from &lt;code&gt;loopback4-sequelize&lt;/code&gt; package](https://github.com/sourcefuse/loopback4-soft-delete/issues/118) :- [feat(sequelize): add sequelize repository support ](https://github.com/sourcefuse/loopback4-soft-delete/commit/424c61171c2b453675e061db6755046b15fc60be) was commited on February 28, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - Export `SequelizeSoftCrudRepository` providing soft-delete capabilities with
      
      - sequelize as underlying
      
      - repository
      
      -  GH-118
      
  
  - [Stale Bot missing in the repository](https://github.com/sourcefuse/loopback4-soft-delete/issues/133) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-soft-delete/commit/aa622abd8d1718c604787ba4f7d9ddb78a398497) was commited on February 27, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-133
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/0) :- [refactor(chore): remove duplicate code and deprecate `DefaultTransactionSoftCrudRepository` ](https://github.com/sourcefuse/loopback4-soft-delete/commit/c4b80c4c71031f42ae928ed38fb3e2922926d3c7) was commited on February 27, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - * fix(chore): add #122 changes in mixin and transaction repository
      
      -  add development note to ensure future modifications universal
      
      - add changes
      
      - made in PR #122 in
      
      - soft-crud mixin and transaction-soft-crud repository
      
      -  GH-129
      
      - * refactor(chore): add common service and decorator for filter modification
      
      -  created soft crud service file containing common code among artifacts
      
      - created softFilter and
      
      - excludeSoftDeleted decorator for the common tasks
      
      -  GH-128
      
      - * refactor(repository): deprecate `DefaultTransactionSoftCrudRepository`
      
      -  in favor of SoftCrudRepositoryMixin for improving maintainability
      
      -  GH-132
      
      - * refactor(repository): replace modify functions with custom soft filter
      
      - builder
      
      -  removed soft-crud service and used custom soft filter builder class providing
      
      - methods like
      
      - imposeCondition, fields etc.
      
      -  GH-0
      
      - * refactor(chore): resolve sonar code smells
      
      -  ignore transactional respotory file in sonar as this is deprecated and kept
      
      - duplicacy of the code
      
      - just for few months of support
      
      - add avoid rule for arrowParens in prettier
      
      -  GH-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.1.2](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.1.1..v7.1.2) February 17, 2023
Welcome to the February 17, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [Package Update - loopback4-soft-delete](https://github.com/sourcefuse/loopback4-soft-delete/issues/125) :- [remove all current vulnerability of loopback4-soft-delete ](https://github.com/sourcefuse/loopback4-soft-delete/commit/903404af4803042081bff031063d2924544e428e) was commited on February 17, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - * fix(chore): remove all current vulnerability
      
      -  remove all current vulnerability
      
      -  GH-125
      
      - * chore(deps): loopback version update
      
      -  loopback version update
      
      -  GH-125
      
  
  - [Correction to the changelog format](https://github.com/sourcefuse/loopback4-soft-delete/issues/123) :- [fix(chore): corrected the issue number ](https://github.com/sourcefuse/loopback4-soft-delete/commit/2425a474c2c3f174a5f52dbb89ee328afedeaedf) was commited on February 15, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - now will show correct issue description as well
      
      -  GH-123
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.1.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.1.0..v7.1.1) February 14, 2023
Welcome to the February 14, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/-117) :- [fix(repository): added checks for fields passed as an array in case of findbyid ](https://github.com/sourcefuse/loopback4-soft-delete/commit/2a66e5937019c604422fcac399cdd491650ce102) was commited on February 14, 2023 by [Prerna Gupta](mailto:prerna.gupta@sourcefuse.com)
    
      - added checks for fields passed as an array in function findById.
      
      -  GH-117
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.1.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.0.2..v7.1.0) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-soft-delete. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/-115) :- [feat(chore): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-soft-delete/commit/0c7805771fbf39ca827f42a74a831c8ec6e4c764) was commited on January 11, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Using Customizable npm package to generate changelog
      
      -  GH-115
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/-112) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-soft-delete/commit/34f26d147ef8ae6d510e6f2e1b47277ab8bec10f) was commited on January 11, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - updated loopback datasource juggler version to latest
      
      -  GH-112
      
  
  - [](https://github.com/sourcefuse/loopback4-soft-delete/issues/-110) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-soft-delete/commit/1a6b57cf7bad0993bb05a642ce2fbc341750daa5) was commited on January 11, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - Updated version of the lb4 dependencies to the latest
      
      -  GH-110
      
  
Clink on the above links to understand the changes in detail.
  ___

## [7.0.2](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.0.1...v7.0.2) (2022-12-05)

## [7.0.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v7.0.0...v7.0.1) (2022-12-05)

# [7.0.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v6.0.1...v7.0.0) (2022-11-16)


### Features

* **repository:** add new method to provide user identifier for deletedbyid ([aaeb150](https://github.com/sourcefuse/loopback4-soft-delete/commit/aaeb15023056b61c7048311f40ab254ab261ad6b)), closes [#0](https://github.com/sourcefuse/loopback4-soft-delete/issues/0)


### BREAKING CHANGES

* **repository:** change approach for custom identifier for deletedbyid

## [6.0.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v6.0.0...v6.0.1) (2022-11-11)


### Bug Fixes

* **repository:** type mismatch for Iauthuser ([e0c5464](https://github.com/sourcefuse/loopback4-soft-delete/commit/e0c54640f3ef2c1fad119afa9ae8f42e92c1048d)), closes [#0](https://github.com/sourcefuse/loopback4-soft-delete/issues/0)

# [6.0.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.3.5...v6.0.0) (2022-11-07)


### Features

* **repository:** allow deletedBy id to be configurable ([#100](https://github.com/sourcefuse/loopback4-soft-delete/issues/100)) ([1be1dc4](https://github.com/sourcefuse/loopback4-soft-delete/commit/1be1dc4245491086633d90eee9df930a45ea9bbd)), closes [#99](https://github.com/sourcefuse/loopback4-soft-delete/issues/99)
* **repository:** allow deletedBy id to be configurable using class protected property ([28de1cd](https://github.com/sourcefuse/loopback4-soft-delete/commit/28de1cd0f33d5f159bf25fb93b96c943a0b877d9)), closes [#99](https://github.com/sourcefuse/loopback4-soft-delete/issues/99)


### BREAKING CHANGES

* **repository:** change approach of deletedById key provider
* **repository:** remove dependency of loopback4-authentication

## [5.3.5](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.3.4...v5.3.5) (2022-10-31)

## [5.3.4](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.3.3...v5.3.4) (2022-10-14)

## [5.3.3](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.3.2...v5.3.3) (2022-09-20)


### Bug Fixes

* **repository:** fixed object assignment for filters ([#93](https://github.com/sourcefuse/loopback4-soft-delete/issues/93)) ([740da07](https://github.com/sourcefuse/loopback4-soft-delete/commit/740da07a509687e09f95e44af579fb895cf43796)), closes [#91](https://github.com/sourcefuse/loopback4-soft-delete/issues/91)

## [5.3.2](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.3.1...v5.3.2) (2022-09-19)


### Bug Fixes

* **repository:** add deleted property in fields filter ([#92](https://github.com/sourcefuse/loopback4-soft-delete/issues/92)) ([142179c](https://github.com/sourcefuse/loopback4-soft-delete/commit/142179cff96122388019945845a792a6898d614e)), closes [#91](https://github.com/sourcefuse/loopback4-soft-delete/issues/91)

## [5.3.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.3.0...v5.3.1) (2022-09-09)

# [5.3.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.2.1...v5.3.0) (2022-09-05)


### Features

* **repository:** remove multiple db calls for find by id ([#88](https://github.com/sourcefuse/loopback4-soft-delete/issues/88)) ([bbc9803](https://github.com/sourcefuse/loopback4-soft-delete/commit/bbc9803d90e6768f72e16eb24adee0a859890f25)), closes [#87](https://github.com/sourcefuse/loopback4-soft-delete/issues/87)

## [5.2.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.2.0...v5.2.1) (2022-07-28)

# [5.2.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.1.1...v5.2.0) (2022-07-21)


### Bug Fixes

* **repository): fix(repository:** fixed entitytoremove=null with mongodb ([#48](https://github.com/sourcefuse/loopback4-soft-delete/issues/48)) ([277142d](https://github.com/sourcefuse/loopback4-soft-delete/commit/277142d65e476ee1d3db0559dffc61e772e34ad9))


### Features

* **entity:** add mixin for SoftDeleteEntity and  DefaultCrudRepository ([#80](https://github.com/sourcefuse/loopback4-soft-delete/issues/80)) ([4cf6b9c](https://github.com/sourcefuse/loopback4-soft-delete/commit/4cf6b9c6254d508f6bbf564815b9cad6dc8c522f))

## [5.1.1](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.1.0...v5.1.1) (2022-06-21)

# [5.1.0](https://github.com/sourcefuse/loopback4-soft-delete/compare/v5.0.4...v5.1.0) (2022-05-25)


### Bug Fixes

* **deps:** remove vulnerabilities ([#74](https://github.com/sourcefuse/loopback4-soft-delete/issues/74)) ([d65bdfb](https://github.com/sourcefuse/loopback4-soft-delete/commit/d65bdfb1f807bc8b386cf2801aadf3e9da9b3f28)), closes [#73](https://github.com/sourcefuse/loopback4-soft-delete/issues/73)


### Features

* **ci-cd:** semantic release ([#76](https://github.com/sourcefuse/loopback4-soft-delete/issues/76)) ([9f6cb76](https://github.com/sourcefuse/loopback4-soft-delete/commit/9f6cb7684ae8fc56ff562841d7b20c621e3afe3b)), closes [#57](https://github.com/sourcefuse/loopback4-soft-delete/issues/57) [#57](https://github.com/sourcefuse/loopback4-soft-delete/issues/57)