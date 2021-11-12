# General
You need at least Java 8 to run QuickFIX/J. <br>

This is a bug fix release. It contains a fix for an issue which could lead to an infinite loop and/or out-of-memory condition on reception of a malformed message, hence rendering the application unusable. **All QFJ versions below 2.2.1 and 2.3.1 are affected by this bug.**

Please upgrade to this version especially when your application can be publicly accessed.

# Contributors

Thanks to [@amarchanka](https://github.com/amarchanka) and [@akrus](https://github.com/akrus) for highlighting the issue.

# included pull requests / issues

https://github.com/quickfix-j/quickfixj/milestone/13?closed=1

