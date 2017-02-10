Totally disorganized but at least we will have it down:
#Adding Custom Type
3 steps to add a custom type
First add to build.gradle
https://github.com/apollographql/apollo-android/blob/master/apollo-gradle-plugin/src/test/testProject/android/buildScriptFixtures/pojo.gradle#L47

Next create a CustomTypeAdapter
https://github.com/apollographql/apollo-android/blob/master/apollo-converter/src/test/java/com/apollographql/android/converter/IntegrationTest.java#L56

 
finally register your adapter
https://github.com/apollographql/apollo-android/blob/master/apollo-converter/src/test/java/com/apollographql/android/converter/IntegrationTest.java#L79


 