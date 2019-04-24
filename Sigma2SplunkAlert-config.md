Sigma2SplunkAlert uses a configuration in yml syntax to provide Splunk Alerts configuration values:
````
cron_schedule: '*/10 * * * *'
earliest_time: '-10m'
latest_time: 'now'
app: 'detection_rule_repository'
alert_action: 
    email:
        to: 'test@test.de' 
        subject: 'Splunk Alert: $name$'
        message: 'Splunk Alert $name$ triggered |List of interesting fields:  %fields% '
        result_link: 0
        view_link: 0
        include_search: 0 
        include_trigger: 0
        include_trigger_time: 0
        inline: 0 
        sendcsv: 0
        sendpdf: 0
        sendresults: 0
    triggered_alerts:
        severity: 3
````

* cron_schedule: The cron schedule for the alert.
* earliest_time: The Splunk earliest time for the alert.
* latest_time: The Splunk latest time for the alert.
* app: The Splunk alert dispatch app.
* alert_action: Contains either an email action or triggered_alerts action or both (as shown in example).
* email: different options for email alert action (see next chapter for further info).
* triggered_alerts: Add alert to triggered alerts with specific severity.

## Email action
![text](https://github.com/P4T12ICK/Sigma2SplunkAlert/blob/master/images/Sigma2SplunkAlert_Email.jpg)

In the Email message, | is the character for a new line.

## Token
Following token are supported:
* %fields%: use the fields information of the Sigma file and generates a table in the Email body, which is filled with the values of the alert by using the Splunk tokens $result.fieldname$.