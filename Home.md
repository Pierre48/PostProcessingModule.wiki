#Configuration (IIS7)#
Modules can be configured in IIS. More information [here](https://technet.microsoft.com/en-us/library/cc754939(v=ws.10).aspx)

Modules can be also declared in the local web configuration : 
` <configuration>`
`  <system.webServer>`
`    <!--https://www.iis.net/configreference/system.webserver/modules-->`
`    <modules  runAllManagedModulesForAllRequests="true">`
`      <add name="LegacyHandler" type="PostProcessing.LegacyHandler, PostProcessing" preCondition="managedHandler"/>`
`    </modules>`
`  </system.webServer>`

***
