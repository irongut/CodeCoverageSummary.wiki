Code Coverage Summary v1.3.0 is compatible with [simplecov](https://github.com/simplecov-ruby/simplecov) & [simplecov-cobertura](https://github.com/dashingrocket/simplecov-cobertura) using their default settings but branch metrics will be zero. It is recommended to either:

- disable branch metrics in CCS using the [hide_branch_rate](https://github.com/irongut/CodeCoverageSummary#hide_branch_rate) option
- or, enable branch coverage in simplecov / simplecov-cobertura

See [simplecov docs](https://github.com/simplecov-ruby/simplecov#branch-coverage-ruby--25) for details.


## Earlier Versions

CCS v1.2.0 and earlier fail with simplecov & simplecov-cobertura using their default settings because branch metrics are not reported.


### Workaround

- Enable Branch coverage.
- Primary Coverage should be set to `line` (the default).

See [simplecov docs](https://github.com/simplecov-ruby/simplecov#branch-coverage-ruby--25) for details.
