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
6. Too slow when using OOanalyzer dealing with large file.
7. Is there any restriction on using Pharos, which might require us to use specific tools in some module?
8. Will Pharos be used under an environment without Internet access?

Q(02/23/2020)
1. Do we need to store all the data including binaries inside the docker for isolation? Or we could store binaries on local machines and only execute them inside binaries.
