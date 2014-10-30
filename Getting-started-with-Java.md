```
sudo apt-get install -y default-jdk maven
```

```
crossbar init --template hello:java
```

```
mvn dependency:copy-dependencies
mvn compile
```
