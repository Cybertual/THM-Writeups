Scan the Network:

![nmap scan:](Images/PX_scan.png)

We try listing SMB Shares:

![Sharelisting](Images/PX_ShareListing.png)


We try connecting to the given share:

![ShareContent](Images/PX_SMBShareContent.png)


We download all the files in the connected share.


![ITOnboarding](Images/PX_IT-Onboarding.png)

The above tells us that the share we initially connected to processes files. So a Powershell script to get authentication material can be used.

![script](Images/PX_PSScript.png)

The above script is placed in the smb share(using command `put <filename>`) and then we wait for it to execute. Remember before placing the script inside the share we have to start a listener using responder-> `sudo responder -I <interface>`. This will catch the authentication attempt and the `netntlmv2` hash that we can crack. Save the complete result in a text file(proxyhash.txt in this case) and crack it using `hashcat` or `John The Ripper`

![HashCracking](Images/PX_hashcracking.png)

Now we got the plaintext password.
The domain name we also got by running the command-> `Enum4Linux -A <ip>` to enumerate the target for possible information. Also we can use the command->` ldapsearch -x -H ldap://10.48.160.8 -s base ` to perform `LDAP` enumeration and get domain information.

![Confirmation](Images/PX_cred_confirmation.png)

from the above `nxc` command we can confirm that the credentials work.

Now we can use `Bloodhound` to enumerate the target and look for privilege escalation opportunity in a simple and graphical manner.
But I am here using an `LDAP` query with the credentials:

so the command to run is: `ldapsearch -x -H ldap://10.49.140.139 `\`
`-D 'svc.scanner@ctf.local' -w '1summerlove!' \`
`-b 'DC=ctf,DC=local' \ > ldap_results.txt`

and  now analyzing the whole thing will take so much time as the result is long so we have to filter it to maybe see certain values or rights that can be abused for privilege escalation.
so now we can search for `delegation` rights that the `svc.scanner` account has.
`grep -i "msds" ldap_results.txt`

![grep](Images/PX_Filter_For_Delegation.png)


from the above we can see that the account can delegate to the DC.
so if such a thing exist then we can proceed with the following to delegate and obtain a ticket that is used to access services on behalf of the admin user. Basically impersonation of admin is taking place cause we have the right to delegate.

![delegation](Images/PX_Delegation_Admin.png)


now we need to import the `.ccache` file to authenticate later using the ticket.
So we just need to add the file to the environment variable:
`KBR5CCNAME=<.ccache file>`

Now we use the following command to obtain RCE using `SYSTEM` rights on the target.

![RCE](Images/PX_SYSTEM_SHELL.png)


And then we can locate the flag under `C:\Users\Administrator\Desktop\flag.txt`

