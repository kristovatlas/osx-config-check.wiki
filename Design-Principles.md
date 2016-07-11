This document outlines some goals for this project that should be adhered to (or amended) with proposed changes.

1. The tool should be easy for all OS X users to run.
  * The execution environment must be packaged with the operating system (currently: Python).
  * Users should not be required to import new libraries in order to use the tool.
2. Security configurations should not cripple commonly used functionality without offering alternatives, unless commonly exploited in the wild.
  * For example, disabling Bluetooth is a positive change to security, but not currently disabled by default due to common use and rarity of exploitation.