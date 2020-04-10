# Implement an action pack
There must be at least one class in your project that implements the [IActionPack](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/IActionPack.java) interface. It's highly recommended to achieve this by extending the [BaseActionPack](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/BaseActionPack.java) class that ensures the proper initialization of the approriate fields by evaluating the [@ActionPack](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionPack.java) annotation. Apart from the definition of some meta data this class doesn't contain any further logic.
```java
@ActionPack(
    name = "PCK.CUSTOM_SIMPLE", 
    title = "My first Java action pack",
    category = "Custom Actions",
    company = "myCompany",
)
public class CustomActionPack extends BaseActionPack {}
```
# Implement an action
Each action in your project must implement the [IAction](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/IAction.java) interface. It's highly recommended to achieve this by extending the [BaseAction](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/BaseAction.java) class that ensures the proper initialization of the approriate fields by evaluating the [@Action](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/Action.java) annotation.<br>
You must override the `run()` method to implement the desired functionality. Use the annotation [@ActionInputParam](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionInputParam.java)
and [@ActionOutputParam](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionOutputParam.java) to mark certain fields of your class as input and output parameters. There’s no need to implement getters and setters since they won’t be considered by the underlying framework.
```java
@Action(
    name = "HALLO_ACTION", 
    title = "Say Hallo action",
)
public class CustomAction extends BaseAction {
 
    @ActionInputParam
    String yourname;

    @ActionOutputParam
    String greeting;
  
    @Override
    public void run() {
        greeting = yourname != null ? "Hallo " + yourname : "What's your name?";
    }
}
```
## Supported data types
The SDK supports input- and output parameters of all primitive types, their wrapper classes, String, LocalDate, LocalTime, LocalDateTime and enumerations.

| data type                                            | prompt type  | remark                                    |
| :--------------------------------------------------- |:------------ |:----------------------------------------- |
| `float`, `Float `                                    | Text Field   | input validation using regular expression | 
| `byte`, `Bytet `, `short`, `Short`, `int`, `Integer `| Number       |                                           | 
| `boolean`, `Boolean `                                | Combobox     |                                           | 
| `long`, `Long`                                       | Text Field   | input validation using regular expression |
| `String`                                             | Text Field   | may be defined as password field          | 
| `LocalDate `                                         | Time/Date    |                                           |
| `LocalTime`                                          | Time/Date    |                                           |
| `LocalDateTime`                                      | Time/Date    |                                           |
| `enum`                                               | Combobox     |                                           |