## AD440 Cloud Practicum Class 
<br> 
**20230105**
<br> 
Easily send data securely:
<br> 
A cloud service for emailing data in an encrypted format, and then enabling the reader to decrypt it.
<br> 
Kyle has no thoughts on how exactly this will be done.
<br> 
He wants to securely send a message, via text, discord, slack, email, ets,  to someone else, like sending a password or personal data, so he wants a REST API CLI input message built in the cloud (AWS) that will securely encrypt and decrypt a string message and key.
<br> 
He wants to be able to provide his own secrets for encryption.
<br> 
Today he uses password management service (One Password)– research how this service works and who provides it.
<br> 
User will Run a rest API CLI input message with a message and key,
<br> 
The Cloud service will determine if the message needs to be encrypted or decrypted.
<br> 
The Cloud service will encrypt the message and key
<br> 
The cloud service will send the encrypted message and key back to the requesting user.
<br> 
The user will manually send the encrypted message and key to another user.
<br> 
That user will send the access it and are able to decrypt it. Kyle will manually tell them the encryption key.
<br> 
AWS will be hosting the service. We all need accounts. Contact Kyle if you don’t have one yet.
<br> 
Might want to review Crypto JS functionality.
<br> 
We need to determine how the cloud service is going to do it securely.
<br> 
Team Meetings – Monday 4:30pm Thursdays 4:30
<br> 
Kyle’s zoom for this Monday, then Donald will look into setting up a Teams meeting go into office, into teams,
<br> 
<br>
**4+1 Document Assignments:**
<br>  
<ul>
<li>Development View - Karen</li>
<br> 
<li>Process View - Aruinzaya</li>
<br> 
<li>Logical View - Kyle</li>
<br> 
<li>Physical View - Joette</li>
<br> 
<li>Scenario View (User) - Scott</li>
<br> 
<li>Scenario View (Developer) - Don</li>
<br> 
</ul>
<br> 
<br> 
<br> 
Kyle's Instructions for process:
<br> 
UserA has a message and a key, they call the cloud service providing both and the cloud service responds back with an encrypted message
<br> 
UserB gets encrypted message from UserA as well as the key via some other means that is not this cloud service (for example I personally call them and tell them the key, and then send the encrypted message over email)
<br> 
UserB calls the cloud service providing both the encrypted message and key and the cloud service decrypts it and sends back the message
[4:29 PM] That's the general user flow requirements. 
<br> 
The Cloud Service also should never stores the key, or encrypted message, and the process should be totally secret from start to end.
<br> 
That's the additional service requirements.