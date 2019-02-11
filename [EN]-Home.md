Welcome to the POSH-REST-API wiki!

Here are wonderful explanations of what's in my head when creating this project.

# Learn what an API is
You're a sysadmin, or a funny dev that wants to learn Powershell.
This kind of tool, API, will help you to build some backend Powershell functions usable without any Powershell knowledges.
As an example:
1. First, you create a crazy function to deploy, with some parameters, a new Virtual Hyper-V machine.
1. Second, you add this func in the API Modules directory.
1. Third, you type your URL with POST method and TADAA, VM is created.
Like this in a Posh commandline:
> Invoke-RestMethod -Method POST -Uri  "http://localhost:8000/createnewvm/ \<name>/\<procnumb>/\<RAMnumb>/\<vswitch>"
But you could use this from a PHP page.

Start the POSH API script on a server or computer which can access to others devices with Powershell and run. It also works with local computer/server.