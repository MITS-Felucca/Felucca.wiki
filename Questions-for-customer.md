# Questions for customer

At present, we have three different plans with different requirements on storage.
1. The stateful one. A database is required for storing username, password, binaries andexecution records. Users can upload their binaries and then run those binaries withdifferent parameters for multiple times. After users submit a request, they can returnsoon and check the output from a list of execution records.
2. The stateless one. A database is not necessary. Each time user just upload their binarieswith parameters, and then they must wait until the server sends the output back.
3. Mix of above. A database is required but only for storing username, password andexecution records. The server won’t save users’ binaries thus there is less pressure onstorage. Users don’t need to wait for the output since they can check the record later.