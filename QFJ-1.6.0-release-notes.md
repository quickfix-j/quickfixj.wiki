# Points of interest
With [<a href='http://www.quickfixj.org/jira/browse/QFJ-781'>QFJ-781</a>] the code generation for FIX5.0 SP1/2 has been introduced, leading to two additional JAR files which are several megabytes in size. This means that putting the quickfixj-all or quickfixj-messages-all JAR file into your classpath will most likely lead to PermGen errors when using the default PermGen size (at least when not using JRE8 which has Metaspace instead of PermGen). To circumvent this you should
* either specify a higher PermGen size with the -XX:MaxPermSize JVM parameter
* or only put the needed message JARs into the classpath (e.g. if your application only uses FIX4.4 then quickfixj-messages-fix44 will suffice (of course along with quickfixj-core and needed third-party libraries like MINA and slf4j or log4j))


# Complete list of issues
   
<h2>        Bug
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-282'>QFJ-282</a>] -         FIXMessageEncoder#encode() may throws java.nio.BufferOverflowException if message contains Chinese characters
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-378'>QFJ-378</a>] -         SessionSchedule incorrectly handles Daylight Savings timezone change
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-448'>QFJ-448</a>] -         Skipped heartbeats
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-518'>QFJ-518</a>] -         Incomplete addressing on BusinessMessageReject when using a FIX routing network
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-557'>QFJ-557</a>] -         Session.generateReject methods may incorrectly increment nextTargetMsgSeqNum in some scenarios
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-626'>QFJ-626</a>] -         ResendRequest (silently) aborted when one of the message to resend was (sent and) stored with a bad checksum
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-631'>QFJ-631</a>] -         Wrong checksum calculation in &quot;quickfix.Field.getTotal()&quot;
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-638'>QFJ-638</a>] -         SocketSynchronousWrites=Y Hangs Threads on Session responderSync
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-658'>QFJ-658</a>] -         Sequence numbers not checked for incoming ResendRequest
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-673'>QFJ-673</a>] -         QFJ sequence problem following inbound SequenceReset - a previously received ResendRequest not &quot;queued&quot;? 
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-724'>QFJ-724</a>] -         quickfix.field.NoLegSecurityAltID extends quickfix.StringField instead of quickfix.IntField
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-727'>QFJ-727</a>] -         build failure due to invalid character in source files
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-728'>QFJ-728</a>] -         SessionState is leaking memory when dealing with resends and sequence numbers are skipped due to a SequenceReset
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-735'>QFJ-735</a>] -         in quickfixj-v1.5.3, I cannot find &#39;Order Mass Action Request&#39; with MsgType=&quot;CA&quot; 
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-738'>QFJ-738</a>] -         Deadlock on disconnect
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-742'>QFJ-742</a>] -         If the first field of a type is a group - it will not build the group
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-744'>QFJ-744</a>] -         FIX44.xml is missing fields 201 and 315 (PutOrCall and UnderlyingPutOrCall)
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-750'>QFJ-750</a>] -         Receiving Logout with too high or too low sequence causes messages to be lost
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-751'>QFJ-751</a>] -         Incorrect handling of SequenceReset-GapFill messages when using ResendRequestChunkSize &gt; 0
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-760'>QFJ-760</a>] -         NullPointerException in Message.parseGroup
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-763'>QFJ-763</a>] -         Wrong constant values in NoSides
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-767'>QFJ-767</a>] -         StartTime/EndTime should be optional when NonStopSession=Y
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-772'>QFJ-772</a>] -         NPE in DataDictionary::isTrailerField
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-775'>QFJ-775</a>] -         FileStore: exception thrown when more than one : is used in SessionID 
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-776'>QFJ-776</a>] -         QuickFix/J Initiator fails to process messages without TargetCompID tag
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-779'>QFJ-779</a>] -         Standardize line endings
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-786'>QFJ-786</a>] -         First three fields getting truncated when converting from string to message using Message constructor
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-788'>QFJ-788</a>] -         StackOverflowError still an issue when processing larger queues
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-790'>QFJ-790</a>] -         Logout message not propagated to the fromAdmin() callback
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-795'>QFJ-795</a>] -         &quot;MsgSeqNum too high&quot; should not be an error
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-800'>QFJ-800</a>] -         jar signing issue with quickfixj-all-1.5.3.jar
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-804'>QFJ-804</a>] -         Race condition between sessionClosed and processing logout message received 
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-812'>QFJ-812</a>] -         Non-Logon message received before Logon should result in disconnection
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-823'>QFJ-823</a>] -         Problem with concurrent access to UtcTimestampConverter#dateCache 
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-825'>QFJ-825</a>] -         Restart of SessionConnector might lead to creation of additional message processor threads
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-826'>QFJ-826</a>] -         Maven build is failing on test cases for quickfixj-core when compiling with JDK8
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-827'>QFJ-827</a>] -         quickfixj-core build failure when generating javadocs on JDK8
</li>
</ul>
    
<h2>        Improvement
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-382'>QFJ-382</a>] -         Foreign Language Support - Multibyte Characters - Chinese
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-597'>QFJ-597</a>] -         move to github
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-599'>QFJ-599</a>] -         make quickfixj artifacts into osgi bundles
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-664'>QFJ-664</a>] -         Upgrade MINA from 1.1.8 to 2.0.x
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-678'>QFJ-678</a>] -         EventHandlingStrategy BlockingQueues are unbounded
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-736'>QFJ-736</a>] -         performance improvement: Modify the code to use StringBuilder instead of StringBuffer in calculateString method of FieldMap
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-737'>QFJ-737</a>] -         Use current JDK for compilation of QuickFIX/J and discontinue JDK 1.4 compatibility
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-740'>QFJ-740</a>] -         Replace StringBuffer with StringBuilder
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-758'>QFJ-758</a>] -         Improve log output on incoming connection
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-761'>QFJ-761</a>] -         Remove conversion from Message to String in Session.nextQueued()
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-773'>QFJ-773</a>] -         &#39;MessageStore.reset()&#39; called extraneously outside session time window
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-777'>QFJ-777</a>] -         Determine session&#39;s IP address
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-783'>QFJ-783</a>] -         Update documentation and website to reflect new project setup
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-807'>QFJ-807</a>] -         On a NonStopSession there is no use to check the session time each second
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-808'>QFJ-808</a>] -         Prevent setting illegal double values to FIX messages in order to avoid checksum errors
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-809'>QFJ-809</a>] -         Provide sensible default for property FileStoreMaxCachedMsg
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-816'>QFJ-816</a>] -         Put milliseconds in OrigSendingTime if SendingTime has them
</li>
</ul>
    
<h2>        New Feature
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-38'>QFJ-38</a>] -         FIX Message support double-byte charset.
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-781'>QFJ-781</a>] -         Fix code generation for SP1/2 .
</li>
</ul>
    
<h2>        Other
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-799'>QFJ-799</a>] -         SessionTest : Assertion failure as a side effect of previous sessions not being closed 
</li>
</ul>
    
<h2>        Task
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-499'>QFJ-499</a>] -         Modify build system to use Maven
</li>
</ul>
