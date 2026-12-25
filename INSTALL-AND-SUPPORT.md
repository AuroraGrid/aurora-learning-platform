# Installation, reproducibility and support

This repository is the AURORA Learning Platform; KAHRELUM is the current canonical public and commercial identity. Work in an authorized disposable checkout. Do not use production credentials, private customer records, or deploy from this guide.

## Dependencies and build

The quality workflow uses Ubuntu, Python 3.12 for repository checks, and Node.js 22 with the npm lockfile. The currently resolved Vite and React plugin specify Node `^20.19.0 || >=22.12.0`; use Node 22.12+ within the workflow's Node 22 line. Record exact Node and npm versions. The current root dependencies and development dependencies match `package-lock.json`; use the lockfile rather than refreshing dependencies.

After dependency and lifecycle-script review, in an authorized isolated checkout:

```sh
npm ci
npm run build
```

The existing development commands are `npm run dev`, `npm run preview` and `npm start` (Express server). Start only in a local authorized environment without production data or public exposure. These commands are not a deployment instruction.

## Verification limits

The existing quality workflow checks JSON, HTML parsing, Python syntax and relative Markdown links, then runs the lockfile install and build. The package's `npm test` script is a placeholder that exits nonzero; it is not a passing automated test suite. Prior hosted dependency-hygiene/build validation is historical; a clean build of the current updated lockfile was not executed in this documentation pass. Do not claim comprehensive functional or commercial readiness from syntax/build checks.

Record the exact commit, lockfile hash, tool versions, commands, exit statuses and sanitized output. Report reproducible issues to the current owner contact in README or via private security reporting in SECURITY.md. Do not include secrets or restricted evidence. No service SLA or public release is authorized by this guide.
