According to client Jeff:

**Create account and multi-user cases design is approved. **
Clarification on the user story of multi-users scenario and importance of accounts.\\

**Managing the pharos tools and customized tools separately design is approved.**\\
The pharos tools are built-in in felucca and developers could manage them remotely, while customized tools are managed by researchers themselves.

**Updating phraos design is approved:**\\
1.For the users who use felucca in online mode, we could simply update our server. \\
2.For the users who use felucca in offline mode but have internet connection. They could fetch a new version to their machines through the internet.\\
3.For the users who use felucca in offline mode and don’t have internet connection. They need to copy the new version through a physical medium and install it into felucca.\\
4.To support this update mechanism, we need to decouple the felucca and pharos tools to make sure users don’t need to reinstall the whole felucca again to update pharos tools.\\


**After excecuting, delete binaries:**
Because binaries may be malicious, it is not safe to store in server, so delete it.
