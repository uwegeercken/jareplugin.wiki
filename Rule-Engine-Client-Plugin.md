
<p><h2>Rule Engine Client Plugin</h2>

<h3>Description</h3>
<p>
	The Rule Engine Client Plugin allows to run business rules against each row of data. This plugin differs from the regular Rule Engine plugin; in this case the rule engine is running in client/server mode. The plugin connects to the server and the rules are executed on the server. The server returns the results of the ruleengine in terms of failed rules, failed groups, skipped groups, etc. But the detailed results are collected on the server and are not available within PDI.
</p>
<p>For the maintenance of the business rules and actions the Business Rules Maintenance Tool - a web application - is used. Once the business logic is complete, the relevant project is exported from the tool in form of a zip file. The zip file is then referenced in the &quot;Rules File Name&quot; field.
</p>
<p>
	Note: make sure that inside the project in the Business Rules Maintenance Tool you define fields that correspond to the names of the fields in the transformation.
</p>
<p>
	The Business Rules Maintenance Tool can be downloaded as a Web Archive (war file) here:: <a href="https://github.com/uwegeercken/rule_maintenance_war">Business Rules Maintenance Tool</a>. The database MySQL/Mariadb database schema required by the tool is available here: <a href="https://github.com/uwegeercken/rule_maintenance_db">Business Rules Maintenance Tool</a>. 
</p>

<h3>Options</h3>
<p>The table below describes the options available for the Rule Engine Client step:</p>

 <table style="width:100%">
  <tr halign="left">
    <th>Option</th>
    <th>Description</th>
  </tr>
<tr>
    <td>Step Name</td>
    <td>The name of the step.</td>
  </tr>
  <tr>
    <td>Server</td>
    <td>The hostname or ip address of the server where the Business Rule Engine is running.</td>
  </tr>
  <tr>
    <td>Server Port</td>
    <td>The port on which the Business Rule Engine server is listening.</td>
  </tr>
  </table> 

<h3>Metadata Injection Support</h3>
<p>You can use the Metadata Injection supported fields with ETL Metadata Injection step to pass metadata to your transformation at runtime. The following Option and Value fields of the Rule Engine step support metadata injection: Server and Server Port.

</p>
</p>
