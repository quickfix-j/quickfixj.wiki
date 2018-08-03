# General
You need at least Java 8 to run QuickFIX/J. <br>

# improvements
* allocation/performance optimizations (https://github.com/charlesbr1)
* improvements when queuing high number of incoming messages - watermark-based queue (https://github.com/mrbald)
* support for FIX5.0SP1/2 in DefaultMessageFactory (https://github.com/ckolek)
* added getOptionalString() and getOptionalDecimal() to FieldMap (https://github.com/egoebelbecker, https://github.com/MartyIX)
* dynamic initiator sessions (https://github.com/andyflury)
* garbled messages can now be rejected instead of ignored (https://github.com/chrjohn)
* additional bug fixes/improvements

# Contributors

Many thanks to all the people who have also contributed to this release (hopefully not missing someone, in alphabetical order): <br>

https://github.com/andyflury <br>
https://github.com/bezpredel <br>
https://github.com/charlesbr1 <br>
https://github.com/chrjohn <br>
https://github.com/ckolek <br>
https://github.com/david-gibbs-ig <br>
https://github.com/egoebelbecker <br>
https://github.com/Ganet <br>
https://github.com/jasonps01 <br>
https://github.com/jonfreedman <br>
https://github.com/MartyIX <br>
https://github.com/mmitya <br>
https://github.com/mrbald <br>
https://github.com/pbyrne413 <br>
https://github.com/philipwhiuk <br>
https://github.com/the-thing <br>
https://github.com/tom-smalls <br>

# included pull requests

https://github.com/quickfix-j/quickfixj/milestone/7?closed=1

# JIRA issues

(just for information, since all of the below issues have corresponding pull requests)

<h2>        Bug
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-888'>QFJ-888</a>] -         DefaultMessageFactory does not support FIX5.0 SP1/2
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-942'>QFJ-942</a>] -         Connectors sometimes hanging in call to dispose() when stop() was called
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-943'>QFJ-943</a>] -         Blocking queue writes from the MINA event loop causing delayed sends, missing heartbeats, spurious disconnects
</li>
</ul>
        
<h2>        New Feature
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-950'>QFJ-950</a>] -         Provide configuration to have garbled messages rejected instead of ignoring them
</li>
</ul>