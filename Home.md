### Welcome to the jareplugin wiki!

The jareplugin is a Pentaho PDI (Pentaho Data Integration) plugin step. It connects the transformation to a ruleengine and allows to

- check data for quality, correctness or completeness
- filter data
- execute actions after the rules run to update fields and data or trigger events

The advantage of using a ruleengine is, that the business rules are not mixed with the transformation steps and codes, but are maintained and defined externally in a central place. So if the business rules change, the transformation/ETL logic does not have to be touched. 

This results in a cleaner transformation. It makes a better devision of responsibilities between the business users and IT. And it increases the transparency of the transformations and jobs for the business users.

There is a web application available to define groups of rules with complex [and] and [or] logic and also actions through an easy to use interface.

Pentaho PDI processes rows of data. The ruleengine plugin step receives this data and runs all given rules against the data and reports the groups and rules that failed or passed the tests. Based on these results the user can decide what to do or how to continue in the transformation. 

The step also allows to output detailed results of the ruleengine results, giving the user detailed information about each rule and the resulting messages.

