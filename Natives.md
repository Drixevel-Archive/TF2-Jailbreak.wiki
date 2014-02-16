Natives are offered for other plugins who wish to create sub modules for the plugin. It allows you to manage the Warden, mark freekillers and rebels, grant freedays and more.

Be sure to include 'tf2jail' and download/add the include file to your includes directory.
----
Here's a quick example on how to check if someone's a Warden.<br />
<pre>if (TF2Jail_IsWarden(client))
{
	//Do Something
}</pre>
----
Another example on how to make someone a Warden.<br />
<pre>
if (ThisIsACheck(client)) //Checking something...
{
	TF2Jail_WardenSet(client);
}
</pre>
----
Keep in mind that all natives require that you check if client is valid, etc.