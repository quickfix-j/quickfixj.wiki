#  **Release date to be defined!**

# General
You need at least Java 8 to run QuickFIX/J.

# UtcTimestamp resolution
QuickFIX/J now can accept (up to picoseconds) and process (up to nanoseconds) UtcTimestamp fields with higher precision. <br>
See http://www.quickfixj.org/jira/browse/QFJ-873 <br>
* **instead of java.util.Date we will now use java.time.LocalDate/Time classes**, this means your code probably needs adaptations (unless you are treating each field as String)
* added config TimeStampPrecision (used for (Orig)SendingTime)which can take a value of SECONDS, MILLIS, MICROS or NANOS.
* added new fields UtcTimeField and UtcDateField
