# Implement an action pack
There must be at least one class in your project that implements the [IActionPack](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/IActionPack.java) interface. It's highly recommended to achieve this by extending the [BaseActionPack](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/BaseActionPack.java) class that ensures the proper initialization of the approriate fields by evaluating the [@ActionPack](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionPack.java) annotation. Apart from the definition of some meta data this class doesn't contain any further logic.
```java
@ActionPack(
    name = "PCK.CUSTOM_SIMPLE", 
    title = "My first Java action pack",
    category = "Custom Actions",
    company = "myCompany"
)
public class CustomActionPack extends BaseActionPack {
}
```
## Add CDA Custom Types to an action pack
Automic Continuous Delivery Automation (CDA) has a flexible domain model that allows you to configure the entities according to your needs. You can create custom types for many main types such as deployment packages, environments, components, applications, and so on. You can create Custom Types, save them as XML files and add them as resources to the `src/main/resources` folder of your action pack project. Use the [@CustomType](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/CustomType.java) annotation in your ActionPack implementation to package a specific resource as Custom Type to your action pack.
```java
@ActionPack(
	name = "PCK.CUSTOM_SIMPLE", 
	title = "My first Java action pack",
	category = "Custom Actions",
        company = "myCompany"
)
@CustomType(filename = "MyCustomType1.xml", type = MainType.APPLICATION)
@CustomType(filename = "MyCustomType2.xml", type = MainType.ENVIRONMENT)
public class CustomActionPack extends BaseActionPack {
}
```
The [@CustomType](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/CustomType.java) annotation provides additional optional elements that can be useful:
1. `name`<br>Specifies the name of the Custom Type. If you omit this element the name of the specified file will be considered as the name of the custom type.
2. `version`<br>Allows you to specify the version of the custom type in case it's different that the version of your action pack. If you omit this element the version of your action pack will be considered as the version of the custom type.
3. `order`<br>In some cases it's needed to define in which order the custom types of the action pack will be loaded. Simply specify a number greater tha zero in order to define the order.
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
## Definition of input parameters
Use the annotation [@ActionInputParam](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionInputParam.java) to define specific fields of your class as input parameters. The annotation has several elements that enable you to define specific details:
1. `name`<br>Defines the variable name of the prompt that will be generated for this input parameter. Per default the name of the field will be the variable name assigned to the prompt in the Automation Engine.
2. `password`<br>Ensures that this field will be mapped to a password prompt in the Automation Engine. Furthermore the generated script will properly decrypt the password before passing it to your Java implementation.
3. `cdaMapping`<br>Defines an ext-mapping for this particular variable that will be stored in a generated VARA object
that is part of the generated action pack.

Input parameters can be initialized. The assigned values will be displayed as default values in the generated prompts.

## Supported data types
The SDK supports input- and output parameters of all primitive types, their wrapper classes, String, LocalDate, LocalTime, LocalDateTime and enumerations.

| data type                                            | prompt type  | remark                                    |
| :--------------------------------------------------- |:------------ |:----------------------------------------- |
| `float`, `Float`                                     | Text Field   | input validation using regular expression | 
| `byte`, `Byte`, `short`, `Short`, `int`, `Integer`   | Number       |                                           | 
| `boolean`, `Boolean`                                 | Combobox     |                                           | 
| `long`, `Long`                                       | Text Field   | input validation using regular expression |
| `String`                                             | Text Field   | may be defined as password field          | 
| `LocalDate`                                          | Time/Date    |                                           |
| `LocalTime`                                          | Time/Date    |                                           |
| `LocalDateTime`                                      | Time/Date    |                                           |
| `enum`                                               | Combobox     |                                           |

## Support of enums
Input fields of the type enum are assigned to a VARA object that fills in the options that are displayed by a combo box in the generated PromptSet. Per default the key/value pairs in the generated VARA object will be equal to the name of the defined enum constants. The annotation [@EnumValue](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/EnumValue.java) to specify a different name that is saved in the value column of the corresponding entry of the generated VARA object. As a result, this value is displayed in the generated combo box.
```java
@Action(
    name = "HALLO_ACTION", 
    title = "Say Hallo action",
)
public class CustomAction extends BaseAction {

    enum Gender {
        @EnumValue("Male") M,
        @EnumValue("Female") F,
        @EnumValue("Unspecified") X
    }

    @ActionInputParam
    Gender gender;
    ...
}
```
## Support of custom data types
Although it’s recommended to use the supported data types it’s not necessarily a limitation. In case you want to use a custom type you may create an adapter that converts the custom data type into a String and vice versa. In this example we defined an input parameter of type `User`:
```java
@ActionInputParam
@ActionParamAdapter(UserAdapter.class)
User user;
```
The [@ActionParamAdapter](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionParamAdapter.java) annotation specifies the adapter that should be used in order to handle the input parameter of type User.
```java
public class UserAdapter extends ParamAdapter<User> {
    @Override
    public String convertToString(User value) {
        String firstName = value.getUsername() != null ? value.getFirstName() : "";
        String lastName = value.getPassword() != null ? value.getLastName() : "";
        return "\"" + firstName + "\",\"" + lastName + "\"";
    }

    @Override
    public User convertToType(String value) {
        String[] attributeValues = value.split(",");
        if (attributeValues.length == 2) {
            String firstName = attributeValues[0];
            String lastName = attributeValues[1];
            if (firstName.length() >= 2 && firstName.startsWith("\"") &&
                firstName.endsWith("\"")) {
                firstName = firstName.substring(1, firstName.length() - 1);
            }
            if (lastName.length() >= 2 && lastName.startsWith("\"") &&
                lastName.endsWith("\"")) {
                lastName = lastName.substring(1, lastName.length() - 1);
            }
            return new User(firstName, lastName);
        }
        return null;
    }
}
```
## One vs. multiple action packs per project
It's considered as best practice to implement one action pack per project. However, there might be use cases where it's beneficial to define multiple action packs within the same project. In this case the releationships between actions and action packs need to be specified using the [@ActionPacks](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionPacks.java) annotation in your action classes. The value element of the annotation may contain one or multiple entries separated by commas.
```java
@Action(
    name = "HALLO_ACTION", 
    title = "Say Hallo action",
)
@ActionPacks(CustomActionPack.class)
public class CustomAction extends BaseCustomAction {
 
    @ActionOutputParam
    String greeting;
  
    @Override
    public void run() {
        greeting = yourname != null ? "Hallo " + yourname : "What's your name?";
    }
}
```
Please note that your project's pom needs to be adjusuted in case your project contains multiple action packs. The `exec-maven-plugin` will require an additional argument that specifies the action pack that should be exported when building the project with Maven.

## Leveraging inheritance
Many of your actions may have several input parameters in common. Instead of defining the same input parameters over and over again you can create an abstract class that defines these parameters and use this class as the new base class for your action implementations.
```java
public abstract class BaseCustomAction extends BaseAction {
 
    @ActionInputParam
    String yourname; 
}
```
It's important to define the new base class as abstract in order to prevent the generation of an action using the Action Pack Development Kit.
```java
@Action(
    name = "HALLO_ACTION", 
    title = "Say Hallo action",
)
public class CustomAction extends BaseCustomAction {
 
    @ActionOutputParam
    String greeting;
  
    @Override
    public void run() {
        greeting = yourname != null ? "Hallo " + yourname : "What's your name?";
    }
}
```
The generated action refers to a shared PromptSet that was generated for the input parameter that was defined in the new base class `BaseCustomAction`. Every action that `BaseCustomAction` extends refers to this shared PromptSet in the generated action package.

## Working with PromptSets
Fields that are marked as input parameters using the annotation [@ActionInputParam](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/ActionInputParam.java) will be mapped to a PromptSet by APDK. For example all input parameters defined in a class that represents your action will be mapped to a single PromptSet object that will be attached to the generated action. This works out of the box as well as the generation of a shared PromptSet based on input parameters defined in an abstract base class (as explained in the previous section).

### Defining the name and title of the generated PromptSet
In case you want to override the default name and/or title of a generated PromtpSet you can do this by using the annotation [@PromptSet](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/PromptSet.java). This annotation can be applied to all classes that implement the [IAction](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/IAction.java) interface and define input parameters that will result in the generation of a PromptSet.

```java
@Action(
    name = "HALLO_ACTION", 
    title = "Say Hallo action",
)
@PromptSet(name = "GREETING", title = "Greeting")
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
In the previous example the default name "PCK.CUSTOM_SIMPLE.PRV.PROMPTSET.CUSTOMACTION" of the generated PromptSet object will overridden by "PCK.CUSTOM_SIMPLE.PRV.PROMPTSET.GREETING" according to the used [@PromptSet](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/annotations/PromptSet.java) annotation.

# Implement a PromptSet
If you implement actions that require a lot of input parameters, it can be helpful to structure these input parameters better. This helps users of your actions navigate through the various input parameters and helps you avoid redundancies in your code. Create a class that implements the [IPromptSet](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/IPromptSet.java) interface or extends the [BasePromptSet](https://github.com/Broadcom/action-pack-sdk/blob/master/src/main/java/com/broadcom/apdk/api/BaseActionPack.java) class in order to create a reusable collection of input parameters that will be mapped to a shared PromptSet object:
```java
@PromptSet(name = "CONNECTION", title = "Connection details")
public class ConnectionDetails extends BasePromptSet {
 
    @ActionInputParam
    String username;
  
    @ActionInputParam(password = true)
    String password;
}
```
Now simply reference the created PromptSet class in your actions! The Action Pack Development Kit will automatically inject the input parameters defined in your PromptSet implementation into the appropriate actions and link the generated shared PromptSet object to your action.

```java
@Action(
    name = "HALLO_ACTION", 
    title = "Say Hallo action",
)
@PromptSet(name = "GREETING", title = "Greeting")
public class CustomAction extends BaseAction {

    ConnectionDetails connectionDetails;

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