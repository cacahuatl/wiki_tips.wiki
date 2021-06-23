# Loops
## Module loop

```
module alerts 'hattori.monitoring.alerts.deployment.bicep' = [for alertService in alertsServices: {
  name: 'alerts-${alertService.serviceName}'
  params: {
    isWebApp: alertService.isWebApp
    serviceName: alertService.serviceName
    actionGroupName: actionGroupName
    appServiceMetricAlerts: appServiceMetricAlerts
    insightsServiceMetricAlerts: insightsServiceMetricAlerts
  }
}]
```

## Resource loop

```
resource metricAlerts 'Microsoft.Insights/metricAlerts@2018-03-01' = [for alert in alerts: {
  name: '${serviceName}-alert-${alert.name}'
  location: 'global'
  tags: {}
  properties: {
    description: alert.description
    severity: alert.severity
    enabled: true
    scopes: [
      serviceId
    ]
    evaluationFrequency: alert.evaluationFrequency
    windowSize: alert.windowSize
    criteria: {
      'odata.type': 'Microsoft.Azure.Monitor.SingleResourceMultipleMetricCriteria'
      allOf: [
        {
          name: alert.name
          metricName: alert.metricName
          dimensions: alert.dimensions
          operator: alert.operator
          threshold: alert.threshold
          timeAggregation: alert.timeAggregation
          criterionType: 'StaticThresholdCriterion'
        }
      ]
    }
    actions: [
      {
        actionGroupId: actionGroup.id
        webHookProperties: {}
      }
    ]
  }
}]
```
## Property loop in resource
```
resource symbolicname 'microsoft.insights/actionGroups@2019-06-01' = {
  name: actionGroupName
  location: 'global'
  properties: {
    groupShortName: sendEmailActionGroupShortName
    enabled: true
    emailReceivers: [for email in emails: {
      name: email
      emailAddress: email
      useCommonAlertSchema: false
    }]
  }
}
```

# Params and variables
## params
```
var something = 'value must be declared'
```

## variables
```
param something string = 'type must be declared but value could be empty'
```

## build string with variables
```
var myValue = 'be'
var something = 'must ${myValue} something'
```