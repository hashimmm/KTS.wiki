## Testing #

Tests are written using the [`lettuce`](http://lettuce.it/) BDD testing framework.

Run `lettuce` in the project root to run tests.

**Note: Test currently require 2 valid Kaltura definitions (they can be the same)
 for Kaltura ids 1 and 2. Make sure adding arbitrary media to these is not undesirable.**

Tests will be refactored to be more flexible regarding Kaltura definitions.
Switching to use the [`behave`](http://pythonhosted.org/behave/) framework instead
 is being considered.
