### Configuration
**Please note this project targets Framework 4.7.2 due to the usage of the latest AutoFac libraries
1. Clone the branch to your local machine 
2. Ensure that all nuget packages have resolved.
3. Configure the ApiRoot config in the web.config of the UI project, ensuring it points to the base url of the api project.

### Testing
1. Be sure to start up both the Api and UI projects, Api needs to be up and running before the UI project should be run.
2. Once the UI project is loaded up, select one of the 3 existing customers and click manage.
3. You will see a list of all the accounts that are assigned to this customer as well as their balances.
4. Above the grid you are able to enter a decimal amount (+/-) to use as an initial account balance. Clicking on the new account button will create the account and add it to the list. Should an initial amount have been specified a transaction will also have been created against the account.
5. There is a transaction link on the account grid that will show you the transactions relevant to an account. 

### Troubleshooting
1. If using a version of Visual Studio lower than 2019 you may run into a issue where .Netstandard 2.0 references are missing. This seem to be a known visual studio issue and can be resolved by adding `<ItemGroup><Reference Include="netstandard"/></ItemGroup>` to AccountManagement.Api.csproj.