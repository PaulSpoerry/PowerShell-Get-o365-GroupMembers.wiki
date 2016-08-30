Welcome to the PowerShell-Get-o365-GroupMembers wiki!

# WTF is this for?
I needed to bulk load users into the default membership group for a SharePoint environment but was unable to determine who owned the list of people to be added. However, I knew there was a distro list! I could just plop that in Outlook, expand it, grab the names, and off I'd go. 

"SWEET!"... or so I thought. But... we had a bunch of distro lists that could have been applicable. I could see who owned each list but for a few I couldn't get a response about the list (one was owned by the Executive VP but I highly doubted he administered it himself). It turns out that while it may display an owner there can actually be _several_ under the hood. 

So I could just plop each one into Outlook, expand the distro list to see the names, grab the names, and off I'd go. Except when I did that I saw at least one person in multiple distribution groups (which is fine), and some people I expected to exist in certain groups that did NOT exist in those groups. So... not wanting to just randomly grant access to our site(s) I figured I needed to figure out who was in which list, who owned it, etc. 

Unfortunately, getting the individual names/emails out of multiple distribution groups (using Outlook 2016) was... let's go with: tedious. You cannot multi-select names from the list displayed. Getting an email address and additional information required clicking an individual name, copying the information, returning to the group list, clicking the next, and so on. Toss in a little "I don't know who owns these or is the authority on them" and... well, it was time to see what I could tease out of the server. All developers know that one of the reasons we write things is because we're lazy - or at least it's more fun to code it than to do the tedious process above (also... reusable!). 

Provided you have the authority to do so, using this script will allow you to query your o365 distribution group(s) and retrieve relevant user information in a CSV file. The email addresses can then be bulk added via the web or SharePoint Designer. FYI: When entering multiple users you have to separate them with a semicolon and place them on the same line. 

# Windows Execution Policy
Windows PowerShell execution policies let you determine the conditions under which Windows PowerShell loads configuration files and runs scripts.

You can set an execution policy for the local computer, for the current user, or for a particular session. You can also use a Group Policy setting to set execution policy for computers and users. The execution policy helps users to set basic rules and prevents them from violating them unintentionally.

You can read more on Microsoft PowerShell execution policies on the Microsoft [about_Execution_Policies](https://technet.microsoft.com/en-us/library/hh847748.aspx) page. 

You can use the [Get-ExecutionPolicy](https://technet.microsoft.com/en-us/library/hh849821.aspx) cmdlet to determine your existing policy like this:

`Get-ExecutionPolicy`

You can use the [Set-ExecutionPolicy](https://technet.microsoft.com/en-us/library/hh849812.aspx) cmdlet, followed by the appropriate policy name, to assign a particular policy. For example, this command sets the execution policy to RemoteSigned:

`Set-ExecutionPolicy RemoteSigned`

The **minimum requirement** is to scope the execution policy so that it only affects the current session (the current Windows PowerShell process). You can do so like this:

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process`