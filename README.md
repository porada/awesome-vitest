<p align="center">
    <a href="https://github.com/porada/awesome-vitest">
        <picture>
            <source
                srcset=".github/assets/awesome-vitest-dark-scheme-520@3x.png"
                media="(prefers-color-scheme: dark)"
            />
            <source
                srcset=".github/assets/awesome-vitest-light-scheme-520@3x.png"
                media="(prefers-color-scheme: light)"
            />
            <img
                src=".github/assets/awesome-vitest-light-scheme-520@3x.png"
                width="520"
                alt=""
            />
        </picture>
    </a>
</p>

<h1 align="center">Awesome Vitest</h1>

<p align="center">
    <i>pronounced “veetest” (/ˈviːtɛst/)</i>
</p>

<p align="center">
    <a href="https://vitest.dev">Vitest</a> is a next-generation testing framework<br />
    with native support for ES&nbsp;Modules,<br />
    TypeScript, and&nbsp;JSX.
</p>

<p align="center">
    <a href="https://awesome.re"
        ><img
            src="https://awesome.re/badge-flat2.svg"
            alt=""
    /></a>
</p>

<div>&nbsp;</div>

## Official Resources

### Guides

- [Getting Started](https://vitest.dev/guide/)
- [Migrating From Jest](https://vitest.dev/guide/migration/jest)
- [Browser Mode](https://vitest.dev/guide/browser/)

### Tools

- [IDE Integrations](https://vitest.dev/guide/ide)
- [Vitest UI](https://vitest.dev/guide/ui)

### Community

- [Discord](https://chat.vitest.dev)
- [GitHub Discussions](https://github.com/vitest-dev/vitest/discussions)

<div>&nbsp;</div>

## Packages and Tools

### Linting

- [**@vitest/eslint-plugin**](https://github.com/vitest-dev/eslint-plugin-vitest) — The official ESLint plugin.
- [**oxlint**](https://oxc.rs/docs/guide/usage/linter.html) — High-performance linter with built-in Vitest rules.

### Mocking

- [**@async-fn/vitest**](https://github.com/team-igniter-from-houston-inc/async-fn/tree/master/packages/vitest) — Create async mocks with control over when they resolve or reject.
- [**@fetch-mock/vitest**](https://github.com/wheresrhys/fetch-mock/tree/main/packages/vitest) — Mock `fetch` requests with route matching and HTTP-specific assertions.
- [**@suites/doubles.vitest**](https://github.com/suites-dev/unit/tree/master/packages/doubles/vitest) — Automatically mock injected dependencies with Suites.
- [**aws-sdk-client-mock-vitest**](https://github.com/stschulte/aws-sdk-client-mock-vitest) — Assert AWS SDK command calls and inputs.
- [**obsidian-test-mocks**](https://github.com/mnaoumov/obsidian-test-mocks) — Mock the Obsidian plugin API.
- [**react-mock-children**](https://github.com/evanbernstein/react-mock-children) — Mock React child components, assert their props, and trigger callbacks.
- [**tomiko**](https://github.com/Tomiko-M/tomiko) — Record and replay LLM API calls, with assertions for tool calls and estimated cost.
- [**vitest-auto-spy**](https://github.com/ASDAlexey/vitest-auto-spy) — Create typed spies from classes.
- [**vitest-canvas-mock**](https://github.com/wobsoriano/vitest-canvas-mock) — Mock Canvas 2D APIs and snapshot recorded drawing calls.
- [**vitest-fetch-mock**](https://github.com/IanVS/vitest-fetch-mock) — Mock `fetch` requests and responses.
- [**vitest-mock-extended**](https://github.com/eratio08/vitest-mock-extended) — Create type-safe mocks from TypeScript interfaces.
- [**vitest-websocket-mock**](https://github.com/akiomik/vitest-websocket-mock) — Mock WebSocket servers and assert message exchanges.

### Reporters

- [**@ctrl/sentry-tests**](https://github.com/scttcper/dom/tree/main/packages/sentry-tests) — Sentry reporter for failed and flaky tests, with execution traces and page captures.
- [**@flakiness/vitest**](https://github.com/flakiness/vitest) — Flakiness.io reporter.
- [**@kinora/vitest-reporter**](https://github.com/kinora-dev/kinora/tree/main/packages/vitest-reporter) — Kinora reporter with Playwright traces and Storybook integration.
- [**@mergifyio/vitest**](https://docs.mergify.com/test-engine/test-frameworks/vitest/) — Mergify reporter with flaky test detection and quarantine.
- [**@probara/vitest-reporter**](https://github.com/cynch-me/probara-sdk/tree/main/packages/vitest-reporter) — Probara reporter.
- [**@qualflare/vitest**](https://github.com/Qualflare/qualflare-vitest) — Qualflare reporter with retry history.
- [**@testream/vitest-reporter**](https://docs.testream.app/reporters/vitest) — Testream reporter with Jira integration.
- [**allure-vitest**](https://github.com/allure-framework/allure-js/tree/main/packages/allure-vitest) — Allure reporter with test steps and attachments.
- [**power-mode-reporter.vitest**](https://github.com/nomasprime/power-mode-reporter.vitest) — Customizable dot reporter with macOS sound notifications.
- [**vitest-llm-reporter**](https://github.com/hansjm10/vitest-llm-reporter) — JSON reporter for LLMs, with compact output, failure context, and streaming progress.
- [**vitest-md-reporter**](https://github.com/robertozmc/vitest-md-reporter) — Markdown reporter for CI and coding agents.
- [**vitest-qase-reporter**](https://github.com/qase-tms/qase-javascript/tree/main/qase-vitest) — Qase TestOps reporter.
- [**vitest-sentry-reporter**](https://github.com/cadesalaberry/vitest-sentry-reporter) — Sentry reporter for failed tests.
- [**vitest-sonar-reporter**](https://github.com/AriPerkkio/vitest-sonar-reporter) — SonarQube reporter for test execution results.
- [**vitest-teamcity-reporter**](https://github.com/eratio08/vitest-teamcity-reporter) — TeamCity reporter.
- [**vitest-tesults-reporter**](https://github.com/tesults/vitest-tesults-reporter) — Tesults reporter with local JSON output.
- [**vitest-time-stats-reporter**](https://github.com/crcatala/vitest-time-stats-reporter) — Reporter showing test duration distributions and highlighting slow tests.

### Snapshot Testing

- [**@cronn/vitest-file-snapshots**](https://github.com/cronn/file-snapshots/tree/main/packages/vitest-file-snapshots) — Snapshot data into JSON, text, and Markdown table files.
- [**path-serializer**](https://github.com/rstackjs/path-serializer) — Serialize file paths into consistent, cross-platform strings.
- [**tsnapi**](https://github.com/antfu/tsnapi) — Guard exported APIs against unintended breaking changes.
- [**vitest-ansi-serializer**](https://github.com/43081j/vitest-ansi-serializer) — Serialize ANSI escape sequences into human-readable strings.
- [**vitest-directory-snapshot**](https://github.com/XaveScor/vitest-directory-snapshot) — Snapshot directory trees, including file contents.
- [**vitest-react-serializer**](https://github.com/porada/vitest-react-serializer) — Serialize React components into formatted HTML.
- [**vitest-snap**](https://github.com/Odonno/vitest-snap) — Snapshot data into plain text, JSON, YAML, and Markdown table files, with redaction for structured formats.
- [**vitest-snapshot-tools**](https://github.com/atombarel/vitest-snapshot-tools/tree/main/packages/vitest-snapshot-tools) — Review snapshot updates in a local UI and selectively apply them.
- [**vue3-snapshot-serializer**](https://github.com/tjw-lint/vue3-snapshot-serializer) — Serialize Vue 3 components into formatted HTML.

### Visual Regression Testing

- [**@argos-ci/vitest**](https://github.com/argos-ci/argos-javascript/tree/main/packages/vitest) — Review changes to browser screenshots and value snapshots in Argos.
- [**@brachkow/vitest-image-snapshot**](https://github.com/brachkow/vitest-image-snapshot) — Compare PNG snapshots with async matching for concurrent tests.
- [**@chialab/vitest-csf-visual-regression**](https://chialab.github.io/rna/guide/vitest-csf-visual-regression) — Generate screenshot tests from Storybook stories with deterministic mocks.
- [**@chromatic-com/vitest**](https://www.chromatic.com/docs/vitest/) — Capture DOM snapshots from Browser Mode tests for visual regression testing and review in Chromatic.
- [**@snapvisor/vitest**](https://github.com/DevinoSolutions/snapvisor-js/tree/main/packages/vitest) — Review changes to browser screenshots and value snapshots in Snapvisor.
- [**@storycap-testrun/browser**](https://github.com/reg-viz/storycap-testrun/tree/main/packages/browser) — Capture Storybook screenshots with stability checks and per-story controls.
- [**@uiverify/vitest**](https://github.com/uiverify/uiverify/tree/main/packages/vitest) — Capture DOM snapshots from component tests for hosted visual regression testing.
- [**v-snap**](https://github.com/yortus/mvt-games/tree/main/packages/libraries/v-snap) — Snapshot canvas views in Chromium with controlled fonts, software rendering, and built-in support for PixiJS and Three.js.
- [**vitest-image-snapshot**](https://github.com/webgpu-tools/wesl-js/tree/main/packages/vitest-image-snapshot) — Compare `ImageData` and PNG buffers against baselines, with HTML diff reports.
- [**vitest-pdf-snapshot**](https://github.com/dapotatoman/vitest-pdf-snapshot) — Compare rendered PDFs against PNG snapshots.
- [**vitest-screenshot**](https://github.com/bhouston/vitest-gpu/tree/main/packages/vitest-screenshot) — Compare canvases and pixel buffers against image baselines in Node.js.

### Accessibility Testing

- [**@accesslint/vitest**](https://github.com/AccessLint/accesslint/tree/main/vitest) — Run accessibility tests with AccessLint.
- [**vi-axe**](https://github.com/dhshah/vi-axe/tree/main/packages/vi-axe) — Run accessibility tests with axe.
- [**vitest-accessibility-checker**](https://www.npmjs.com/package/vitest-accessibility-checker) — Run accessibility tests in Browser Mode with IBM Equal Access Accessibility Checker.

### Coverage

- [**davelosert/vitest-coverage-report-action**](https://github.com/davelosert/vitest-coverage-report-action) — Show coverage changes and link to uncovered lines in pull request comments and workflow summaries.
- [**nextcov**](https://github.com/stevez/nextcov) — Collect Playwright E2E coverage for Next.js and Vite apps and merge it with Vitest coverage.
- [**supercov**](https://github.com/supercorp-ai/supercov) — Measure per-test coverage, including MC/DC.
- [**vitest-monocart-coverage**](https://github.com/cenfun/vitest-monocart-coverage) — Generate Monocart reports from V8 coverage data, with byte coverage statistics.

### Benchmarking

- [**@codspeed/vitest-plugin**](https://github.com/CodSpeedHQ/codspeed-node/tree/main/packages/vitest-plugin) — Track benchmark performance and detect slowdowns.

### Environments

- [**@cloudflare/vitest-plugin**](https://developers.cloudflare.com/workers/testing/vitest-integration/) — Run tests in a Cloudflare Workers runtime.
- [**@webcontainer/test**](https://github.com/stackblitz/webcontainer-test) — Test applications running in StackBlitz WebContainers.
- [**biloba**](https://github.com/onsi/biloba/tree/master/typescript) — Test web apps in Chrome from Node.js, with isolated sessions.
- [**slicetest**](https://github.com/revo1290/slicetest) — Run API integration tests with real databases, stubbed services, and OpenAPI checks.
- [**thumbjar**](https://github.com/portabletext/thumbjar) — Test rich text editors with real Android and iOS keyboards.
- [**vitecompose**](https://github.com/vitekube/vitecompose) — Run integration tests against Docker Compose stacks, with stack reuse and failure diagnostics.
- [**vitekube**](https://github.com/vitekube/vitekube) — Run Kubernetes integration tests on real clusters with isolated namespaces.
- [**vitest-environment-happy-dom-extended**](https://github.com/laststance/happy-dom-extended/tree/main/packages/vitest-happy-dom-extended) — Run tests in Happy DOM with real Canvas 2D rendering and extended Web APIs.
- [**vitest-environment-rsdom**](https://github.com/sagiereder/rsdom/tree/main/packages/vitest-environment-rsdom) — Run tests in `rsdom`, a drop-in `jsdom` replacement accelerated with Rust.
- [**vitest-environment-wasm-quickjs-dom**](https://github.com/SoraKumo001/wasm-html-to-image/tree/master/packages/vitest-environment-wasm-quickjs-dom) — Run DOM tests with QuickJS running in WebAssembly.
- [**vitest-environment-web-ext**](https://github.com/crxjs/vitest-environment-web-ext) — Test Chrome extensions end to end with Playwright.
- [**vitest-environment-webgl-node**](https://github.com/bhouston/vitest-gpu/tree/main/packages/vitest-environment-webgl-node) — Run WebGL tests in Node.js without a browser.
- [**vitest-environment-webgpu-node**](https://github.com/bhouston/vitest-gpu/tree/main/packages/vitest-environment-webgpu-node) — Run WebGPU tests in Node.js without a browser.
- [**vitest-plugin-vscode**](https://github.com/Darhagonable/vitest-plugin-vscode) — Test extensions inside VS Code.
- [**vitest-pool-quickjs**](https://github.com/tom96da/vitest-pool-quickjs) — Run test files in QuickJS through a custom pool.
- [**vitest-pool-react-native**](https://github.com/rexxars/vitest-pool-react-native) — Run library tests in React Native with Metro and Hermes on iOS and Android.
- [**warpdom**](https://github.com/sonukapoor/warpdom) — Run DOM tests with `jsdom` compatibility profiles and optional selective test isolation.

### Language Support

- [**@rezless/vitest**](https://github.com/i-doll/rezless/tree/main/packages/vitest) — Test Linden Scripting Language scripts with virtual time and mockable APIs.
- [**rescript-vitest**](https://github.com/cometkim/rescript-vitest) — Write tests in ReScript.
- [**vitest-bats**](https://github.com/spencerbeggs/vitest-bats) — Test Bash scripts through BATS.
- [**vitest-pool-assemblyscript**](https://github.com/themattspiral/vitest-pool-assemblyscript) — Run AssemblyScript tests in isolated WASM instances.

### Framework and Library Support

- [**@analogjs/vitest-angular**](https://github.com/analogjs/analog/tree/beta/packages/vitest-angular) — Test Angular projects with CLI integration and `TestBed` setup.
- [**@augeo/assay**](https://github.com/AugeoCorp/assay) — Test Shopify Liquid templates with Vitest Browser Mode.
- [**@effect/vitest**](https://github.com/Effect-TS/effect/tree/main/packages/vitest) — Test Effect-based code with automatic resource cleanup, shared layers, and a simulated clock.
- [**@ng-native/testing**](https://github.com/ng-native/ng-native/tree/main/packages/testing) — Test Angular Native components in Node.js.
- [**@nuxt/test-utils**](https://github.com/nuxt/test-utils) — Test Nuxt apps with unit and end-to-end helpers.
- [**@quasar/quasar-app-extension-testing-unit-vitest**](https://github.com/quasarframework/quasar-testing/tree/dev/packages/unit-vitest) — Set up unit tests for Quasar apps.
- [**@stencil/vitest**](https://github.com/stenciljs/vitest) — Test Stencil components in Node.js and Browser Mode.
- [**@storybook/addon-vitest**](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon) — Run Storybook stories as component tests in Browser Mode.
- [**@wojtekmaj/vitest-react-native**](https://github.com/wojtekmaj/vitest-react-native) — Test React Native projects with the framework’s official mocks.
- [**@workflow/vitest**](https://workflow-sdk.dev/docs/testing) — Test Workflow SDK workflows without a server.
- [**ember-vitest**](https://github.com/NullVoxPopuli/ember-vitest) — Test Ember projects.
- [**expo-vitest**](https://github.com/kat-tax/expo-vitest) — Test Expo apps with shared APIs for unit and device tests.
- [**gesso-testing**](https://github.com/kevinpbaker/gesso/tree/main/packages/testing) — Test Gesso components without a browser, with semantic queries and layout diagnostics.
- [**nitro-test-utils**](https://github.com/johannschopplich/nitro-test-utils) — Test Nitro apps with production build support and local Cloudflare bindings.
- [**shopify-function-tester**](https://github.com/Rabin-p/shopify-function-tester) — Test Shopify Functions against resource limits and input query rules.
- [**vitest-browser-preact**](https://github.com/JoviDeCroock/vitest-browser-preact) — Test Preact components in Browser Mode.
- [**vitest-browser-three**](https://github.com/linbingquan/vitest-browser-three) — Test Three.js shader logic on a real GPU.
- [**vitest-expo**](https://github.com/niondigital/vitest-expo) — Test Expo apps with SDK-specific mocks and navigation helpers.
- [**vitest-native**](https://github.com/danfry1/vitest-native/tree/main/packages/vitest-native) — Test React Native components using real framework code with mocked native modules.
- [**vitest-plugin-rsc**](https://github.com/storybookjs/vitest-plugin-rsc) — Test React Server Components and Next.js App Router apps in Browser Mode.

### Database Testing

- [**neon-testing**](https://github.com/starmode-base/neon-testing) — Run tests against isolated Neon Postgres branches.
- [**vitest-dynoxide**](https://github.com/seek-oss/vitest-dynoxide) — Test DynamoDB integrations with automatic table setup and isolation between test files.
- [**vitest-groq**](https://github.com/sanity-labs/vitest-groq) — Test GROQ queries and execution plans.
- [**vitest-mongo**](https://github.com/danielpza/vitest-mongo) — Start MongoDB test instances and expose their connection URI.
- [**vitest-prisma**](https://github.com/aiji42/vitest-prisma) — Roll back Prisma database changes after each test, with savepoints for nested transactions.

### Developer Tool Testing

- [**@termless/test**](https://github.com/beorn/termless) — Test terminal applications across multiple terminal emulators.
- [**boxtester**](https://github.com/boxtester-dev/boxtester) — Test AI agent sandbox policies for file access, network requests, and credentials.
- [**eslint-vitest-rule-tester**](https://github.com/antfu-collective/eslint-vitest-rule-tester) — Test ESLint rules and autofixes with snapshots.
- [**mcp-vitest**](https://github.com/nixrajput/mcp-vitest) — Test MCP servers.

### Test Utilities

- [**@logtape/testing-vitest**](https://github.com/dahlia/logtape/tree/main/packages/testing-vitest) — Report LogTape logs when tests fail.
- [**openapi-matchers**](https://github.com/josunghoon53/openapi-matchers) — Validate HTTP responses against OpenAPI specifications and report untested responses.
- [**standard-matchers**](https://github.com/catena-labs/standard-parse/tree/main/packages/standard-matchers) — Validate against Standard Schema, with assertions on parsed values.
- [**vitest-browser-commands**](https://github.com/ocavue/vitest-browser-commands/tree/master/packages/vitest-browser-commands) — Control input, emulate media, and request garbage collection with Playwright.
- [**vitest-fail-on-console**](https://github.com/thomasbrodusch/vitest-fail-on-console) — Fail tests on unexpected console errors and warnings.
- [**vitest-plugin-random-seed**](https://github.com/aklinker1/vitest-plugin-random-seed) — Provide a reproducible seed for random test data generators.
- [**vitest-testdirs**](https://github.com/luxass/vitest-testdirs) — Run tests against isolated directory fixtures.

### Test Documentation

- [**@describe-me/vitest**](https://github.com/grzehub/describe-me/tree/main/packages/vitest) — Generate React component documentation from existing tests.
- [**@effect/doctest**](https://github.com/Effect-TS/effect/tree/main/packages/tools/doctest) — Turn TypeScript snippets from JSDoc, Markdown, and MDX into runnable tests.
- [**executable-stories-vitest**](https://github.com/jagreehal/executable-stories/tree/main/packages/executable-stories-vitest) — Write `Given`/`When`/`Then` stories in tests and generate documentation.
- [**skillunit**](https://github.com/Elecash/skillunit) — Generate agent skills from tests and flag outdated instructions.

### Test Design

- [**@amiceli/vitest-cucumber**](https://github.com/amiceli/vitest-cucumber) — Run Gherkin scenarios and detect missing steps.
- [**@botpress/vai**](https://github.com/botpress/botpress/tree/master/packages/vai) — Evaluate output with LLM assertions, ratings, and structured extraction.
- [**@contract-case/contract-case-vitest**](https://github.com/case-contract-testing/contract-case) — Define and verify consumer-driven contracts for HTTP interactions and function calls.
- [**@epure/vitest**](https://github.com/epuremethod/vitest) — Run Gherkin scenarios and structured YAML fixtures as tests.
- [**@fast-check/vitest**](https://github.com/dubzzz/fast-check/tree/main/packages/vitest) — Find edge cases with property-based testing and simplify failing inputs.
- [**@harnessed-ts/dom**](https://github.com/joegaudet/harnessed/tree/main/packages/dom) — Test components through reusable harnesses with Testing Library.
- [**archunit**](https://github.com/LukasNiessen/ArchUnitTS) — Enforce architectural rules, including layer boundaries and naming conventions.
- [**eutaxy**](https://github.com/Kaisenwerk/eutaxy) — Test Cloudflare Workers and AWS Lambda with deterministic simulation, fault injection, and invariant checks.
- [**feat2test**](https://github.com/aquine-kujaruk/feat2test) — Generate TypeScript tests from Gherkin and keep editable step adapters in sync.
- [**vitest-evals**](https://github.com/getsentry/vitest-evals/tree/main/packages/vitest-evals) — Evaluate AI applications with LLM judges, tool call assertions, and score reports.
- [**vitiate**](https://github.com/mjkoo/vitiate) — Find bugs with fuzz testing and replay failing inputs as regression tests.

### Test Execution

- [**@djankies/vitest-mcp**](https://github.com/djankies/vitest-mcp) — Run tests through MCP with structured results and coverage analysis.
- [**@knapsack-pro/vitest**](https://github.com/KnapsackPro/knapsack-pro-js/tree/main/packages/vitest) — Dynamically distribute tests across CI nodes using Knapsack Pro.
- [**@liveapp/dvitest**](https://github.com/liveappbase/dvitest) — Queue test runs across projects and optionally run them on remote machines.
- [**@nx/vitest**](https://nx.dev/docs/technologies/test-tools/vitest/introduction) — Run tests in Nx workspaces, with inferred tasks and CI splitting by test file.
- [**@vitejs/devtools-vitest**](https://devtools.vite.dev/vitest/) — Run and watch tests from Vite DevTools.
- [**milon-cli**](https://github.com/di0rio/milon) — Run Vitest tests through a Rust engine and an interactive terminal interface.
- [**neotest-vitest**](https://github.com/marilari88/neotest-vitest) — Run and debug tests in Neovim through Neotest.
- [**testlanes**](https://github.com/dblock/testlanes) — Balance test shards in GitHub Actions using automatically collected timing history.
- [**vitest-pool-fastforks**](https://github.com/magurotuna/vitest-pool-fastforks) — Reduce test startup overhead with reused child processes and a fresh Node.js environment for each file.

### Test Selection

- [**@goodfoot/vitest-cache**](https://github.com/goodfoot-io/marketplace/tree/main/packages/vitest-cache) — Cache passing test results by input content, with reuse across Git worktrees.
- [**barringer**](https://github.com/remylagerweij/barringer/tree/main/packages/barringer) — Select tests affected by changes to individual exports, accounting for module mocks.
- [**bivium**](https://github.com/metonym/bivium) — Select affected tests before installing project dependencies.
- [**tracegate-ci**](https://github.com/davidscotttufts/tracegate-ci) — Validate test selection against full runs before skipping tests in local CI, then spot-check the skips.
- [**vitest-affected**](https://github.com/craigvandotcom/vitest-affected) — Select affected tests using a persistent runtime dependency graph.
- [**vitest-git-trigger-patterns**](https://github.com/manbearwiz/vitest-git-trigger-patterns) — Map changed files to specific tests during `--changed` runs.

### Test Analysis

- [**@frontendcasebook/vitest-env-audit**](https://github.com/AnimeshPandey/frontendcasebook/tree/main/packages/vitest-env-audit) — Find test files that pass without a DOM and optionally switch them to `node`.
- [**@mizchi/mutator**](https://github.com/mizchi/mutator) — Find gaps in tests through mutation testing, with Git diff filtering and cached results.
- [**@stryker-mutator/vitest-runner**](https://stryker-mutator.io/docs/stryker-js/vitest-runner/) — Measure test effectiveness with Stryker mutation testing.
- [**bruise**](https://github.com/towa0/bruise) — Run mutation tests and simulate HTTP failures based on the Git diff.
- [**firstfail**](https://github.com/JameMy0001/firstfail) — Check that new and updated tests fail on the old code and pass on the new code.
- [**flaky-quarantine**](https://github.com/nathaniel-bishop/flaky-quarantine) — Detect and quarantine flaky tests in CI, with history stored on a Git branch.
- [**mootant**](https://github.com/mootantjs/mootant) — Find test gaps with mutation testing, including Vue and Svelte templates.
- [**orphan-tests**](https://github.com/Aadi071/orphan-tests) — Find test files that no GitHub Actions job runs and explain why.
- [**oxmutate**](https://github.com/ofri-peretz/burgee/tree/main/packages/oxmutate) — Find test gaps with mutation testing and formal model oracles.
- [**saidvsdid**](https://github.com/JorgeAV99/saidvsdid) — Detect deleted, skipped, or weakened tests and test configuration changes in pull requests.
- [**targeted-mutation**](https://github.com/t-k/targeted-mutation-ts) — Find missing test inputs and assertions with mutations based on observed values.
- [**test-inventory**](https://github.com/Huldoser/test-inventory) — Extract test metadata from source, including tags, skip conditions, and skip reasons.
- [**typescript-crap**](https://github.com/RuiCostafrg/typescript-crap) — Rank TypeScript functions by complexity and coverage, and check pull requests against a saved baseline.
- [**tzproof**](https://github.com/Md-Nrahman/tzproof) — Find date bugs by rerunning tests across time zones and calendar edge cases.
- [**vitest-dedup**](https://github.com/figueiredoluiz/vitest-dedup) — Find duplicate and near-duplicate tests through static analysis.
- [**vitest-flaky**](https://github.com/sansanth/vitest-flaky) — Find flaky tests locally by varying timer delays and test order, with seeds for replay.

### Agent Skills

- [**antfu/skills@vitest**](https://github.com/antfu/skills/blob/main/skills/vitest/SKILL.md) — Guidance on writing tests, mocking, configuring coverage, and using fixtures.

<div>&nbsp;</div>

---

<div>&nbsp;</div>
<div>&nbsp;</div>
<div>&nbsp;</div>

<p align="center">
    <a href="https://github.com/porada/awesome-vitest">
        <picture>
            <source
                srcset=".github/assets/awesome-vitest-dark-scheme-100@3x.png"
                media="(prefers-color-scheme: dark)"
            />
            <source
                srcset=".github/assets/awesome-vitest-light-scheme-100@3x.png"
                media="(prefers-color-scheme: light)"
            />
            <img
                src=".github/assets/awesome-vitest-light-scheme-100@3x.png"
                width="100"
                alt=""
            />
        </picture>
    </a>
</p>

<p align="center">Awesome Vitest is curated by&nbsp;<a href="https://dom.engineering">Dom&nbsp;Porada</a>.<br />Licensed under <code>CC0-1.0</code>.</p>

<div>&nbsp;</div>
