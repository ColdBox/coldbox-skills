---
name: testing-coverage
description: "Use this skill when setting up or interpreting TestBox code coverage on BoxLang: turning on the BoxLang code profiler, the --coverage CLI flags, the coverage options struct (pathToCapture, whitelist, blacklist, coverageThresholds), the coverage browser, Cobertura, LCOV and SonarQube exports, the coverage card in the HTML reporters, publishing coverage in GitHub Actions, or finding untested code."
applyTo: "**/tests/**/*.{bx,bxm,cfc,cfm,cfml}"
---

# Code Coverage with TestBox

## Overview

TestBox measures line coverage with the **BoxLang code profiler**. There are no agents and no instrumentation to buy. Coverage is **BoxLang only**: on Adobe ColdFusion and Lucee every coverage option is ignored and no report is written.

Coverage needs the profiler switched on before BoxLang starts:

```bash
BOXLANG_CODEPROFILERENABLED=true ./run --coverage
```

Without `BOXLANG_CODEPROFILERENABLED=true` no data is captured and no coverage report is written.

> FusionReactor is no longer used for coverage. Drop any FusionReactor setup that older docs describe.

## Run It From the CLI

The BoxLang runner (`./run`) takes these flags:

| Flag | Purpose |
| --- | --- |
| `--coverage` | Turn coverage on (default `false`) |
| `--coverage-path` | Folder to capture, defaults to the project root |
| `--coverage-whitelist` | Globs, relative to the coverage path, to include |
| `--coverage-blacklist` | Globs, relative to the coverage path, to exclude |
| `--coverage-browser-dir` | Folder for the HTML coverage browser (wiped on every run) |
| `--coverage-sonarqube-path` | File for the SonarQube generic coverage XML |
| `--coverage-cobertura-path` | File for the Cobertura XML |
| `--coverage-lcov-path` | File for the LCOV file |

```bash
BOXLANG_CODEPROFILERENABLED=true ./run --coverage \
    --coverage-cobertura-path=$PWD/tests/results/coverage/cobertura.xml \
    --coverage-lcov-path=$PWD/tests/results/coverage/lcov.info \
    --coverage-browser-dir=$PWD/tests/results/coverage/browser
```

Use **absolute** output paths. Relative paths resolve from the runner template, not from where you typed the command.

The console reporter prints `[Total Coverage: NN.N%]` at the end.

## Run It From Code or a Web Runner

```boxlang
testbox = new testbox.system.TestBox(
    directory = "tests.specs",
    options = {
        coverage : {
            enabled        : true,
            pathToCapture  : expandPath( "/root" ),
            whitelist      : "",
            blacklist      : "/testbox,/coldbox,/tests,/modules,Application.bx,/index.bxm",
            browser        : { outputDir : expandPath( "/tests/results/coverage/browser" ) },
            cobertura      : { XMLOutputPath : expandPath( "/tests/results/coverage/cobertura.xml" ) },
            lcov           : { outputPath : expandPath( "/tests/results/coverage/lcov.info" ) },
            sonarQube      : { XMLOutputPath : expandPath( "/tests/results/coverage/sonar.xml" ) },
            coverageThresholds : { good : 85, bad : 50 }
        }
    }
)
writeOutput( testbox.run( reporter = "simple" ) )
```

The `/tests/runner.bxm` template reads the same settings from URL variables with `<bx:param>`: `url.coverageEnabled`, `url.coveragePathToCapture`, `url.coverageWhitelist`, `url.coverageBlacklist`, `url.coverageBrowserOutputDir`, `url.coverageSonarQubeXMLOutputPath`, `url.coverageCoberturaXMLOutputPath` and `url.coverageLcovOutputPath`.

## Options Reference

| Option | Description | Default |
| --- | --- | --- |
| `enabled` | Turn coverage on or off | `false` |
| `pathToCapture` | Absolute root folder to capture, typically the web root | project root |
| `whitelist` | Comma-delimited globs, relative to `pathToCapture`, of the only files to match | everything |
| `blacklist` | Comma-delimited globs, relative to `pathToCapture`, of files to ignore | none |
| `browser.outputDir` | Folder for the HTML coverage browser | none |
| `sonarQube.XMLOutputPath` | File for the SonarQube generic coverage XML | none |
| `cobertura.XMLOutputPath` | File for the Cobertura XML | none |
| `lcov.outputPath` | File for the LCOV file | none |
| `coverageThresholds` | `{ good, bad }` percentages that drive colors, chips and filters | `{ good : 85, bad : 50 }` |

`coverageThresholds` (TestBox 7.3) is the correctly spelled name. The old `coverageTresholds` spelling still works. A file is **good** at or above `good`, **bad** at or below `bad`, and in between otherwise.

Track only your own code. Blacklist frameworks (ColdBox, TestBox), installed `/modules`, build folders and the `/tests` folder, or the numbers will be misleading.

## What You Get (TestBox 7.3)

- **Coverage card** in the HTML reporters (`simple`, `min`, `dot`, `doc`) and in the standalone coverage report: a coverage ring, threshold chips, report paths, your best and worst covered files, and a link to the browser.
- **Coverage browser** (`browser.outputDir`): a self-contained site that works offline. The index has a coverage ring, a stacked bar and threshold chips, files grouped by folder with roll-ups, level and text filters, expand and collapse all, and `/` to focus the filter. Each file page highlights the whole file (BoxLang or CFScript by extension), shows covered, missed and non-executable lines with hit counts, and `N` / `Shift+N` jumps to the next or previous missed line. A light and dark theme switch is built in.
- **Exports** for the tools you already use: Cobertura XML, LCOV and SonarQube generic coverage XML.

## GitHub Actions

Run coverage on the BoxLang jobs only. Publish the Cobertura file as a pull request comment and a job summary, and keep the reports as artifacts.

```yaml
- name: Run Tests
  env:
    BOXLANG_CODEPROFILERENABLED: ${{ startsWith( matrix.cfengine, 'boxlang' ) && 'true' || 'false' }}
    TESTBOX_COVERAGE: ${{ startsWith( matrix.cfengine, 'boxlang' ) && 'true' || 'false' }}
  run: ./run --coverage --coverage-cobertura-path=$PWD/tests/results/coverage/cobertura.xml

- name: Code Coverage Summary
  id: coverage
  if: ${{ always() && hashFiles( 'tests/results/coverage/cobertura.xml' ) != '' }}
  uses: irongut/CodeCoverageSummary@v1.3.0
  with:
    filename: tests/results/coverage/cobertura.xml
    format: markdown
    output: both
    badge: true
    indicators: true
    hide_branch_rate: true
    hide_complexity: true
    thresholds: "50 85"

- name: Add Code Coverage To Job Summary
  if: ${{ always() && steps.coverage.outcome == 'success' }}
  run: cat code-coverage-results.md >> "$GITHUB_STEP_SUMMARY"

- name: Comment Code Coverage On The Pull Request
  # Forks get a read only token, so they only see the job summary
  if: ${{ always() && steps.coverage.outcome == 'success' && github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name == github.repository }}
  uses: marocchino/sticky-pull-request-comment@v2
  continue-on-error: true
  with:
    header: code-coverage
    path: code-coverage-results.md

- name: Upload Code Coverage Artifacts
  if: always()
  uses: actions/upload-artifact@v7
  with:
    name: testbox-coverage
    path: tests/results/coverage/
```

Cobertura and LCOV also feed Codecov, Coveralls and SonarQube.

## Identifying Untested Code

1. Open the coverage browser and filter to the **bad** level.
2. Open a file and press `N` to jump to each missed line.
3. Write a spec for each missed branch, then re-run and watch the file move up.

```boxlang
class extends="testbox.system.BaseSpec" {

    function run() {
        describe( "processOrder status handling", () => {

            it( "handles pending orders", () => {
                expect( orderService.process( { status : "pending" } ).action ).toBe( "queued" )
            } )

            it( "handles cancelled orders", () => {
                expect( orderService.process( { status : "cancelled" } ).action ).toBe( "skipped" )
            } )

            it( "rejects an unknown status", () => {
                expect( () => orderService.process( { status : "unknown" } ) ).toThrow( type = "InvalidStatusException" )
            } )

        } )
    }

}
```

## Improving Coverage Checklist

- [ ] Start the run with `BOXLANG_CODEPROFILERENABLED=true`
- [ ] Blacklist frameworks, modules, build folders and tests
- [ ] Use absolute paths for every output option and flag
- [ ] Cover exception paths with `toThrow()`
- [ ] Cover null and empty input, and boundary values
- [ ] Cover every `switch` and `if` branch
- [ ] Publish the Cobertura file in CI and keep the browser as an artifact

## Learn More

- Docs: https://testbox.ortusbooks.com/digging-deeper/code-coverage
