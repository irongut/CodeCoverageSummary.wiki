CCS v1.2.0 and earlier fail with [simplecov](https://github.com/simplecov-ruby/simplecov) & [simplecov-cobertura](https://github.com/dashingrocket/simplecov-cobertura) on default settings because branch metrics are not reported.

Future versions should work with default settings.


## Workaround

- Enable Branch coverage.
- Primary Coverage should be set to `line` (the default).

See [simplecov docs](https://github.com/simplecov-ruby/simplecov#branch-coverage-ruby--25).
