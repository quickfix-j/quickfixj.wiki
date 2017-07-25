# Points of interest

**You need at least Java 7 to run QuickFIX/J.**

 * Bug fix release with some improvements.
 * Now can accept UtcTimestamp fields with higher precision (up to picoseconds).<br>
      However, internally still milliseconds will be used. See [<a href='http://www.quickfixj.org/jira/browse/QFJ-921'>QFJ-921</a>] <br>
      For complete support of higher resolution timestamps QFJ 1.7.0 has to be used (release date TBD).


# Contributors

Many thanks to all the people who have also contributed to this release (hopefully not missing someone, in alphabetical order): <br>

https://github.com/alphafoobar <br>
https://github.com/Arthurm1 <br>
https://github.com/boxhead201 <br>
https://github.com/brobits <br>
https://github.com/chrjohn <br>
https://github.com/damianfanaro <br>
https://github.com/guidomedina <br>
https://github.com/jimbogithub <br>
https://github.com/jonfreedman <br>
https://github.com/KKostya <br>
https://github.com/knutae <br>
https://github.com/leonchen83 <br>
https://github.com/soliad <br>


# included pull requests / commits (which are not already JIRA issues)

https://github.com/quickfix-j/quickfixj/pull/92 - QFJ-285 Proxy support fixes<br>
https://github.com/quickfix-j/quickfixj/pull/93 - removed '(optional)' qualifier for TargetCompID from configuration docs<br>
https://github.com/quickfix-j/quickfixj/pull/94 - Allow a custom SessionSchedule<br>
https://github.com/quickfix-j/quickfixj/pull/97 - optimize DoubleConverter<br>
https://github.com/quickfix-j/quickfixj/pull/99 - Update slf4j-api to 1.7.22 and maven-compiler to 3.6.1<br>
https://github.com/quickfix-j/quickfixj/pull/100 - Whitespace removed from field number=276 (QuoteCondition)<br>
https://github.com/quickfix-j/quickfixj/pull/115 - Treating CumQty as a double value in Banzai<br>
https://github.com/quickfix-j/quickfixj/pull/120 - Fix for race condition when receiving logon response before logon request has been processed by MessageStore<br>
https://github.com/quickfix-j/quickfixj/pull/122 - Support data dictionaries with verbose descriptions<br>
https://github.com/quickfix-j/quickfixj/pull/123 - some very minor refactorings<br>
https://github.com/quickfix-j/quickfixj/pull/125 - deprecated block() methods in SocketAcceptor and SocketInitiator<br>
https://github.com/quickfix-j/quickfixj/pull/129 - added some missing cases to Ordermatch application, prevent NPE<br>

# JIRA issues

<h2>        Bug
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-169'>QFJ-169</a>] -         Message parsing fails on messages with invalid fields in repeating groups with non-obvious errors
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-677'>QFJ-677</a>] -         The fix for QFJ-318 was reverted (inadvertently?) in r928
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-791'>QFJ-791</a>] -         An unexpected field in a repeating group makes QuickFIX/J fail to detect the number of repeating groups correctly
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-792'>QFJ-792</a>] -         Wrong order of fields in a repeating group makes the group ignored
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-885'>QFJ-885</a>] -         SocketInitiator::stop() can&#39;t send out the logout message
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-917'>QFJ-917</a>] -         Race condition between SocketAcceptorIoProcessor &amp; QFJ Message Processor
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-923'>QFJ-923</a>] -         FileStore is leaking file handles
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-926'>QFJ-926</a>] -         Session reset happens after logon
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-929'>QFJ-929</a>] -         FieldException on Logon message is handled incorrectly
</li>
</ul>
        
<h2>        New Feature
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-912'>QFJ-912</a>] -         Support use of externally supplied ThreadPools
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-921'>QFJ-921</a>] -         Support receiving higher resolution timestamps
</li>
</ul>
            
<h2>        Improvement
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-770'>QFJ-770</a>] -         Message fromString don&#39;t report about REPEATING_GROUP_FIELDS_OUT_OF_ORDER
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-914'>QFJ-914</a>] -         Generate and package javadoc for release build
</li>
</ul>
