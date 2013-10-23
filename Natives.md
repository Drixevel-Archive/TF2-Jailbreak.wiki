Natives are offered for other plugins who wish to create sub modules for the plugin. It allows you to manage the Warden, mark freekillers and rebels, grant freedays and more.

----
Here's a quick example on how to check if someone's a Warden.<br />
<code>
if (TF2Jail_IsWarden(client))<br />
{<br />
  //Do Something<br />
}<br />
</code>
----
Another example on how to make someone a Warden.<br />
<code>
if (ThisIsACheck(client)) //Checking something...<br />
{<br />
  ::TF2Jail_WardenSet(client);<br />
}<br />
</code>
----
Keep in mind that all natives require that you check if client is valid, etc.