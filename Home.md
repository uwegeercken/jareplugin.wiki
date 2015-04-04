Welcome to the jareplugin wiki!

The jareplugin is a Pentaho PDI - Pentaho's ETL tool - plugin step. It connects the transformation to a ruleengine and allows to

- check data for quality, correctness or completeness
- filter data
- execute actions after the rules run

The advantage of using a ruleengine is, that the business rules are not mixed with the transformation steps and codes, but are maintained and defined externally in a central place. So if the business rules change, the transformation/ETL logic does not have to be touched. 

This results in a cleaner transformation. It makes a better devision of responsibilities between the business users and IT. And it increases the transparency of the transformations and jobs for the business users. 