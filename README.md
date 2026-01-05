# Play around with pkg managers and play with hardening

we have the following setup

- consumer => A => B
- A is a direct dep of consumer
- B is an indirect (transitive) dep of consumer

- dep-a & dep-b v1.0.0 were published just before the following date
- 2026-01-04T19:20:55.760Z
- dep-a & dep-b v1.0.1 was published just after above date

## NPM

- TODO should actually move all this to this fork I made https://github.com/katzarov/npm-security-best-practices
- https://snyk.io/articles/npm-security-best-practices-shai-hulud-attack/

- TODO https://github.com/snyk-labs/npq

- tested with whatever min ver is specified in package.json

if we do
`npm install --before=2026-01-04T19:20:55.760Z`
we should get dep b 1.0.0 installed and not 1.0.1

if we do
`npm install --before=2026-01-03T19:20:55.760Z`
we should get fail to install

at work we might be able to do `npm install --before="$(date -v -14d)"` or use pnpm.

if we are adding a new dep we can do
`npm install pmhp-dep-a --before=2026-01-04T19:20:55.760Z`

Look at the Makefile for all the cases

Test npm's:

- --ignore-scripts -> check
- --before -> check
- --save-exact -> check
