Welcome to the PowerShell-Get-o365-GroupMembers wiki!

# WTF is this for?
I needed to bulk load users into the default membership group for a SharePoint environment but was unable to determine who owned the list of people to be added. However, I did know that we had several distribution groups defined. "SWEET!"... or so I thought. Unfortunately, getting the individual names/emails out of multiple distribution groups (using Outlook 2016) was... let's go with: tedious. 

Provided you have the authority to do so, using this script will allow you to query your o365 distribution group(s) and retrieve relevant user information in a CSV file. The email addresses can then be bulk added via the web or SharePoint Designer. FYI: When entering multiple users you have to separate them with a semicolon and place them on the same line. 