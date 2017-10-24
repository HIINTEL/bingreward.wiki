### Coverage commands for running unit testing
  My experience with branch coverage with unit tests is quite unpleasant.  "coverage combine" does not work without a workaround.  The code requires few iterations to combine.  Hence the below sequence with highlights

_1. Branch coverage can be generated with running pyc but report require source code_

_2. A workaround is need to generate branch report_

_3. Branch coverage can not be combined with line coverage._


``` bash
$ coverage run -p --branch test/rewardtest.py
$ coverage run -p --branch test/configtest.py
# workaround for branch issue arc issue
$ while ! coverage combine --debug=sys,trace; do echo "#"; done

coverage report --omit '/home/ubuntu/*/*/*/*,/usr/*,mpmain.py'
Name                         Stmts   Miss Branch BrPart  Cover
--------------------------------------------------------------
main.py                        166     61     50     12    63%
pkg/bingAuth.py                 82     59     20      0    25%
pkg/bingCommon.py               16      0      4      0   100%
pkg/bingDashboardParser.py     161      7     54     13    91%
pkg/bingFlyoutParser.py         63      0      6      2    97%
pkg/bingHistory.py              50      2     18      2    94%
pkg/bingRewards.py             291     73     88     14    75%
pkg/config.py                  337      7    121     15    95%
pkg/eventsProcessor.py          67      7     46     15    79%
pkg/helpers.py                  56      3     12      3    91%
test/configtest.py             431      0     22      1    99%
test/rewardtest.py              35      0      0      0   100%
--------------------------------------------------------------
TOTAL                         1755    219    441     77    85%


$ coverage report --omit '/home/ubuntu/*/*/*/*,/usr/*,mpmain.py'

Name                         Stmts   Miss Branch BrPart  Cover
--------------------------------------------------------------
main.py                        166     61     50     12    63%
pkg/bingAuth.py                 82     59     20      0    25%
pkg/bingCommon.py               16      0      4      0   100%
pkg/bingDashboardParser.py     161      7     54     13    91%
pkg/bingFlyoutParser.py         63      0      6      2    97%
pkg/bingHistory.py              50      2     18      2    94%
pkg/bingRewards.py             291     73     88     14    75%
pkg/config.py                  337      7    121     15    95%
pkg/eventsProcessor.py          67      7     46     15    79%
pkg/helpers.py                  56      3     12      3    91%
test/configtest.py             431      0     22      1    99%
test/rewardtest.py              35      0      0      0   100%
--------------------------------------------------------------
TOTAL                         1755    219    441     77    85%

As a result, this results in a report.  Currently coveralls.io website does not collect these data but having this data available seems helpful for developer to detect failures.  Also, more importantly, branch coverage can not be combined with line coverages without "--branch" so subsequent "coverage erase" is required.
