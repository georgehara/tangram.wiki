# MULTIPLE INSTANCES OF TANGRAM (for developers)

Developers can run multiple instances of the Tangram CLI / "Cypher" on the same computer, to easily make payments from one instance to the other, to understand how the code works and trace bugs.

Running multiple instances requires a bit of acrobatics because there are several components (Tangram, Vault, Tor) which may use the same processes, network ports, configuration files and databases.

"Cypher" will attempt to stop any previous instance of Vault upon start. This happens even if the file path and name of "vault.exe" is different, because the process name is the same (which is the file name without extension).


## 1.
Get the source code from GitHub. Unzip / clone the archive and place it in a Tangram development folder.


Open the solution "\Cypher\Cypher.sln" in Visual Studio (or your desired dev tool).

The solution might not open because a Nuget package, Secp256k1-ZKP.Net, has an issue. Solving this, manually, is outside the scope of this tutorial.


## 2.
Make some changes in the code file "\Cypher\ApplicationLayer\Vault\VaultService.cs":

After line
	`private Process vaultProcess;`
<br/>add line
	`private string vaultProcessName;`

Replace lines
<br/>	`var vaultProcesses = Process.GetProcessesByName("vault");`
<br/>	`if (vaultProcesses.Length == 1)`
<br/>with lines
<br/>	`var vaultProcesses = string.IsNullOrEmpty(vaultProcessName) ? null : Process.GetProcessesByName(vaultProcessName);`
<br/>	`if (vaultProcesses != null && vaultProcesses.Length == 1)`
	
After line
	`vaultProcess.BeginOutputReadLine();`
<br/>add line
	`vaultProcessName = vaultProcess.ProcessName;`


## 3.
Build and run the solution.

Once "Cypher" runs, it downloads "vault.exe" and puts it in the Bin folder from where it runs, and anything else it needs. Once the vault is automatically created (and the keys are displayed), exit "Cypher".

Duplicate (copy and paste) the folder with the "Cypher" source code, then rename the new folder to "Cypher2".

Enter the "\Cypher2" folder and rename "Cypher.sln" to "Cypher2.sln"

Enter the "\Cypher2\bin\Debug\netcoreapp2.2" folder and rename "vault.exe" to "vault2.exe"

There, delete the following files and folders: "onion", "wallet", "appsettings.json", "vault.json"

Probably a good idea to also delete "servicetoken" and "shard", but haven't seed the need for that.


## 4.
Make some changes in the code file "\Cypher2\ApplicationLayer\Vault\VaultService.cs":

Replace line
	`return "vault.exe";`
<br/>with line
	`return "vault2.exe";`
	
And replace the line below that (for non-Windows)
	`return "vault";`
<br/>with line
	`return "vault2";`


## 5.
Make some changes in the configuration file "\Cypher2\appsettings.json":

Replace line
	`"endpoint": "http://127.0.0.1:8200/",`
<br/>with line (the new port can't be 8200 or 8201)
	`"endpoint": "http://127.0.0.1:8210/",`


## 6.
Make some changes in the configuration file "\Cypher2\vault.json":

Replace line
	`"address": "127.0.0.1:8200",`
<br/>with line
	`"address": "127.0.0.1:8210",`


## 7.
Open "\Cypher\Cypher.sln" and "\Cypher2\Cypher2.sln" in Visual Studio. Run (in debug) both solutions.

"Cypher" has already created a vault, but "Cypher2" will create it now.

You can now use both instances as if they were on different computers, with different wallets and addresses.


In case you need it, you will find in TaskManager both processes: "vault.exe" and "vault2.exe". You can also view both processes in TcpView, each using its configured ports.
