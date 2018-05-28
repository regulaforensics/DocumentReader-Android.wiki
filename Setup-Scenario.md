You should set scenario after initialization by that way:

```java
DocumentReader.Instance().processParams.scenario = scenarios.getItem(0);
```