## Which testing tools does CCS work with?

Code Coverage Summary is designed for use with any test framework that outputs coverage in Cobertura XML format. It has been tested with:

- [Coverlet](https://github.com/coverlet-coverage/coverlet)
- [gcovr](https://github.com/gcovr/gcovr)
- [simplecov](https://github.com/simplecov-ruby/simplecov) (see [compatibility guide](https://github.com/irongut/CodeCoverageSummary/wiki/Simplecov-Compatibility))
- [simplecov-cobertura](https://github.com/dashingrocket/simplecov-cobertura) (see [compatibility guide](https://github.com/irongut/CodeCoverageSummary/wiki/Simplecov-Compatibility))
- [MATLAB](https://uk.mathworks.com/help/matlab/ref/matlab.unittest.plugins.codecoverageplugin-class.html) (see [compatibility guide](https://github.com/irongut/CodeCoverageSummary/wiki/MATLAB-Compatibility))

Other frameworks that output test coverage in Cobertura format should work including:

- [coverage.py](https://coverage.readthedocs.io/en/latest/cmd.html#xml-reporting)
- [Istanbul](https://istanbul.js.org/docs/advanced/alternative-reporters/#cobertura)
- [Jest](https://jestjs.io/)
- [Maven](https://www.mojohaus.org/cobertura-maven-plugin/)

If CCS doesn't work with your tooling please [open an issue](https://github.com/irongut/CodeCoverageSummary/issues/new) to discuss the problem.


## Where is the coverage file?

Some tools, such as Coverlet, create the coverage file in a randomly named directory so you need to:

- use a glob pattern to match the filename, like `coverage/**/coverage.cobertura.xml`
- or, copy it to a predictable path before running the Action


## Is this Action only for Linux?

Unfortunately as a Docker based Action, Code Coverage Summary will only work on a Linux runner. This is a GitHub Actions limitation, see [Types of Action](https://docs.github.com/en/actions/creating-actions/about-custom-actions#types-of-actions).

If you need to build your code with a Windows or MacOS runner, a possible workaround would be to upload the coverage file from the build job as an artifact and use a separate job with a Linux runner to generate the summary.
