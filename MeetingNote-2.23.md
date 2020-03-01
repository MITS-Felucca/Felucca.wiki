# Current progress and points for attention
We have a basic workflow and architect right now. Therefore, we should focus more on specific use cases,  details about the implementation scenario, e.g., history, what kind of report type, type of file to submit should be, how to generate the report, and the type of which style? 
Meanwhile, in order to work parallelly, we should use the same VM environment.

Goal: start to design the structure. (Avoid changing architecture)
Details:
1. specific workload
2. different tools
3. specific user cases, aka workflows (Network connectivity may not differentiate users)

Dive into it: APIs, record structure, type of data.

# Get clarification from Jeff
In order to have an overall picture of this project, we should ask the following question to Jeff:

1.Single user or **multiple users**?
Whether we allow multiple users to get access to the server at the same time. If so, how to deal with like port problem or some detail implementation like that?

2.More information on none function requirement
we should understand more **non-functional requirements**, e.g., the size of a file to submit.

3.The possible scenario of the end product and get more clarification
The end product may be like a command line or some customized types. We try to get some markup, and let Jeff define something and finalize more details for us.
For example, we can run a VM, a container or a container inside VM.
