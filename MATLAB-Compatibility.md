Code Coverage Summary v1.3.0 is compatible with [MATLAB's code coverage plugin](https://uk.mathworks.com/help/matlab/ref/matlab.unittest.plugins.codecoverageplugin-class.html) when it is set to [output Cobertura XML Format](https://uk.mathworks.com/help/matlab/ref/matlab.unittest.plugins.codecoverageplugin-class.html#mw_2e79c48c-5bb3-40c6-8fb2-d2efd3ce6b72).

Earlier versions of CCS are not compatible.

MATLAB's code coverage plugin does not output branch or complexity metrics so it is recommended to disable them in CCS output by using the [hide_branch_rate](https://github.com/irongut/CodeCoverageSummary#hide_branch_rate) and [hide_complexity](https://github.com/irongut/CodeCoverageSummary#hide_complexity) options. If you don't disable them these values will show as `NaN`.
