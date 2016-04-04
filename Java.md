Самый простой способ для разработки и сборки модуля на Java - это использовать [Maven](https://maven.apache.org/). Установите его, а в файле pom.xml вашего модуля пропишите нужные вам зависимости, название модуля и его версию. Например:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.aggregate</groupId>
    <artifactId>date-time</artifactId>
    <version>1.0.0</version>

    <distributionManagement>
        <repository>
            <id>bintray-aggregate</id>
            <url>https://api.bintray.com/maven/uzyovoys/aggregate/date-time/;publish=1</url>
        </repository>
    </distributionManagement>

    <repositories>
        <repository>
            <id>bintray-aggregate</id>
            <url>https://dl.bintray.com/uzyovoys/aggregate</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.aggregate</groupId>
            <artifactId>api</artifactId>
            <version>0.0.1</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>io.vertx</groupId>
            <artifactId>vertx-core</artifactId>
            <version>3.2.1</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.3</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

Обязательной является только зависимость _vertx-core_. Указывайте ее scope _provided_ всегда. Если вам нужен и API Агрегата (только для функциональных модулей), то укажите зависимость от _api_ (как в примере выше) и тоже укажите что она _provided_. Не забудьте в этом случае добавить репозиторий _https://dl.bintray.com/uzyovoys/aggregate_, так как API Агрегата пока нет в центральном репозитории Maven.

Если ваш модуль имеет другие зависимости, то обязательно включайте их классы в сборку с помощью следующего плагина:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>1.6</version>
    <configuration>
        <createDependencyReducedPom>true</createDependencyReducedPom>
    </configuration>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

**После этого вы можете собирать ваш модуль простой командой в консоли `mvn clean install`.**