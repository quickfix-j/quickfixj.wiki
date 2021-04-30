# General
You need at least Java 8 to run QuickFIX/J. <br>

This release contains bug fixes and improvements. For example:

 - corrected Xerces dtd/schema backward compatibility - https://github.com/quickfix-j/quickfixj/pull/307
 - corrected JMX MBeans attributes - https://github.com/quickfix-j/quickfixj/pull/305
 - prevent Logon to disabled Acceptor session (**also see paragraph below**) - https://github.com/quickfix-j/quickfixj/pull/360
 - wait for Logout response or timeout at end of session - https://github.com/quickfix-j/quickfixj/pull/312
 - get notified of resend events via `SessionStateListener` - https://github.com/quickfix-j/quickfixj/pull/315
 - get notified of connection exceptions via `SessionStateListener` - https://github.com/quickfix-j/quickfixj/pull/368
 - provide methods to get service pack and extension pack from `DataDictionary` - https://github.com/quickfix-j/quickfixj/pull/383

# prevent Logon on disabled Acceptor session ([#360](https://github.com/quickfix-j/quickfixj/pull/360))

There was a long-standing bug which re-enabled an Acceptor session that formerly had been disabled via `Session.logout()` or `Session.setEnabled(false)` respectively. As of now the Session will stay disabled which means that incoming Logons will be rejected until `Session.logon()` will be called.

If you want to stick to the old behaviour then please call `Session.generateLogout()` which will leave the session enabled.

# Contributors

Many thanks to all the people who have contributed to this release (hopefully not missing someone, in alphabetical order): <br>


https://github.com/chrjohn <br>
https://github.com/drekbour <br>
https://github.com/felipewind <br>
https://github.com/janusz-j <br>
https://github.com/jimbogithub <br>
https://github.com/lschin <br>
https://github.com/sheinbergon <br>
https://github.com/simenflatby <br>
https://github.com/the-thing <br>


# included pull requests / issues

https://github.com/quickfix-j/quickfixj/milestone/11?closed=1

# JIRA issues

(just for information, since all of the below issues have corresponding pull requests)

<h2>        Bug
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-456'>QFJ-456</a>] -         NetworkingOptions should be applied before the socket is connected
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-979'>QFJ-979</a>] -         Oracle schema definitions missing from the latest releases
</li>
</ul>
