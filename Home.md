Welcome to the 5143-Operating-Systems wiki!
## Operating Systems Terms

### 1. Operating System Basics

(high level definitions)

- Kernel: A kernel is a central component of an operating system that manages the operations of computers and hardware. It basically manages operations of memory and CPU time. It is a core component of an operating system. Kernel acts as a bridge between applications and data processing performed at the hardware level using inter-process communication and system calls.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/Kernel_Layout.svg/300px-Kernel_Layout.svg.png)

- System Calls: A system call is a mechanism used by programs to request services from the operating system (OS). In simpler terms, it is a way for a program to interact with the underlying system, such as accessing hardware resources or performing privileged operations.

  A user program can interact with the operating system using a system call. A number of services are requested by the program, and the OS responds by 
  launching a number of systems calls to fulfill the request. A system call can be written in high-level languages like C or Pascal or in assembly 
  language. If a high-level language is used, the operating system may directly invoke system calls, which are predefined functions.

  ![](https://tse3.mm.bing.net/th?id=OIP.M2_CcI13cA4Vt_QvnTcdLgHaFJ&pid=Api&P=0&h=180)

- User Mode vs. Kernel Mode: In user mode, the application program do not have direct access to system resources. In user mode, a single process fails if an interrupt occurs.   In order to access the resources, a system call must be made. User mode is also known as the unprivileged mode, restricted mode, or slave mode. In user mode, all processes get separate virtual address space. In kernel mode, the program has direct and unrestricted access to system resources. In Kernel mode, the whole operating system might go down if an interrupt occurs. Kernel mode is also known as the master mode, privileged mode, or system mode. In kernel mode, all processes share a single virtual address space.


- Bootstrapping/Boot Process:  The bootstrapping process in an operating system is the sequence of steps a computer follows to initialize hardware and load the operating system into memory, starting with firmware execution and transitioning control to the OS kernel.
- Operating System Types:
  - Batch Systems: In batch operating system the jobs were performed in batches. This means Jobs having similar requirements are grouped and executed as a group to speed up processing. Users using batch operating systems do not interact with the computer directly. 

![](https://media.geeksforgeeks.org/wp-content/uploads/20240521111514/Batch-OS.png)

  - Time-Sharing Systems: A time-shared operating system uses CPU scheduling and [multi-programming](https://www.geeksforgeeks.org/difference-between-multitasking-multithreading-and-multiprocessing/) to provide each user with a small portion of a shared computer at once. Each user has at least one separate program in memory. A program is loaded into memory and executes, it performs a short period of time either before completion or to complete I/O. This short period of time during which the user gets the attention of the [CPU ](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems/)is known as time slice, time slot, or quantum.

![](https://media.geeksforgeeks.org/wp-content/uploads/20200524180155/Capture2210.png)

  - Real-Time Operating Systems: A real-time operating system (RTOS) is a special kind of operating system designed to handle tasks that need to be completed quickly and on time. Unlike general-purpose operating systems (GPOS), which are good at multitasking and user interaction, RTOS focuses on doing things in real time.

![](https://tse2.mm.bing.net/th?id=OIP.BfcY2lts3WC21wTDx3Ch4gHaId&pid=Api&P=0&h=180)

  - Distributed Operating Systems: In a Distributed Operating System, multiple CPUs are utilized, but for end-users, it appears as a typical centralized operating system. It enables the sharing of various resources such as CPUs, disks, network interfaces, nodes, and computers across different sites, thereby expanding the available data within the entire system.

![](https://media.geeksforgeeks.org/wp-content/uploads/20240429162227/Distributed-Operating-System_1.webp)

  - Embedded Systems: An Embedded System is a system that has software embedded into computer-hardware, which makes a system dedicated for a variety of application or specific part of an application or product or part of a larger system.

### 2. Process Management

- Process: A process is actively running software or a computer code. Any procedure must be carried out in a precise order. An entity that helps in describing the fundamental work unit that must be implemented in any system is referred to as a process.

- Threads: In a process, a thread refers to a single sequential activity being executed. these activities are also known as thread of execution or thread control. Now, any operating system process can execute a thread. we can say, that a process can have multiple threads.

- Process States (New, Ready, Running, Waiting, Terminated):

  New: This state represents a newly created process that hasn’t started running yet. It has not been loaded into the main memory, but its process 
  control block (PCB) has been created, which holds important information about the process.
  Ready: A process in this state is ready to run as soon as the CPU becomes available. It is waiting for the operating system to give it a chance to 
  execute.
  Running: This state means the process is currently being executed by the CPU. Since we’re assuming there is only one CPU, at any time, only one process 
  can be in this state.
  Blocked/Waiting: This state means the process cannot continue executing right now. It is waiting for some event to happen, like the completion of an 
  input/output operation (for example, reading data from a disk).
  Exit/Terminate: A process in this state has finished its execution or has been stopped by the user for some reason. At this point, it is released by 
  the operating system and removed from memory.

  ![](https://media.geeksforgeeks.org/wp-content/uploads/20241017162800402546/five-state-model.png)

- Process Control Block (PCB): A Process Control Block (PCB) is a data structure that is used by an Operating System to manage and regulate how processes are carried out. In operating systems, managing the process and scheduling them properly play the most significant role in the efficient usage of memory and other system resources. In the process control block, all the details regarding the process corresponding to it like its current status, its program counter, its memory use, its open files, and details about [CPU scheduling ](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems/)are stored.

![](https://media.geeksforgeeks.org/wp-content/uploads/20230702175558/Add-a-subheading(1).png)

- Context Switch: Context switching in an operating system involves saving the context or state of a running process so that it can be restored later, and then loading the context or state of another. process and run it.

Context Switching refers to the process/method used by the system to change the process from one state to another using the CPUs present in the system to perform its job.

![](https://media.geeksforgeeks.org/wp-content/uploads/20210615183559/swapping1.png)

- **Multitasking**: Multi tasking operating systems allow multiple users to perform multiple tasks at the same time. The allocation of system resources such as [input/output devices], [CPU] and [memory] among processes can be easily managed by multi-tasking operating system. There are various states through which a [processor] passes to complete particular or multiple executions. Multitasking is the ability of an [OS] to execute more than one task simultaneously on a CPU machine as shown in the below diagram.

![](https://media.geeksforgeeks.org/wp-content/uploads/20230627104501/Multitasking-Operating-System.jpg)

- **Multiprocessing**: A multiprocessing operating system is defined as a type of operating system that makes use of more than one CPU to improve performance. Multiple processors work parallelly in multi-processing operating systems to perform the given task. All the available processors are connected to peripheral devices, computer buses, physical memory, and clocks. The main aim of the multi-processing operating system is to increase the speed of execution of the system. The use of a multiprocessing operating system improves the overall performance of the system. For example, UNIX, [LINUX], and Solaris are the most widely used multi-processing operating system.

The below diagram describes the working of multi-processing operating systems.

![](https://media.geeksforgeeks.org/wp-content/uploads/20230908235908/4.png)

- **Multithreading**: Multithreading is a feature in operating systems that allows a [program ](https://www.geeksforgeeks.org/what-is-a-computer-program/)to do several tasks at the same time. Think of it like having multiple hands working together to complete different parts of a job faster. Each “hand” is called a thread, and they help make programs run more efficiently. Multithreading makes your computer work better by using its resources more effectively, leading to quicker and smoother performance for applications like web browsers, games, and many other programs you use every day. 



- Process Synchronization: Process Synchronization is the coordination of execution of multiple processes in a multi-process system to ensure that they access shared resources in a controlled and predictable manner. It aims to resolve the problem of race conditions and other synchronization issues in a concurrent system. 
- Inter-Process Communication (IPC): Processes can coordinate and interact with one another using a method called inter-process communication (IPC) . Through facilitating process collaboration, it significantly contributes to improving the effectiveness, modularity, and ease of software systems.

![](https://media.geeksforgeeks.org/wp-content/uploads/1-76.png)

  - Pipes: Pipes are a mechanism for inter-process communication (IPC) that allow data to flow unidirectionally or bidirectionally between processes. A 
  pipe creates a communication channel where one process writes data to one end (the write end), and another process reads it from the other end (the 
  read end). Pipes are commonly used in command-line environments to pass the output of one program as input to another. 
  - Message Queues: Message Queues are a form of inter-process communication (IPC) that allow processes to exchange discrete messages. They provide 
    asynchronous communication where messages can be sent by one process and retrieved by another at a later time.

  - Shared Memory: A segment of memory that is shared between multiple processes, enabling fast communication by directly accessing the same memory space. 

  - Sockets: Endpoints for bidirectional communication between processes, potentially over a network.

### 3. Process Scheduling

- CPU Scheduling
- Preemptive vs. Non-Preemptive Scheduling: Preemptive scheduling is used when a process switches from the running state to the ready state or from the waiting state to the ready state. The resources (mainly CPU cycles) are allocated to the process for a limited amount of time and then taken away, and the process is again placed back in the ready queue if that process still has CPU burst time remaining. That process stays in the ready queue till it gets its next chance to execute. Non-preemptive Scheduling is used when a process terminates, or a process switches from running to the waiting state. In this scheduling, once the resources (CPU cycles) are allocated to a process, the process holds the CPU till it gets terminated or reaches a waiting state. In the case of non-preemptive scheduling does not interrupt a process running CPU in the middle of the execution. Instead, it waits till the process completes its CPU burst time, and then it can allocate the CPU to another process.

- Scheduling Algorithms:
- First-Come, First-Served (FCFS): Simplest CPU scheduling algorithm that schedules according to arrival times of processes. The first come first serve scheduling algorithm states that the process that requests the CPU first is allocated the CPU first. It is implemented by using the FIFO queue. When a process enters the ready queue, its PCB is linked to the tail of the queue. When the CPU is free, it is allocated to the process at the head of the queue. The running process is then removed from the queue. FCFS is a non-preemptive scheduling algorithm.

  - Shortest Job Next (SJN): In Shortest Job Next(SJN), when choosing the next job to run, look at all the processes in the ready state and dispatch the one with the smallest service time. In this case, we need to know the service times at any given point in time. It is a [non-preemptive algorithm](https://www.geeksforgeeks.org/preemptive-and-non-preemptive-scheduling/). A new job will not be given a chance at the CPU until the current job finishes even if the new job is shorter.

  - Priority Scheduling: Priority Scheduling is a CPU scheduling algorithm where each process is assigned a priority, and the CPU is allocated to the process with the highest priority. Each process has a priority number. The lower the number (in some systems) or the higher the number (in others), the higher the priority.

  - Round Robin (RR)
  - Shortest Remaining Time (SRT)
  - Multi-Level Queue Scheduling
  - Multi-Level Feedback Queue Scheduling
  - Completely Fair Scheduler (CFS)

### 4. Synchronization and Concurrency

- Critical Section
- Mutual Exclusion
- Race Conditions
- Semaphores
- Mutexes
- Monitors
- Deadlock
- Starvation
- Busy Waiting
- Condition Variables
- Spinlocks
- Atomic Operations
- Synchronization Problems:
  - Producer-Consumer Problem
  - Readers-Writers Problem
  - Dining Philosophers Problem
  - Sleeping Barber Problem

### 5. Deadlock

- Deadlock Detection
- Deadlock Prevention
- Deadlock Avoidance
- Banker’s Algorithm
- Resource Allocation Graphs
- Circular Wait
- Hold and Wait

### 6. Memory Management

- Logical Address vs. Physical Address
- Memory Allocation Techniques:
  - Contiguous Allocation
  - Non-Contiguous Allocation
- Paging
- Segmentation
- Page Tables
  - Multi-Level Page Tables
  - Inverted Page Tables
- Virtual Memory
- Page Fault
- Demand Paging
- Page Replacement Algorithms:
  - First-In-First-Out (FIFO)
  - Least Recently Used (LRU)
  - Optimal Page Replacement
  - Clock (Second-Chance) Algorithm
- Thrashing
- Fragmentation:
  - Internal Fragmentation
  - External Fragmentation

### 7. File Systems

- File Structure
- File Attributes
- File Operations
- File System Implementation
- Directory Structures:
  - Single-Level Directory
  - Two-Level Directory
  - Tree-Structured Directory
- File Allocation Methods:
  - Contiguous Allocation
  - Linked Allocation
  - Indexed Allocation
- Disk Scheduling Algorithms:
  - First-Come, First-Served (FCFS)
  - Shortest Seek Time First (SSTF)
  - SCAN/Elevator
  - Circular SCAN (C-SCAN)
  - LOOK and C-LOOK
- Journaling
- RAID Levels
- Access Control Lists (ACL)

### 8. Input/Output Management

- Device Drivers
- Device Controllers
- Interrupts
- DMA (Direct Memory Access)
- Polling
- Spooling
- Disk Structure
- Disk Scheduling Algorithms (see File Systems)

### 9. ~Security and Protection~

- Authentication
- Authorization
- Encryption
- Access Control Mechanisms
- Discretionary Access Control (DAC)
- Mandatory Access Control (MAC)
- Role-Based Access Control (RBAC)
- Privilege Levels
- Security Threats:
  - Malware (Virus, Worm, Trojan)
  - Ransomware
  - Rootkits
  - Phishing
- System Threats:
  - Buffer Overflow
  - Denial-of-Service (DoS)
- Protection Mechanisms:
  - Firewalls
  - Intrusion Detection Systems (IDS)

### 10. Advanced Topics and Algorithms (optional)

- Virtualization
- Hypervisors
- Containerization
- Distributed Systems
- Distributed File Systems
- Remote Procedure Call (RPC)
- Distributed Synchronization
- Cloud Computing
- Real-Time Systems
- Hard vs. Soft Real-Time Systems
- Algorithms:
  - Peterson’s Algorithm
  - Lamport’s Bakery Algorithm
  - Readers-Writers Variations
  - Ricart–Agrawala Algorithm (Distributed Mutual Exclusion)
  - Bully Election Algorithm
  - Ring Election Algorithm

### 11. Networking Concepts (optional)

- Network Protocols (TCP/IP)
- Socket Programming
- Network File System (NFS)
- Remote Memory Access
- Packet Scheduling
- Fair Queuing
- Weighted Fair Queuing

### 12. Miscellaneous

- System Performance
  - Benchmarking
  - Throughput
  - Latency
- System Calls (e.g., fork, exec, wait, read, write)
- Kernel Types:
  - Monolithic Kernel
  - Microkernel
  - Hybrid Kernel
  - Exokernel
- Virtual Machines (VMs)
- Resource Allocation
- Debugging Tools (strace, gdb)
- Synchronization Hardware (Test-and-Set, Compare-and-Swap)