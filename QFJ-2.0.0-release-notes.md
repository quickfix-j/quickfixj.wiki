# General
You need at least Java 8 to run QuickFIX/J. <br>
Usage of the Java 8 Date/Time API was a breaking API change, so it was decided to make this a 2.0.0 release (instead of 1.7.0).

# UtcTimestamp resolution
QuickFIX/J now can accept (up to picoseconds) and process (up to nanoseconds) UtcTimestamp fields with higher precision. <br>
See http://www.quickfixj.org/jira/browse/QFJ-873 <br>
* **Instead of java.util.Date we will now use java.time.LocalDate/Time classes.** This means your code probably needs adaptations (unless you are treating each field as String). Example code:<br>
`// convert existing date to LocalDateTime`<br>
`LocalDateTime dateTime = LocalDateTime.ofInstant(date.toInstant(), ZoneId.of("UTC"));`<br>
`message.setUtcTimeStamp(field, dateTime, UtcTimestampPrecision.MILLIS);`<br>
`// set current date/time`<br>
`message.setUtcTimeStamp(field, LocalDateTime.now(ZoneId.of("UTC")), UtcTimestampPrecision.MILLIS);`<br>
* added config TimeStampPrecision (used for (Orig)SendingTime) which can take a value of SECONDS, MILLIS, MICROS or NANOS. Default is MILLIS.
* added new fields UtcTimeField and UtcDateField

# other improvements
* There are many bug fixes included.
* Plus it is now possible to define a SessionSchedule for a set of weekdays.
* Reject and Logout messages have been improved and unified with regard to the rejection text and reason. The log message "Tried to send a reject while not logged on" should not happen anymore and a Logout message should be sent instead.
* Removal of deprecated methods.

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

https://github.com/quickfix-j/quickfixj/pull/121 - Travis CI<br>
https://github.com/quickfix-j/quickfixj/pull/126 - Re-enabled acceptor sessions in finally block<br>
https://github.com/quickfix-j/quickfixj/pull/127 - IntelliJ inspections corrected and some dependencies updated<br>
https://github.com/quickfix-j/quickfixj/pull/130 - Fix for dropped logout message issue<br>
https://github.com/quickfix-j/quickfixj/pull/132 - added create_all SQL script<br>
https://github.com/quickfix-j/quickfixj/pull/133 - Weekday Session Schedule<br>
https://github.com/quickfix-j/quickfixj/pull/134 - Integrated changes from #133 into DefaultSessionSchedule <br>
https://github.com/quickfix-j/quickfixj/pull/135 - Use helper function to extract epochMillis <br>
https://github.com/quickfix-j/quickfixj/pull/136 - fix javadoc generation for release <br>
https://github.com/quickfix-j/quickfixj/pull/137 - changed version to 2.0.0-SNAPSHOT due to breaking API change (QFJ-873) <br>
https://github.com/quickfix-j/quickfixj/pull/138 - Dependencies and plugins updated to latest<br>
https://github.com/quickfix-j/quickfixj/pull/141 - additions to QFJ-933 around Exception handling <br>
https://github.com/quickfix-j/quickfixj/pull/142 - Improve rejection messages <br>
https://github.com/quickfix-j/quickfixj/pull/143 - minor logging changes in Session <br>
https://github.com/quickfix-j/quickfixj/pull/144 - Removed deprecated methods <br>
https://github.com/quickfix-j/quickfixj/pull/145 - Changed logging to use formatting anchor {} where applicable <br>
https://github.com/quickfix-j/quickfixj/pull/147 - Better error messages in dictionary generator <br>
https://github.com/quickfix-j/quickfixj/pull/153 - Various fixes in install.html <br>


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
