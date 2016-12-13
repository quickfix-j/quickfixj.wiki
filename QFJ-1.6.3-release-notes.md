# Points of interest

**You need at least Java 7 to run QuickFIX/J.**

* Bug fix release with some internal enhancements. Especially with regard to SSL and Proxy connections for Initiators.
* MINA library has been updated to 2.0.16 due to some critical bugs.

# Contributors

Many thanks to all the people who have also contributed to this release (hopefully not missing someone): <br>
[amichair](https://github.com/amichair) <br>
[guidomedina](https://github.com/guidomedina) <br>
[the-thing](https://github.com/the-thing) <br>
[RockManJoe64](https://github.com/RockManJoe64) <br>
[manureno](https://github.com/manureno) <br>
[soliad](https://github.com/soliad) <br>
Uwe Guenther <br>
Youyu Shao <br>
Mike Starkie <br>
James Olsen <br>
Scott Harrington <br>
Adam MacDonald <br>


# included pull requests / commits (which are not already JIRA issues)

[NoopMessageStore implementation](https://github.com/quickfix-j/quickfixj/pull/87) <br>
[Queues drain tweak](https://github.com/quickfix-j/quickfixj/pull/81) <br>

## Internal improvements / refactorings, e.g.:

[Refactored and cleaned up FIXMessageDecoder](https://github.com/quickfix-j/quickfixj/commit/a0aecea3cc15b281766eac08f2c658782e2f34ad) <br>
[FixMessageEncoder refactorings](https://github.com/quickfix-j/quickfixj/commit/3db4dc7fa7a360cf0f14ff7dabc13b55771073fa) <br>
[Optimized decoder pattern matching and eliminated unnecessary object allocations](https://github.com/quickfix-j/quickfixj/commit/64e0d41727e093656a42c8d595fff9eb465df8ea) <br>
... and some more


# JIRA issues

<h2>        Bug
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-868'>QFJ-868</a>] -         IoSessionInitiator can&#39;t reconnect the disconnected session
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-876'>QFJ-876</a>] -         Code Generator creates bad code for nested repeating groups
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-882'>QFJ-882</a>] -         FIX50.xml / LegSecAltIDGrp incorrect
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-884'>QFJ-884</a>] -         quickfixj-messages-fix44 is including quickfixj-messages-all
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-886'>QFJ-886</a>] -         FIX44.xml InstrumentLeg Inconsistently Defined
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-895'>QFJ-895</a>] -         Reconnecting initiator does not work under some circumstances
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-897'>QFJ-897</a>] -         AbstractSocketAcceptor does not stop its internal IoAcceptors correctly
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-903'>QFJ-903</a>] -         Infinite Loop on Malformed Message - Bad BodyLength (tag 9)
</li>
</ul>
        
<h2>        New Feature
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-833'>QFJ-833</a>] -         Add Slow Consumer Protection
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-853'>QFJ-853</a>] -         Add ability to modify the Proxool JDBC connection pool via session settings
</li>
</ul>
            
<h2>        Improvement
</h2>
<ul>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-285'>QFJ-285</a>] -         Proxy support for Initiator connections
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-821'>QFJ-821</a>] -         Quickfix/J Server should validate SSL client certificates
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-851'>QFJ-851</a>] -         Include proxool-cglib in the lib/ folder of the binary (.zip) distribution
</li>
<li>[<a href='http://www.quickfixj.org/jira/browse/QFJ-906'>QFJ-906</a>] -         Compile QFJ 1.6.x against JDK7 and QFJ 1.7.x against JDK8
</li>
</ul>
