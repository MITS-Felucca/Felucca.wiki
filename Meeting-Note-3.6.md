Jeff:

1. We don't have to consider  “running” code locally is not safe this concept

2. Analysts use the tool, don't need to know the detail and intermediate result, just want output. Security is not the priority,  less to do with security.

3. Researchers have the ability to change the code of the tool, know how the tool works, and get an intermediate result.

4. For developers, we don't have a host to host and update all pharos tool. For an update, the simplest way to do this is to send email to all users.

5. Every tool is one process, give the option to users to run sequentially or concurrently if they submit multiple files at a time. 

6. We can change the code of the tool to modify the intermediate output and final output. 


system as a black box, only care in and out.
Analyst: output: file, run tools on it, meaningful
security not primary. They could run it on a machine in a secure lab.
Developers care about the code and the test, instead of output.

We can take the tools and make change to them. Not containers. 

Sharing results is not at high priority. They could just email them.

Don’t care about isolation. 


usecase first.

List all requirements, and then discuss the design of architecture.

7. Grab info from stdout.

Size of json is few KBs. Depends on input.

Just kill Pharos task if timeout. It is a single process. No need to clean the states, all tools are independent.

__serialize analysis, specify subsequent actions.

User accounts to store all history records.

Concurrent tasks depend on user options.
