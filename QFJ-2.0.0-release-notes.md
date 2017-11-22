# General
You need at least Java 8 to run QuickFIX/J. <br>
Usage of the Java 8 Date/Time API was a breaking API change, so it was decided to make this a 2.0.0 release (instead of 1.7.0).

# UtcTimestamp resolution
QuickFIX/J now can accept (up to picoseconds) and process (up to nanoseconds) UtcTimestamp fields with higher precision. <br>
See http://www.quickfixj.org/jira/browse/QFJ-873 <br>
* **instead of java.util.Date we will now use java.time.LocalDate/Time classes**, this means your code probably needs adaptations (unless you are treating each field as String)
* added config TimeStampPrecision (used for (Orig)SendingTime)which can take a value of SECONDS, MILLIS, MICROS or NANOS.
* added new fields UtcTimeField and UtcDateField

# Contributors

Many thanks to all the people who have also contributed to this release (hopefully not missing someone, in alphabetical order): <br>

https://github.com/aferrandi <br>
https://github.com/alexwibowo <br>
https://github.com/Arthurm1 <br>
https://github.com/chrjohn <br>
https://github.com/guidomedina <br>
https://github.com/jonfreedman <br>
https://github.com/philipwhiuk <br>
https://github.com/ruediste <br>
https://github.com/traggatt <br>
https://github.com/upchuck <br>
https://github.com/welloncn <br>

# included pull requests / commits (which are not already JIRA issues)

https://github.com/quickfix-j/quickfixj/pull/121 <br>
https://github.com/quickfix-j/quickfixj/pull/126 <br>
https://github.com/quickfix-j/quickfixj/pull/127 <br>
https://github.com/quickfix-j/quickfixj/pull/130 <br>
https://github.com/quickfix-j/quickfixj/pull/132 <br>
https://github.com/quickfix-j/quickfixj/pull/133 <br>
https://github.com/quickfix-j/quickfixj/pull/134 <br>
https://github.com/quickfix-j/quickfixj/pull/135 <br>
https://github.com/quickfix-j/quickfixj/pull/136 <br>
https://github.com/quickfix-j/quickfixj/pull/137 <br>
https://github.com/quickfix-j/quickfixj/pull/138 <br>
https://github.com/quickfix-j/quickfixj/pull/141 <br>
https://github.com/quickfix-j/quickfixj/pull/142 <br>
https://github.com/quickfix-j/quickfixj/pull/143 <br>
https://github.com/quickfix-j/quickfixj/pull/144 <br>
https://github.com/quickfix-j/quickfixj/pull/145 <br>
https://github.com/quickfix-j/quickfixj/pull/147 <br>
https://github.com/quickfix-j/quickfixj/pull/153 <br>


# JIRA issues
        
<h2>        Bug
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-902'>QFJ-902</a>] -         Logon rejected even though within session time (java.io.IOException: Stream Closed)
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-933'>QFJ-933</a>] -         FieldNotFound when Logon without HeartBtInt is received - message is ignored
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-934'>QFJ-934</a>] -         Message with nested repeating group and missing delimiter tag is silently ignored
</li>
</ul>
        
<h2>        New Feature
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-873'>QFJ-873</a>] -         Support processing higher resolution timestamps
</li>
</ul>
            
<h2>        Improvement
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-906'>QFJ-906</a>] -         Compile QFJ 1.6.x against JDK7 and QFJ 1.7.x against JDK8
</li>
</ul>
