Just wanted to keep this here for further reference.

With [#39](https://github.com/quickfix-j/quickfixj/pull/39) and [#42](https://github.com/quickfix-j/quickfixj/pull/42) there were some changes done to have less GC happen and to improve the general Message.toString() performance.

Here are the files used. Just package them into a new JMH benchmark project and then use
* mvn clean install
* java -jar target/benchmarks.jar -prof gc

[JMH benchmark](files/MyBenchmark.java) <br>
[Message.java](files/Message.java) - the improved method is called toString2() <br>
[FieldMap.java](files/FieldMap.java) <br>
[NumbersCache.java](files/NumbersCache.java) <br>
