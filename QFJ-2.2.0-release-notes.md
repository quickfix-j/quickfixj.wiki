# General
You need at least Java 8 to run QuickFIX/J. <br>

This release contains bug fixes and improvements. For example:
* fixed race condition on validation - https://github.com/quickfix-j/quickfixj/pull/241
* proxy authentication fix - https://github.com/quickfix-j/quickfixj/pull/296
* corrected check for ApplVerID - https://github.com/quickfix-j/quickfixj/pull/261
* corrected copying of custom fields in components - https://github.com/quickfix-j/quickfixj/pull/263
* optimized memory usage for DataDictionary - https://github.com/quickfix-j/quickfixj/pull/221
* removed unnecessary trailer and header allocation - https://github.com/quickfix-j/quickfixj/pull/229
* reconnection attempts will no longer affect other sessions - https://github.com/quickfix-j/quickfixj/pull/255
* TLS SNI support - https://github.com/quickfix-j/quickfixj/pull/277
* functional adapters for Application(Extended) - https://github.com/quickfix-j/quickfixj/pull/212
* messages are now persisted prior to sending - https://github.com/quickfix-j/quickfixj/pull/242


# Contributors

Many thanks to all the people who have contributed to this release (hopefully not missing someone, in alphabetical order): <br>

https://github.com/90301 <br>
https://github.com/AndreyNudko <br>
https://github.com/arthuroz <br>
https://github.com/chrjohn <br>
https://github.com/gemivnet <br>
https://github.com/jasition <br>
https://github.com/MAXbrainRUS <br>
https://github.com/nolag <br>
https://github.com/philipwhiuk <br>
https://github.com/prerak-proof <br>
https://github.com/simon-mebrahtu <br>
https://github.com/the-thing <br>
https://github.com/WojciechZankowski <br>
https://github.com/youurayy <br>
https://github.com/ZaitsevY <br>

# included pull requests / issues

https://github.com/quickfix-j/quickfixj/milestone/8?closed=1

# JIRA issues

(just for information, since all of the below issues have corresponding pull requests)

        
<h2>        Bug
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-636'>QFJ-636</a>] -         Custom fields in component blocks are not added to parent
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-741'>QFJ-741</a>] -         Missing value 99 for Tag 796 in FIX44.xml
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-811'>QFJ-811</a>] -         Tag 989 is hard coded wrongly in version 1.5.3
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-905'>QFJ-905</a>] -         MULTIPLECHARVALUE not handled in FieldType since FIX 5.0. version
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-971'>QFJ-971</a>] -         Intermittently we receive the &quot;Required Tag Missing&quot;  error for existing fields
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-976'>QFJ-976</a>] -         GarbledMessage without MsgType
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-980'>QFJ-980</a>] -         NPE during message parsing if repeating group&#39;s first tag is undefined
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-983'>QFJ-983</a>] -         SLF4JLog is suffixing category with session ID instead of prefixing it.
</li>
</ul>
                    
<h2>        Improvement
</h2>
<ul>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-177'>QFJ-177</a>] -         Provide support classes for inserting authentication information in logon messages
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-375'>QFJ-375</a>] -         Could you please make the 2.4 heartbeat timeout configurable?
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-722'>QFJ-722</a>] -         Unnecessary Trailer and Header object allocation for every Message instance
</li>
<li>[<a href='https://www.quickfixj.org/jira/browse/QFJ-973'>QFJ-973</a>] -         Provide configuration to turn off checksum validation
</li>
</ul>
