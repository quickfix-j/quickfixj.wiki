Just wanted to keep this here for further reference.

With [#39](https://github.com/quickfix-j/quickfixj/pull/39) and [#42](https://github.com/quickfix-j/quickfixj/pull/42) there were some changes done to have less GC happen and to improve the general Message.toString() performance.

Here are the files used:

[JMH benchmark](files/MyBenchmark.java)