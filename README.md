# 45 TypeScript exercises

Practice TypeScript fundamentals in short, independent exercises.

[![CI](https://github.com/Sohail-AI-Architect/typescript-45-assignments/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/typescript-45-assignments/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square)

[Check runs](https://github.com/Sohail-AI-Architect/typescript-45-assignments/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/typescript-45-assignments/issues)

## How it works

Each exercise lives in its own folder. Start with one file, predict its output and run it in isolation.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/typescript-45-assignments.git
cd typescript-45-assignments
git ls-files '*.ts'
~~~

Select a file from the list and run it with `npx tsx` followed by its quoted path. There is no root package.

No environment keys are required for this example.

## Verify changes

~~~sh
npm install --no-save --no-package-lock --ignore-scripts typescript@5.9.3 @types/node@24
git ls-files -z '*.ts' | xargs -0 -n 1 ./node_modules/.bin/tsc --noEmit --skipLibCheck --target es2022 --types node
~~~
