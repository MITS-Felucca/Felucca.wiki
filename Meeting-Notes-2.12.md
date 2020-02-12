# Q&A
1. Missing Output file when use APIanalyzer, graphviz works fine.
needs the signature file in JSON, see how program interacts with the system, system calls, looks for sequence calls, in dokers file.

# Users and how they use the tools:
1. cybersecurity analysist, malicious software, don't want to run the EXE file. (self-contains.), will work on the local network.
2. researchers, academics, support of PhD. Very open, can share results, ask questions, interactive.
3. developers, analysis, constantly making changes, add new feature, user abitly, hard to user, hard to read the output. Make changes to make 
4. sei users, private, run automatically, new executable, automation.

# Requirements
1. user can start, cancel, run, store, status, kill. (think about the kill solution). 
2. download, kill, capture log file, upload new EXE one to use all the tools(run 1,3,5 tools on this executable).
3.easy update.
4. look at logs, save files, for debugging.
5. run multiple tools, run one after another.

# what kind of information user to need?
1. JSON.
2. command-line output.
3. man pages
4. global configuration

# Questions need to think about when doing system-design
1. why make this decision, trade-offs.
2. what is most important? priority order.
3. come up with some candidate solution from a fresh perspective.
4. interrupt the process when taking too long (ctrl+c), how to implement them on the server. a lot of information.
eg.OOanalysier, too long, kill, how to do that, ask the server, if the status doesn't change, send a kill message.
Need to design for that. How to design the protocol. 
5. Take all inputs, better understand the context of the project. different users have different needs. 

# provide feedbacks to pharos team
