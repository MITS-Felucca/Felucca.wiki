# Questions for customer

At present, we have three different plans with different requirements for storage.
1. The stateful one. A database is required for storing username, password, binaries and execution records. Users can upload their binaries and then run those binaries with different parameters for multiple times. After users submit a request, they can return soon and check the output from a list of execution records.
2. The stateless one. A database is not necessary. Each time the user just uploads their binaries with parameters, and then they must wait until the server sends the output back.
3. A mix of above. A database is required but only for storing username, password and execution records. The server won’t save users’ binaries thus there is less pressure on storage. Users don’t need to wait for the output since they can check the record later.

Q
1. Do we need to store the state of execution? if so, what kind of database should we use? MongoDB?
2. Do we need to build the accounting system? like username, email, password, profile, etc.
3. tools to use? Bootstrap, AngularJS, Flask, Docker, etc.
4. Distributed? load-balancing the request.
5. Missing Output file when use apianalyzer, graphviz works fine.
   needs signature file in json, see how program interact with system, system calls, looks for sequence calls.
   in docers file.
   building dashboard.
   challenge to consolidate this, from a fresh perspective.
6. Too slow when using OOanalyzer dealing with large file.
7. Is there any restriction on using Pharos, which might require us to use specific tools in some module?


Users:
1. cyber sedurity analysist, melisurse software, don't want to run the exe file. (self-contains.),will wokr on the local network, not 
2. reasearchers, acadamic, support of phd. Very open, can share results, ask quesions, interactive.
3. developers, analysis, constly making changes, add new feature, user abitly, hard to user, hard to read the output. Make changes to make 
4. team, 
5. sei users, private.
6. run automatically, new executable, automation.

Take all inputs, better understand the context of the project. different users have different needs. 

requirements.
1. user start cancel, run, store, status, kill, of tools. (kill solution). 
2. ambisures, 
download, kill, capture log file, upload new exe, one to use all the tools(run 1,3,5 tools on this executable).
3.easy update.
4. look at logs, save files, for debugging.
5. run multiple tools, run one after another.

why make this decision, trade-offs.

what kind of information to need?
1. JSON.
2. command-line output.
3. man pages
4. global configuration


1. feedbacks.

what is most important? priority order.

candidate solution. Fresh voice. 

interrupt the process when taking too long (ctrl+c), how to implement them on server. a lot of information. 
eg:
OOanalysier, too long, kill, how to do that, ask the server, if the status doesn't change, send a kill message.
Need to design for that. How to design the protocol. 


tricky, sei have private, 


