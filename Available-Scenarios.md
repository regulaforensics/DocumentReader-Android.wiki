**Scenario** is the **main setting** for DocumentReader SDK. It controls all scanning process of Core framework. Depending on the selected scenario Core can work in different ways. You can get all available scenarios **after initialization** in code:

```java
//getting current processing scenario
String currentScenario = DocumentReader.Instance().processParams.scenario;
ArrayList<String> scenarios = new ArrayList<>();
for(DocumentReaderScenario scenario: DocumentReader.Instance().availableScenarios){
    scenarios.add(scenario.name);
}
```

`DocumentReaderScenario` class contains two main properties:
* **name** - name of a scenario, you should use it to set a scenario for DocumentReader SDK.
* **description** - description of the scenario that describes how a scenario can be used.