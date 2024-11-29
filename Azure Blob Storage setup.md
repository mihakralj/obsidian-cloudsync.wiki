1. Sign in to the Azure Portal and create a Storage Account
	- Make sure that your Azure subscription allows Azure storage.
	- You can reuse an existing Storage Account (skip this step)
![](img/Azure01.png)

- Storage account name has to be **globally** unique
- One storage account will host many Obsidian vaults - each one in its own blob container. 
- Choose the name of storage account wisely.

2. Create a storage account
	 - The process takes less than 60 seconds, be patient
	 - Go to storage account after it is created
![](img/Azure02.png)

4. Setup CORS rule to allow Obsidian client to write to Azure storage
	- Go to Azure Portal > Your Storage Account > Settings > Resource sharing (CORS)
	- Add a new CORS rule:
		- Allowed origins: *
		- Allowed methods: all
		- Allowed headers: *
		* Exposed headers: *
		* Max age: 86400
![](img/Azure05.png)

5. Nnavigate to `Access keys` under `Security + networking` and copy the following credentials:
   - Storage Account Name
   - Connection String or Account Key
![](img/Azure04.png)

6. use these credentials in Cloudsync settings - and test the connection
![](img/Azure06.png)
	If setup is correct, you should see the message:  **Azure connection test successful**