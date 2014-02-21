homeshick comes with testsuites which ensure that the tool runs to spec
after a feature was added or a refactor performed.
It uses shUnit2 to run these suites and determine the outcome of the tests.

The main entrypoint is the `run` script in the `test/` folder.
It can be started without any arguments, which causes it to run all testsuites.
You may also pass the names of the specific testsuites you want to run (for specifics run `test/run --help`).

All testsuites can be found in the `test/suites/` folder.

*Note: You can run the testsuite with no setup at all - shUnit2 can be downloaded automatically by the script.*

## Fixtures ##
To run the tests in a stable manner, [fixtures](http://en.wikipedia.org/wiki/Test_fixture#Software)
are needed. The script to create those is located in the `/test/repo_fixtures.sh` script.

## Interactive testing ##
When developing for homeshick some form of manual testing is often needed to quickly confirm that
a feature behaves in a specific way. The `test/interactive` script can be run to drop in to
a shell where `$HOME` is set to `test/home`.
homeshick will automatically be symlinked to point at the version in your git working copy,
so that any changes can be tested quickly.

To drop into a preconfigured homefolder where the `homeshick` function is defined and various
dotfiles exist, the `--setup-script [SCRIPT]` option can be used.
It will automatically be executed everytime the script is called.
When not specified, the option will default to `test/setup.sh` (that specific path is also ignored in git).
If the setup-script does not exist, no error is thrown.

## GNU coreutils on OSX ##
The [GNU core utilities](http://www.gnu.org/software/coreutils/) can be installed
via homebrew on OSX and also configured to override the built-in OSX utilities by modifying the `$PATH`.
The `run` and `interactive` scripts automatically remove that override from `$PATH` if it is detected,
in order to test homeshick with the built-in OSX utilities.

If you want to run the tests using the GNU coreutils you can enable the  `--keep-path` switch,
the script will not remove anything from `$PATH` in that case.

## Dependencies ##

To run tests on homeshick, only shUnit2 is required.
The `run` script will automatically prompt you to download it or set the path via `$SHUNIT2`.
Additionally [expect](http://expect.sourceforge.net/) can be installed to test the interactive
prompts (these tests will be skipped if `expect` cannot be found).
