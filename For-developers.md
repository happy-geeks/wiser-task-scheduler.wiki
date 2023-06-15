In this page information for extending the WTS (as a dotnet core developer) is described.

# Add a new actiontype
An "action type" is a specific type of action that the WTS can perform when executing a "run scheme," such as executing a query or invoking an HTTP API request. An action type is composed of several classes that work together to ensure that the action can be executed with the appropriate settings. In this section, we describe how to add a new action type to the WTS.

1. Create a new folder within "Modules" with the name of the action type.
2. Create folders for "Interfaces", "Models" and "Services", see also the construction of already existing modules.
3. Create a model with the wanted properties for the action and let it inherit from `ActionModel` and at least add to the class the attribute `[XmlType("<New type name>")]` (for example `[XmlType("Query")]`).
4. Create an interface for the service, it can be left empty and used for dependency injection.
5. Create a service, let it inherit from the interface from step 4, `IActionsService` and `IScopedService`.
6. Implement the functions of the `IActionsService`.
7. Add a group array property of the model from step 3 to the `ConfigurationModel`, this allows the new action type to be initialized **in** a group. Add to the property the attributes `[XmlArray("<New type name, plural>")]` and `[XmlArrayItem(typeof(<New class>))]` (for example, `[XmlArray("Queries")]` and `[XmlArrayItem(typeof(QueryModel))]`).
8. Add an array property of the model from step 3 to the `ConfigurationModel`, this allows the new action type to be initialized **outside** of a group. Add the `XmlElement("<New type>")]` attribute to the property (for example, `XmlElement("Query")]`).
9. Add both arrays to the `actionSets` within `ConfigurationsService` in the `GetAllActionsFromConfiguration` method, this will add the new action types to be executed.
10. Add a case for the model from step 3 to `ActionsServiceFactory` with the interface from step 4, this allows the appropriate service for the action to be loaded.
11. Write documentation for the new action type in the "Settings" wiki, use the same structure as the other documents. And add it to the fields of the Configuration.