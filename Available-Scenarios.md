**Scenario** is the **main settings** for DocumentReader SDK. It controls all scanning process of Core framework. Depending on the selected scenario Core could working in different ways. You could get all available scenario **after initialization** in code:

```java
//getting current processing scenario
String currentScenario = DocumentReader.Instance().processParams.scenario;
ArrayList<String> scenarios = new ArrayList<>();
for(DocumentReaderScenario scenario: DocumentReader.Instance().availableScenarios){
    scenarios.add(scenario.name);
}
```

Class `DocumentReaderScenario` contains two main properties:
* **name** - name of scenarion, you should use it to set scenario for DocumentReader SDK.
* **description** - description of scenario that describe how that scenario could be used.