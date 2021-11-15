# Frequently Asked Questions

## Which testing tools does CCS work with?

Code Coverage Summary is designed for use with [Coverlet](https://github.com/coverlet-coverage/coverlet) and [gcovr](https://github.com/gcovr/gcovr) but it should work with any test framework that outputs coverage in Cobertura format including:

- [Coverlet](https://github.com/coverlet-coverage/coverlet)
- [gcovr](https://github.com/gcovr/gcovr)
- [coverage.py](https://coverage.readthedocs.io/en/latest/cmd.html#xml-reporting)
- [Istanbul](https://istanbul.js.org/docs/advanced/alternative-reporters/#cobertura)
- [Maven](https://www.mojohaus.org/cobertura-maven-plugin/)
- [simplecov](https://github.com/colszowka/simplecov/blob/master/doc/alternate-formatters.md#simplecov-cobertura)

## Is this Action only for Linux?

Unfortunately as a Docker based Action, Code Coverage Summary will only work on a Linux runner. This is a GitHub Actions limitation, see [Types of Action](https://docs.github.com/en/actions/creating-actions/about-custom-actions#types-of-actions).

If you need to build your code with a Windows or MacOS runner, a possible workaround would be to upload the coverage file from the build job as an artifact and use a separate job with a Linux runner to generate the summary.
