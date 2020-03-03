# Customer Communications

1. Does Pharos require privileged access of container?
2. Is it available to provide users a Virtual Machine with the whold program inside it?
3. Will Pharos be used by multiple users under offline mode?
4. How does Pharos provide process information of an execution?
5. What is the size of files and executions?
6. Will single Pharos execution utilize all CPU resources? (One-at-a-time or concurrent execution)
7. Does Pharos need authentication to differentiate developers from non-developers?
8. Will Pharos be used under an environment without Internet access?


Options of execution:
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

Tech Stack:
1. MySQL or NoSQL?