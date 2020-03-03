# Customer Communications:
1. Does Pharos require privileged access of container?
2. Is it available to provide users a Virtual Machine with the whold program inside it?
3. Will Pharos be used by multiple users under offline mode?
4. How does Pharos provide process information of an execution?
5. What is the size of files and executions?
6. Will single Pharos execution utilize all CPU resources? (One-at-a-time or concurrent execution)
7. Does Pharos need authentication to differentiate developers from non-developers?
8. Will Pharos be used under an environment without Internet access?


# Options of execution:
1. Server on host machine, start a container for each execution
    - Advantage: Fast
    - Disadvantage: Weaker isolation
2. Run a VM, run server & execution inside the VM
    - Advantage: Better isolation
    - Disadvantage: 
        1. re-install a VM for each update
        2. Overhead brought by VM (The resource is limited)

3. Run a VM, run server inside it, start a container for each execution
    - Advantage: Full isolation, easier update(just replace the container)
    - Disadvantage: Overhead brought by VM and container (The resource of both the VM and the container is limited)

# Users Behavior:
## Analysts:
They get a deliverable which contains of Felucca control center and Pharos Kernel by a offline medium (U disk). Then, they use the felucca to execute Pharos tools analyzing binary executable on their machine in a completely offline environment because they concern a lot about the security. All the execution would be handled locally and the output are stored in local database. Since there is no internet connection on their machine, the kernel update also need to be done through a offline medium. 

## Researchers:
They have less concern about security, so they could use Felucca control server using a web browser. They do not need any pre-install component on their computer. Their executable will be uploaded to server and the output would be stored in database on server. So, the updated kernel would be automatically applied on server, so they are always using latest version of it.

## Developers:
The developer will use Felucca control center to develop and test the Pharos kernel. Developer would execute the binary executable locally and store output in a local database. Moreover, developer has full control access to Pharos kernel that allows him to dynamically update it and run test on it, which means that developer's update on kernel should be immediately applied to Felucca.

Tech Stack:
1. MySQL or NoSQL?