1. [Edit your 'build.gradle'](#edit-your-buildgradle)
2. [Create model classes for JSON](#create-model-classes-for-json)
3. [Compile your app module to generate mapper classes](#compile-your-app-module-to-generate-mapper-classes)
4. [Use mapper classes](#use-mapper-classes)

## Edit your 'build.gradle'

Add the [android-apt plugin](https://bitbucket.org/hvisser/android-apt) to your `buildscript`'s `dependencies` section:
```groovy
classpath 'com.neenbedankt.gradle.plugins:android-apt:1.6'
```

Apply the `android-apt` plugin:
```groovy
apply plugin: 'com.neenbedankt.android-apt'
```

Add annotation processors dependencies using the `apt` configuration:
```groovy
compile 'net.vvakame:jsonpullparser-core:1.6.+'
apt 'net.vvakame:jsonpullparser-apt:1.6.+'
```
If the following message is displayed:  
`android-apt plugin is incompatible with the Android Gradle plugin.  Please use 'annotationProcessor' configuration instead.`  
`Configuration 'compile' is obsolete and has been replaced with 'implementation' and 'api'.`
```groovy
implementation 'net.vvakame:jsonpullparser-core:1.6.+'
annotationProcessor 'net.vvakame:jsonpullparser-apt:1.6.+'
```

Click `Sync Project with Gradle Files` button:

![image](https://f.cloud.github.com/assets/500072/2461224/b647e2ca-af74-11e3-8ec7-a07dd7e5e87b.png)

## Create model classes for JSON

Model classes can:
* inheritance other model classes.
* nest other model classes.
* includes several Java Standard classes:
  * Premitive Data Types
  * Premitive Wrapper classes
  * Enum
  * java.lang.String
  * java.lang.Date
  * java.util.List of above types and classes.
* includes JsonPullParser's JSON object classes:
  * [JsonHash](https://github.com/vvakame/JsonPullParser/blob/master/jsonpullparser-core/src/main/java/net/vvakame/util/jsonpullparser/util/JsonHash.java)
  * [JsonArray](https://github.com/vvakame/JsonPullParser/blob/master/jsonpullparser-core/src/main/java/net/vvakame/util/jsonpullparser/util/JsonArray.java)

JsonPullParser does not support Array.

Following code is example model class:
```Java
@JsonModel
public class Entity extends BaseEntity {
  @JsonKey
  String foo;

  @JsonKey
  List<OtherEntity> others;

  public String getFoo() {
    return foo;
  }

  public void setFoo(String foo) {
    this.foo = foo;
  }

  public List<OtherEntity> getOthers() {
    return others;
  }

  public void setOthers(List<OtherEntity> others) {
    this.others = others;
  }
}
```

## Compile your app module to generate mapper classes
Compile or rebuild your app module from Android Studio's menu:

* `Build` > `Compile Module 'your_app_module'` or `Rebuild Project`

Then, mapper classes will be generated.

## Use mapper classes
Mapper classes are generated with the suffix 'Gen'.
```java
public class EntityTest {
  @Test
  public void jsonToPojo() throws IOException, JsonFormatException {
    Entity entity = EntityGen.get("{\"foo\":\"foo\",\"others\":[]}");
    assertThat(entity.getFoo(), is("foo"));
    assertThat(entity.getOthers(), is(not(nullValue())));
  }

  @Test
  public void pojoToJson() throws IOException, JsonFormatException {
    Entity entity = new Entity();
    entity.setBar("bar");
    entity.setFoo("foo");
    entity.setOthers(null);
    Writer writer = new StringWriter();
    EntityGen.encode(writer, entity);
    assertThat(writer.toString(), is("{\"bar\":\"bar\",\"foo\":\"foo\",\"others\":null}"));
  }
}
```