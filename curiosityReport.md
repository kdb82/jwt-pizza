# Curiosity Report: Mutation Testing AI-Written Tests with Stryker

## Description of the topic and why I find it interesting

With the rise of AI generated code, I wanted to know what practices could help quantitatively measure the quality of that code. I did not want to focus on doing an AI-driven code review, or other subjective practices, but instead do some sort of AB test that could verify the functionality of the code (I was not testing on the subjective nature of what "good" vs "bad" code looks like, only that the code works). I decided I wanted to try a very common package used for mutation testing Javascript and Typescript code called Stryker. It takes code and mutates it just slightly to see if your tests actually catch that mutation. It works well when ensuring the quality of unit tests.

## What I did to research the topic

- Learned the core ideas of mutation testing: mutants, killed vs. survived, mutation score, equivalent mutants, and why mutation score differs from code coverage.
- Studied how Stryker works internally:
  - It parses source into a Babel syntax tree and matches mutators to node types.
  - It writes every mutant into one instrumented copy of the code behind a runtime switch (mutant schemata), so nothing is rebuilt per mutant.
  - It runs a dry run to record per-test coverage, then runs only the tests that cover each mutant (`coverageAnalysis: "perTest"`).
  - It treats "static" mutants (code that runs at module load) specially and reruns every test for them.
- Reviewed Stryker's full mutator list (ArithmeticOperator, ConditionalExpression, EqualityOperator, Regex, StringLiteral, and others) to predict where my code would produce mutants.
- Learned Stryker's configuration options (`mutate`, `reporters`, `ignorePatterns`, `ignoreStatic`) and disable comments (`// Stryker disable next-line all`, `// Stryker disable all` / `// Stryker restore all`).
- Looked into how mutation testing is used in industry and with AI-generated tests (see the next section).

## Current state of the art

**Tools.** Mutation testing tools exist for most mainstream languages:

| Language | Common tools |
|---|---|
| JavaScript / TypeScript, C#, Scala | Stryker (StrykerJS, Stryker.NET, Stryker4s) |
| Java | PIT (Pitest) |
| Python | mutmut, Cosmic Ray |
| Rust | cargo-mutants |
| C / C++ | Mull |

**Making it fast enough for real projects.** Older mutation tools rebuilt and reran the whole test suite for every mutant, which made them too slow for most teams. Current tools use:
- **Mutant schemata:** compile once, then switch mutants on at runtime.
- **Per-test coverage:** run only the tests that reach the mutated line.
- **Incremental mode:** re-test only mutants in code or tests that changed since the last run.

Together these make it practical to run mutation testing in CI.

**Mutation testing at scale (Google).** Google runs mutation testing during code review. Instead of reporting a score, it shows a small number of surviving mutants as review comments on the lines a developer changed. It also filters out "unproductive" mutants (logging, for example) that developers consistently ignore. That focus on actionable survivors over a single score matches what I saw in my own experiments.

**Mutation testing and AI (Meta).** Meta has published work that combines LLMs with mutation testing. An LLM generates realistic mutants for a specific concern (privacy, for example), and then generates tests that must kill those mutants. A mutant acts as an objective check that an AI-written test actually catches a bug, not just that it runs code.

**Open problems.**
- **Equivalent mutants:** mutants that can't change behavior. Detecting them is undecidable in general, so a human still has to judge them. LLM-based detection is an active research area.
- **Runtime cost:** still significant on large codebases.
- **Noise:** mutants that change behavior nobody cares about, such as documentation strings and display units.

**Sources**
- https://stryker-mutator.io/docs/
- https://research.google/pubs/state-of-mutation-testing-at-google/
- https://arxiv.org/abs/2501.12862
- https://arxiv.org/html/2605.22175v1

## Experiments

### Setup

| Item | Value |
|---|---|
| Project | `jwt-pizza-service` backend (Node/Express, MySQL): https://github.com/kdb82/jwt-pizza-service-backend |
| Existing tests | 99 Jest tests across 9 suites, mostly AI-written with human oversight at the partner level |
| Node / Jest / Stryker | Node 22.23.2, Jest 30.5.2, Stryker 10.1.1 (`@stryker-mutator/core` and `@stryker-mutator/jest-runner`) |
| Database | MySQL 26.7 running locally (needed by the database and router tests) |
| Scope | All of `src/` except tests, `init.js`, `config.js`, and `src/database/**` (excluded so the first runs stay fast and avoid parallel database conflicts) |

**Research question:** Do high-coverage, AI-written tests actually catch bugs, and can mutation testing point out exactly where they don't?

### Coverage baseline

1. `npm test` reported 21 failing tests. Jest was also running stale compiled copies of the tests in `dist/`.
2. I added `"testPathIgnorePatterns": ["/node_modules/", "/dist/"]` to `jest.config.json`. The suite then passed: 9 suites, 99 tests.
3. **Coverage baseline:** 95.38% statements, 83.5% branches, 93.8% functions, 96.4% lines.

### Mutation testing baseline

**Ran `npx stryker run` twice** with identical code and config.

| Run | Score | Killed | Timeout | Survived | No coverage | Runtime |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 55.97% | 450 | 28 | 345 | 31 | 2m 29s |
| 2 | 55.62% | 447 | 28 | 348 | 31 | 2m 31s |

- **95% line coverage, but only a 56% mutation score.**
- **The two runs were not identical.** Three mutants flipped between killed and survived, all in tests that depend on `performance.now()` timing.

| File | Line coverage | Mutation score (run 1) |
|---|---:|---:|
| orderRouter.js | 100% | 31.8% |
| franchiseRouter.js | 100% | 39.6% |
| userRouter.js | 100% | 41.9% |
| authRouter.js | 98.1% | 54.5% |
| service.js | 92.3% | 43.6% |
| logger.js | 96.1% | 58.4% |
| metrics.js | 100% | 87.8% |

### Classifying the 348 survivors

I sorted every survivor from run 2 into categories based on why the tests missed it. The full table, with the line, mutation, and a test that would kill each one, is in [`docs/survivor-analysis.md`](https://github.com/kdb82/jwt-pizza-service-backend/blob/main/docs/survivor-analysis.md) in the backend repo.

| Category | Count | % |
|---|---:|---:|
| Documentation / static data (router `docs` arrays) | 200 | 57.5% |
| Boundary / edge case | 47 | 13.5% |
| Missing assertion | 40 | 11.5% |
| Unverified side effect | 21 | 6.0% |
| Untested error path | 16 | 4.6% |
| Equivalent | 12 | 3.4% |
| Low value / noise | 12 | 3.4% |

**Patterns in the survivors:**
- **Loose matchers.** Latency was asserted with `expect.any(Number)`, so `now() - start` → `now() + start` survived.
- **Mocked but never inspected.** The outgoing pizza-factory `fetch` was mocked, but its URL, method, headers, and body were never checked.
- **Security branches had no negative tests.** No test failed when:
  - a logged-out token was accepted again,
  - a non-admin was allowed to create a store, or
  - logout stopped invalidating the token.
- **Absence-only assertions.** Redaction tests only checked that a secret was missing, so a mutant that deleted the data entirely also passed.
- **One protection hid another.** The SQL-redaction test used an email address, which the email scrubber already removes, so mutants in the SQL regex were never detected.

### Excluding documentation data

I then wrapped each router's `docs` array in `// Stryker disable all: API documentation data, not behavior` and `// Stryker restore all`, then reran Stryker.

| | Before | After |
|---|---:|---:|
| Mutation score | 55.62% | 72.74% |
| Survived | 348 | 147 |
| Runtime | 2m 31s | 1m 41s |

Removing non-behavioral data raised the score by 17 points without changing a single test.

### Writing tests from the survivor analysis

I added and strengthened tests for every survivor in the four real-gap categories, then reran Stryker.

| | Baseline (docs excluded) | First pass | Final |
|---|---:|---:|---:|
| Mutation score | 72.74% | 93.87% | 94.79% |
| Survived | 147 | 34 | 28 |
| Jest tests | 99 | 128 | 130 |
| Line / branch coverage | 96.4% / 83.5% | 97.8% / 90.0% | 97.8% / 90.0% |
| Stryker runtime | 1m 41s | 1m 54s | 1m 58s |

| File | Baseline | Final |
|---|---:|---:|
| index.js | 35.3% | 100% |
| service.js | 43.6% | 82.1% |
| logger.js | 57.9% | 96.5% |
| orderRouter.js | 68.3% | 95.1% |
| authRouter.js | 83.3% | 92.4% |
| franchiseRouter.js | 81.3% | 96.9% |
| metrics.js | 87.2% | 94.4% |

**The 28 remaining survivors** are all equivalent (16) or noise (12). If equivalent mutants are left out of the denominator, the score is (587 + 32) / (653 − 16) = **97.2%**.

**Other results:**
- **No source bugs were found.** None of the new tests failed against the existing code.
- **Mutation testing can't find missing code.** `DELETE /api/franchise/:id` has no authentication check, so there is nothing for Stryker to mutate, and it never shows up as a survivor.

### Reproduction path

**Prerequisites:**
- Node 22 and a local MySQL server.
- A `src/config.js` with your own database credentials.

**1. Clone and install**

```bash
git clone https://github.com/kdb82/jwt-pizza-service-backend.git
cd jwt-pizza-service-backend
npm ci
```

**2. Check that the test suite passes.** This should show 9 suites, all passing, with coverage near 95% statements.

```bash
git checkout 5f2bc2f
npm ci
npx jest
```

**3. Stryker configuration.** The configuration used at commit `5f2bc2f` is below. Commit `a172d75` adds `"json"` to `reporters`.

```json
{
  "$schema": "./node_modules/@stryker-mutator/core/schema/stryker-schema.json",
  "testRunner": "jest",
  "jest": { "configFile": "jest.config.json" },
  "mutate": [
    "src/**/*.js",
    "!src/**/tests/**",
    "!src/init.js",
    "!src/config.js",
    "!src/database/**"
  ],
  "coverageAnalysis": "perTest",
  "reporters": ["html", "clear-text", "progress"],
  "ignorePatterns": ["dist"]
}
```

**4. Run each experiment** by checking out its commit and running Stryker:

| Experiment | Commit | Expected score |
|---|---|---|
| 2: Baseline | `5f2bc2f` | ~55.6–56.0% |
| 4: Docs excluded | `a172d75` | ~72.7% |
| 5: New tests | `75bec44` | ~94.8% |

```bash
git checkout <commit>
npm ci
npx stryker run
```

Results are written to `reports/mutation/mutation.html`

## What I learned

This exercise helped me brainstorm methods to ensure unit tests are trustworthy in terms of catching bugs for any potential input. However, it does not ensure that the **logic** behind the tests is sound and tests the right feature. That should still be up to the human who wrote the code. Introducing an LLM to come up with mutations that test the logic of your system could be an interesting next step. For now I think this is a good start to ensure tests can be syntactically trustworthy, if not logically.

- **High coverage did not mean the tests caught bugs.** The tests had 95% line coverage but only a 56% mutation score. `orderRouter.js` had 100% line coverage and a 31.8% mutation score.
- **AI-written tests tend to run code without really checking it.** The weak spots were loose matchers (`expect.any(Number)`), mocks that were never inspected, no negative tests for security checks, and assertions that only confirmed a secret was missing.
- **A raw mutation score needs interpretation.** 57% of the survivors were API documentation data, and some mutants are equivalent and can never be killed. The useful output is the list of individual survivors, not the number, which matches how Google uses mutation testing.
- **Mutation testing has limits:**
  - It can't find missing code. The franchise delete endpoint has no authentication check, so there was nothing for Stryker to mutate.
  - Timing-dependent tests made results vary slightly between identical runs.
  - Deciding whether a mutant is equivalent takes human judgment, and some of the first labels were wrong.
- **It is practical for a DevOps pipeline.** A full run took about 2 minutes on this project, which is short enough for a nightly CI job, or for every pull request using Stryker's incremental mode.
- **It measures the tests, not the code.** That is still valuable: trustworthy tests are what make it safe to rely on AI-generated code.
