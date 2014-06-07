# Changes in PHPUnit

## PHPUnit 4.1.2

* New release of PHPUnit as PHP Archive (PHAR) with updated dependencies

## PHPUnit 4.1.1

* Added `--selfupdate` alias for `--self-update`
* Fixed the constructor argument for `SebastianBergmann\Version`
* Improved the fix for [#1133](https://github.com/sebastianbergmann/phpunit/issues/1133)

## PHPUnit 4.1.0

* The code to compare PHP values for equality (in `assertEquals()`, for instance) has been factored out into a [separate component](https://github.com/sebastianbergmann/comparator)
* [The mock object generator is now created lazily](https://github.com/sebastianbergmann/phpunit/pull/1165)

# Changes in PHPUnit_MockObject

* [Added `withConsecutive()` matcher](https://github.com/sebastianbergmann/phpunit-mock-objects/commit/8f0d753689a21f93be559c135439e8da2cbd42e4)