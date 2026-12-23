---
title: Usage
type: guide
order: 30
---

# Usage

## Configuration

The first time you run Infection for your project, it will ask you several questions to create a config file `infection.json5`, with the following structure:

``` json
{
    "source": {
        "directories": [
            "src"
        ],
        "excludes": [
            "Config",
            "Folder/with/File.php",
            "/\\.interface\\.php/",
            "{Infrastructure/.*}"
        ]
    },
    "timeout": 10,
    "threads": "max",
    "logs": {
        "text": "infection.log",
        "html": "infection.html",
        "summary": "summary.log",
        "json": "infection-log.json",
        "perMutator": "per-mutator.md",
        "github": true,
        "gitlab": "gitlab-code-quality.json",
        "stryker": {
            "badge": "/^release-.*$/"
        },
        "summaryJson": "summary.json"
    },
    "tmpDir": "/opt/tmp-folder",
    "phpUnit": {
        "configDir": "app",
        "customPath": "devTools/phpunit-12.phar"
    },
    "phpStan": {
        "configDir": "app",
        "customPath": "devTools/phpstan.phar"
    },
    "mago": {
        "configDir": "app",
        "customPath": "devTools/mago"
    },
    "psalm": {
        "configDir": "app",
        "customPath": "devTools/psalm"
    },
    "mutators": {
        "global-ignore": [
            "FooClass::__construct"
        ],
        "global-ignoreSourceCodeByRegex": [
            "Assert::.*"
        ],
        "@default": true,
        "@function_signature": false,
        "TrueValue": {
            "ignore": [
                "NameSpace\\*\\Class::method"
            ],
            "ignoreSourceCodeByRegex": [
                "\\$this->logger.*"
            ]
        }
    },
    "timeoutsAsEscaped": true,
    "maxTimeouts": 10,
    "dotsPerRow": 80,
    "testFramework":"phpunit",
    "testFrameworkExtraArgs": "--filter=Unit",
    "staticAnalysisTool":"phpstan",
    "bootstrap":"./infection-bootstrap.php",
    "initialTestsPhpOptions": "-d zend_extension=xdebug.so"
}
```

If you want to override settings locally, create and commit to VCS `infection.json5.dist` but locally use `infection.json5` which should be ignored (e.g. in `.gitignore`).

> By default, Infection uses [`json5`](https://json5.org/) format for configuration file. It allows using comments, ES5-like keys and many more. But if you for some reason can't use it, Infection also supports `json` format. 

### Configuration settings

* `source` section:
  * `directories` - array, contains all folders with source code you want to mutate. Can be `.`, but make sure to exclude `vendor` in this case. Paths are relative to the configuration file location.
  * `excludes` - array, contains all folders or files you want to exclude within your source folders. It accepts full paths, as well as regular expressions, enclosed [by any delimiter accepted by PHP](https://www.php.net/manual/en/regexp.reference.delimiters.php). It accepts glob pattern too. However, its usage is discouraged, as it does not work exactly the same in all OS.
    Infection automatically excludes `vendor`, `test`, `tests` folders if the source folder is `.` (current dir). Make sure to not mutate your test suite.
    Paths under `excludes` key are relative to the `source.directories` folders.
    Here are some examples of `excludes`, assuming that `src` is defined in `source.directories`:
    * `"excludes": ["Config"]` skips the folder `src/Config`.
    * `"excludes": ["Folder/with/File.php"]` skips the file `src/Folder/with/File.php`.
    * `"excludes": ["/\\.interface\\.php/"]` skips all files containing `.interface.php` in the name.
    * `"excludes": ["{Infrastructure/.*}"]` skips all files within `src/Infrastructure` folder. Note that braces (`{}`) is a valid regex delimiter in PHP.
    * `"excludes": ["{.*/Infrastructure/.*}"]` skips all files within the `Infrastructure` path of the second level of directories within `src`. Therefore, `src/Shared/Infrastructure` or `src/SomeBoundedContext/Infrastructure` would be excluded, whereas `src/Shared/Domain` or `src/SomeBoundedContext/Application` would not.
    Use `bin/infection config:list-sources` to debug and see which files are to be used excluded. This command understands `infection.json5` file as well as different CLI options, such as `--filter` etc.
* `timeout` - the maximum allowed time for mutated processes to run, in whole seconds, before they are considered a timeout. Make sure to set it to higher value than your tests are executed in seconds to avoid false-positives.
* `threads` - the number of threads to use by the runner when executing the mutations. Use `"auto"` (default) to let Infection select the count, or `"max"` to use all the available CPU cores but one. See [`--threads`](/guide/command-line-options.html#threads-or-j).
* `logs`
  * `text` - human-readable text log file. Must see to understand what is going on during mutation process.
  * `html` - human-readable report, similar to PHPUnit HTML report. Based on [Stryker Elements](https://stryker-mutator.io/blog/one-mutation-testing-html-report/). Here is [an example](/static/html-report-example.html) for Infection itself. If you want to store HTML report in the cloud (useful for OSS projects), see [Stryker Dashboard](/guide/mutation-badge.html) integration.
  * `summary` - summary log file, which will only display the amount of mutants per category, (Killed, Errored, Escaped, Timed Out, [Skipped](/2020/08/18/whats-new-in-0.17.0/#Skip-S-mutations-that-are-over-specified-time-limit), and Not Covered)
  * `json` - machine-readable file in JSON format. Can be programmatically analyzed. In addition to general stats, contains original, mutated code, diff and test framework output for each Mutant.
  * `perMutator` - a markdown file which will give a break-down of the effectiveness of each mutator.  
  Each of the above logs accept a local filename to write to (eg `infection.log`), or you can write to a PHP stream using `php://stdout`, `php://stderr`, or `php://output`. This can be useful in CI to store the mutation results in the output, or in same-process PHP wrappers to capture the output with output buffering.
  * `github` - prints GitHub Annotation warnings right in the Pull Request. Supposed to be used with GitHub Actions. See [`--logger-github`](/guide/command-line-options.html#logger-github), but usually not necessary as it is automatically detected.
  * `gitlab` - GitLab (Code Climate) code quality report. Can be processed as a `codequality` report artifact in Gitlab.
  * `summaryJson` - machine-readable file in JSON format like `json` but containing only general stats. Can be programmatically analyzed, for example on CI.
* `tmpDir` - Optional. It's a folder where Infection creates its configs, caches and other stuff. It may be useful for people who doesn't have access to the default system temporary folder and/or doesn't have write permissions. Either absolute `/tmp/folder` or relative `var/cache` paths can be used.
* `phpUnit` - optional key
  * `configDir` - custom directory path with `phpunit.xml.dist` file. This is useful for example for old Symfony app, where `phpunit.xml.dist` is located at `./app`
  * `customPath` - custom path to PHPUnit executable. This is useful when you run tests by external shared phar file that is located outside project root. Relative paths are relative to the configuration file.
* `phpStan` - optional key
    * `configDir` - custom directory path with `phpstan.neon.dist` file.
    * `customPath` - custom path to PHPStan executable. This is useful when you run static analysis by external shared phar file that is located outside project root. Relative paths are relative to the configuration file.
* `mago` - optional key
    * `configDir` - custom directory path with `mago.toml` file.
    * `customPath` - custom path to mago executable. This is useful when you run static analysis by external file that is located outside project root. Relative paths are relative to the configuration file.
* `psalm` - optional key
    * `configDir` - custom directory path with `psalm.xml`, `psalm.xml.dist` or `psalm.dist.xml` file.
    * `customPath` - custom path to Psalm executable. This is useful when you run static analysis by external file that is located outside project root. Relative paths are relative to the configuration file.
* `ignoreMsiWithNoMutations` - optional key, whether to ignore MSI violations with zero mutations
* `minMsi` - optional key, a value for the Minimum Mutation Score Indicator (MSI) percentage value
* `minCoveredMsi` - optional key, a value for the Minimum Covered Code Mutation Score Indicator (MSI) percentage value
* `timeoutsAsEscaped` - optional key, treats timed-out mutants as escaped in MSI calculation, giving an honest picture of test quality. See [`--with-timeouts`](/guide/command-line-options.html#with-timeouts)
* `maxTimeouts` - optional key, maximum number of allowed timed-out mutants before the build fails. See [`--max-timeouts`](/guide/command-line-options.html#max-timeouts)
* `dotsPerRow` - optional key, number of dots per row in the dot progress formatter. Accepts a positive integer or the literal `"max"` to fit the terminal width. Defaults to `50`. See [`--dots-per-row`](/guide/command-line-options.html#dots-per-row)
* `mutators`: optional key, it contains the settings for different mutations and profiles, read more about it [here](/guide/profiles.html)
* `testFramework`: optional key, it sets the framework to use for testing. Defaults to `phpunit`. This gets overridden by the `--test-framework` command line argument.
* `testFrameworkExtraArgs`: optional key, specifies additional arguments to pass to the test framework (e.g. enabling verbose mode). `--test-framework-extra-args` overrides this option.
* `testFrameworkOptions`: deprecated. Use `testFrameworkExtraArgs` or `--test-framework-extra-args`.
* `staticAnalysisTool`: optional key, enables static analysis integration to catch escaped mutants. Supports `"phpstan"`, `"mago"` and `"psalm"`. When enabled, Infection will run the static analysis tool on mutants that escape the test suite to identify additional issues like type violations, dead code, or unreachable paths. This helps improve mutation testing effectiveness by catching errors that tests might miss. Can be overridden by the `--static-analysis-tool` command line argument.
* `staticAnalysisToolOptions` optional key, it specifies additional options to pass to the static analysis tool (e.g. memory limit). `--static-analysis-tool-options` will override this option.
* `bootstrap`: optional key, use it to specify a file to include as part of the startup to pre-configure the Infection environment. Useful for adding custom autoloaders not included in composer.
* `initialTestsPhpOptions`: optional key, specify additional php options for the initial test (IE: Enabling X-Debug). `--initial-tests-php-options` will override this option.

<p class="tip">You can check the result of the source configuration by executing `infection config:list-sources`.</p>


#### How to use custom autoloader or bootstrap file

If you have a custom autoloader or bootstrap file for your application, you should tell Infection about it.

For example, you have

```php
// custom-autoloader.php

require 'NonPsr4CompliantFile.php';
```

then you have to add it to the `infection.json5` file:

```json
{
    "bootstrap": "./custom-autoloader.php"
}
```

Thus, Infection will know how to autoload `NonPsr4CompliantFile` class. Without adding it to the config, Infection will not be able to create Mutations because internally it uses `new \ReflectionClass()` objects.

## Running Infection

Ensure that your tests are all in a passing state (incomplete and skipped tests are allowed). Infection will quit if any of your tests are failing.

If you have installed Infection as a global composer package, just run it in your project's root:

```shell
infection
```

or if you cloned it to some folder:

```shell
# cd /path/to/project/root

~/infection/bin/infection
```

### Running with `Xdebug`

In order to run Infection with Xdebug, you have several options:

#### Enable Xdebug globally

In this case just run

```shell
./infection.phar --threads=4
```

#### Enable Xdebug per process

Since Infection needs Xdebug *only* to generate code coverage in a separate process, it is possible to enable debugger just there. 

Assuming Xdebug is disabled globally, run

```shell
./infection.phar --initial-tests-php-options="-d zend_extension=xdebug.so"
```

### Running with `phpdbg`

In order to run Infection with `phpdbg` instead of Xdebug, you need to execute the following command:

```shell
phpdbg -qrr infection.phar
```

### Running with `turbocov`

[turbocov](https://github.com/shipmonk-rnd/turbocov) is a fast line coverage driver. It requires PHP 8.4+ and PHPUnit 13.3+, and cannot be loaded together with Xdebug or PCOV.

Install the extension and its PHPUnit driver:

```shell
pie install shipmonk/turbocov
composer require --dev shipmonk/turbocov-phpunit
```

and configure the driver in `phpunit.xml`:

```xml
<coverage driver="ShipMonk\Turbocov\TurbocovDriver"/>
```

Then run Infection as usual:

```shell
./infection.phar --threads=4
```

turbocov only collects coverage for the paths listed in its `turbocov.collect_paths` setting. Infection sets it to your [source directories](#configuration) for the initial test run, unless you configure it yourself, e.g. with `--initial-tests-php-options="-d turbocov.collect_paths=src"`.

turbocov can also be enabled for the initial test run only:

```shell
./infection.phar --initial-tests-php-options="-d extension=turbocov"
```

### Running without debugger

It is possible to run Infection without any debugger enabled. However, in this case you should provide already generated code coverage as an option

```shell
./infection.phar --coverage=path/to/coverage
```

> [Read more](./command-line-options.html#coverage) what types of coverage Infection requires and how to do it.

### `@infection-ignore` support

With `@infection-ignore`, you can skip specific [mutators](/guide/mutators.html) for a class, method, or statement. Other enabled mutators can still apply. For example, this annotation skips two mutators throughout `values()`:

```php
class Example
{
    // @infection-ignore ArrayItemRemoval, FalseValue
    public function values(): array
    {
        return [false, true];
    }

    public function otherValues(): array
    {
        return [false, true];
    }
}
```

Infection won't remove items from the array in `values()` with `ArrayItemRemoval` or change its `false` to `true` with `FalseValue`. It can still change `true` to `false` with `TrueValue`. The annotation doesn't affect `otherValues()`, where all enabled mutators remain available.

#### Mutator names and warnings

The annotation accepts a comma-separated list of [mutator names](/guide/mutators.html) on one comment line. Names are case-sensitive, and spaces around them are optional. Ordinary comments and PHPDoc comments both work. Configured custom mutator names are supported too; profiles such as `@default` and wildcard patterns aren't.

For example, `FalseValue` is a recognised name, but `falsevalue` isn't:

```php
// @infection-ignore FalseValue, falsevalue
return [false, true];
```

Infection skips `FalseValue` here and warns about `falsevalue`. The warning identifies the source file and the annotated statement's line number, for example:

```text
[warning] Unknown mutator "falsevalue" in @infection-ignore at /app/src/Example.php:12.
```

An empty list also produces a warning and doesn't exclude any mutators:

```php
// @infection-ignore
return false;
```

A list containing only spaces or commas is treated as empty too. In each case, Infection continues the run. Valid names in the same list still take effect. Built-in names are recognised even if you've disabled those mutators; the annotation won't enable them.

The same warning behaviour applies if a future release removes or renames a mutator, so an old name won't stop CI with an annotation error. After a rename, the annotation needs the new name to keep excluding that mutator.

An escaped mutation can point to a missing test or code you no longer need, so it's worth understanding it before adding an exclusion. When an exclusion makes sense, a separate comment line leaves room to explain why without Infection reading the explanation as part of a mutator name:

```php
if ($names === []) {
    // Removing this early return only affects performance.
    // @infection-ignore ReturnRemoval
    return [];
}

sort($names);

return $names;
```

#### Nested annotations

An annotation on a class applies to all its methods. On a method, it covers the signature and body; on a statement, it covers the statement and its expressions. An annotation inside that code adds to the outer exclusions:

```php
// ArrayItemRemoval is excluded in both methods.
// TrueValue remains available throughout the class.
// @infection-ignore ArrayItemRemoval
class Example
{
    public function values(): array
    {
        // FalseValue is excluded only for this assignment.
        // This adds an exclusion; it can't re-enable ArrayItemRemoval.
        // @infection-ignore FalseValue
        $defaults = [false, true];

        // FalseValue can still change false to true here.
        return [false, true];
    }

    public function otherValues(): array
    {
        // FalseValue can still change false to true here too.
        return [false, true];
    }
}
```

#### Choosing where to annotate

An annotation affects the code it belongs to and everything inside it, but not the surrounding code. This matters for mutators such as `ArrayItemRemoval`, which targets an entire array. An annotation on one array item won't prevent its removal; an annotation on the containing return statement will:

```php
class Example
{
    public function itemAnnotation(): array
    {
        return [
            // @infection-ignore ArrayItemRemoval
            false,
        ]; // ArrayItemRemoval can still produce [].
    }

    public function statementAnnotation(): array
    {
        // @infection-ignore ArrayItemRemoval
        return [false]; // ArrayItemRemoval is excluded here.
    }
}
```

Comment placement matters too. An annotation above a statement applies to that statement, while an annotation at the end of a statement can attach to the next one instead:

```php
class Example
{
    public function values(): array
    {
        // FalseValue is excluded for $first.
        // @infection-ignore FalseValue
        $first = false;

        $second = false; // @infection-ignore FalseValue
        $third = false; // The trailing annotation applies here, not to $second.

        return [$first, $second, $third]; // @infection-ignore ArrayItemRemoval
    }
}
```

The annotation after the final `return` doesn't exclude `ArrayItemRemoval`: there's no following statement for it to affect. An annotation on its own line above the `return` would apply to the returned array.

As with [`@infection-ignore-all`](#infection-ignore-all-support), Infection doesn't generate the mutations you exclude. They don't count towards MSI or appear in the `Ignored` count, which is used for mutations excluded by source-code regular expressions.

### `@infection-ignore-all` support

Use `@infection-ignore-all` to exclude all mutations from a class, method, or statement and everything inside it.

To exclude only named mutators, use [`@infection-ignore`](#infection-ignore-support).

Infection will not mutate the following class, even if tests cover some of its lines.

```php
/**
 * @infection-ignore-all
 */
class Calculator
{
    public function add(float $a, float $b): float
    {
        return $a + $b;
    }
}
```
 
In this example, Infection skips `generate()` and mutates `getDependencies()` as usual.
 
```php
class ProductFixture
{
    /**
     * @infection-ignore-all
     */
    public function generate(): void
    {
        // generate logic
    }
    
    public function getDependencies(): array
    {
        return [CategoryFixture::class];
    }
}
```

Similarly, this annotation excludes all mutations within the loop:

```php
// @infection-ignore-all
foreach ($foo as $bar) {
    // 
}
```

## Exposed environment variables

Infection exposes a couple of environment variables:

* `INFECTION=1` this can be used in test environment to check whether the tests are executed from Infection or not.
* `TEST_TOKEN=<int>` for each process that Infection creates for running tests for particular Mutant, it adds `TEST_TOKEN=<int>` environment variable to be used for setting up connections to different databases. Read more [here](/guide/how-to.html#How-to-run-Infection-for-functional-tests).
