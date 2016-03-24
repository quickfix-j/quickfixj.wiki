# Points of interest
Mainly bug fix release.
MINA library has been updated to 2.0.13 due to some critical bugs.

# included pull requests (which are not already JIRA issues)

[remove duplicate code](https://github.com/quickfix-j/quickfixj/pull/58)  
[Mina-core to 2.0.13](https://github.com/quickfix-j/quickfixj/pull/62)  
[Small Changes: Static compiled pattern, un-sync time and slf4j update](https://github.com/quickfix-j/quickfixj/pull/63)  
[Extracted variable, bump slf4j and plugins versions](https://github.com/quickfix-j/quickfixj/pull/64)



# JIRA issues

<h2>        Bug
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-656'>QFJ-656</a>] -         allowUnknownMsgFields has no effect if the field is not defined in the dictionary
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-724'>QFJ-724</a>] -         quickfix.field.NoLegSecurityAltID extends quickfix.StringField instead of quickfix.IntField
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-730'>QFJ-730</a>] -         Wrong SeqNum in the last Sequence Reset message after a Resend Request
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-838'>QFJ-838</a>] -         Tests on jdk 1.7 failed
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-849'>QFJ-849</a>] -         SocketInitiator does not stop properly
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-854'>QFJ-854</a>] -         Race discovered in SingleThreadedEventHandlingStrategyTest
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-855'>QFJ-855</a>] -         Change packaging strategy for quickfixj-messages-fix[40|41|42|43|44|50|50sp1|50sp2|t11] modules to prevent VerifyError
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-866'>QFJ-866</a>] -         Initiator session timer with SSL enabled
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-868'>QFJ-868</a>] -         IoSessionInitiator can&#39;t reconnect the disconnected session
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-879'>QFJ-879</a>] -         SystemTime currentTimeMillis is synchronized
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-881'>QFJ-881</a>] -         FieldType.MultipleValueString are not created from FIX5+ xml files
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-882'>QFJ-882</a>] -         FIX50.xml / LegSecAltIDGrp incorrect
</li>
</ul>
                    
<h2>        Improvement
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-822'>QFJ-822</a>] -         DNS change prevents reconnection
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-846'>QFJ-846</a>] -         Upload release to Maven or Sonatype central
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-871'>QFJ-871</a>] -         Print address for unsuccessful connection attempts
</li>
</ul>
