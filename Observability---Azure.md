This design addresses the ability for an organization to deploy Azure resources using Cobalt Templates that are pre-configured with observability best practices in mind. Cobalt Templates directed at Azure services rely on Azure Monitoring for observability.

Here is a diagram of how Azure Monitoring is expressed from within Cobalt:

![image](https://user-images.githubusercontent.com/10041279/60348014-53130900-9984-11e9-8355-42855e5033a0.png)

The [Cobalt App Insights Module](../app-insights) module leverages an _**Azure Monitor**_ service called [application insights](https://www.terraform.io/docs/providers/azurerm/r/application_insights.html).

The [Cobalt App Monitoring Module](../app-monitoring) module directly leverages the _**Azure Monitor**_ for best practices to be referenced out of the box by Cobalt Templates.
