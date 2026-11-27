# Embedded Operating System Final Summary

## 1교시 (20261102)
- **IPC - Mail Slot**
  - Definition: A mechanism for inter-process communication where a process can send messages to another process without knowing its identity.
  - Functionality: Processes open a mail slot and write messages to it. The receiving process reads the messages from the mail slot.

## 2교시 (20261103)
- **IPC - Named Pipe**
  - Definition: A mechanism for inter-process communication where two processes can communicate with each other over a named pipe.
  - Functionality: One process creates a named pipe and waits for another process to connect. Once connected, both processes can send and receive messages.

## 1교시 (20261117)
- **IPC - Shared Memory**
  - Definition: A mechanism for inter-process communication where multiple processes share the same memory space.
  - Functionality: Processes access shared memory directly, allowing them to read and write data without copying it between processes.

## 2교시 (20261117)
- **Deadlock**
  - Definition: A situation in which two or more processes are blocked forever, waiting for each other to release resources.
  - Causes:
    - Mutual Exclusion
    - Hold and Wait
    - No Preemption
    - Circular Wait

## 2교시 (20261117)
- **Process Synchronization**
  - Definition: Techniques used to control access to shared resources by multiple processes.
  - Common Mechanisms:
    - Mutexes
    - Semaphores
    - Monitors

## 1교시 (20261124)
- **Physical Memory Management and Buddy System**
  - Definition: A method for managing physical memory where memory is divided into fixed-size blocks called "buddy" blocks.
  - Allocation:
    - Find a free block of the required size
    - Split larger blocks if necessary
  - Deallocation:
    - Merge adjacent free blocks

## 2교시 (20261124)
- **Virtual Memory**
  - Definition: A technique that allows a process to use more memory than is physically available by mapping virtual addresses to physical addresses.
  - Key Concepts:
    - Page Table
    - Translation Lookaside Buffer (TLB)

## 1교시 (20261125)
- **Win32 API Functions**
  - `CreateMailslot`
    - Functionality: Creates a mail slot file and returns a handle to it.
  - `CreateNamedPipeA`
    - Functionality: Creates a named pipe instance and returns a handle to it.
  - `CreateFileMapping`
    - Functionality: Creates or opens a file mapping object that maps a view of a file into the address space of a calling process.

## 2교시 (20261125)
- **C/C++ Code Snippets**
  - Example of using `CreateMailslot`:
    ```c
    HANDLE hMailSlot = CreateMailslot("\\\\.\\mailslot\\MyMailSlot", 0, NMPWAIT_USE_DEFAULT_WAIT, NULL);
    if (hMailSlot == INVALID_HANDLE_VALUE) {
        // Handle error
    }
    ```
  - Example of using `CreateNamedPipeA`:
    ```c
    HANDLE hPipe = CreateNamedPipeA("\\\\.\\pipe\\MyPipe", PIPE_ACCESS_DUPLEX, PIPE_TYPE_BYTE | PIPE_READMODE_BYTE | PIPE_WAIT, 1, 4096, 4096, NMPWAIT_USE_DEFAULT_WAIT, NULL);
    if (hPipe == INVALID_HANDLE_VALUE) {
        // Handle error
    }
    ```
  - Example of using `CreateFileMapping`:
    ```c
    HANDLE hMapFile = CreateFileMapping(INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE, 0, 4096, "MyFileMapping");
    if (hMapFile == NULL) {
        // Handle error
    }
    ```

## 1교시 (20261126)
- **Win32 API Functions**
  - `CreateMailslot`
    - Functionality: Creates a mail slot file and returns a handle to it.
  - `CreateNamedPipeA`
    - Functionality: Creates a named pipe instance and returns a handle to it.
  - `CreateFileMapping`
    - Functionality: Creates or opens a file mapping object that maps a view of a file into the address space of a calling process.

## 2교시 (20261126)
- **C/C++ Code Snippets**
  - Example of using `CreateMailslot`:
    ```c
    HANDLE hMailSlot = CreateMailslot("\\\\.\\mailslot\\MyMailSlot", 0, NMPWAIT_USE_DEFAULT_WAIT, NULL);
    if (hMailSlot == INVALID_HANDLE_VALUE) {
        // Handle error
    }
    ```
  - Example of using `CreateNamedPipeA`:
    ```c
    HANDLE hPipe = CreateNamedPipeA("\\\\.\\pipe\\MyPipe", PIPE_ACCESS_DUPLEX, PIPE_TYPE_BYTE | PIPE_READMODE_BYTE | PIPE_WAIT, 1, 4096, 4096, NMPWAIT_USE_DEFAULT_WAIT, NULL);
    if (hPipe == INVALID_HANDLE_VALUE) {
        // Handle error
    }
    ```
  - Example of using `CreateFileMapping`:
    ```c
    HANDLE hMapFile = CreateFileMapping(INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE, 0, 4096, "MyFileMapping");
    if (hMapFile == NULL) {
        // Handle error
    }
    ```

## 1교시 (20261127)
- **Win32 API Functions**
  - `CreateMailslot`
    - Functionality: Creates a mail slot file and returns a handle to it.
  - `CreateNamedPipeA`
    - Functionality: Creates a named pipe instance and returns a handle to it.
  - `CreateFileMapping`
    - Functionality: Creates or opens a file mapping object that maps a view of a file into the address space of a calling process.

## 2교시 (20261127)
- **C/C++ Code Snippets**
  - Example of using `CreateMailslot`:
    ```c
    HANDLE hMailSlot = CreateMailslot("\\\\.\\mailslot\\MyMailSlot", 0, NMPWAIT_USE_DEFAULT_WAIT, NULL);
    if (hMailSlot == INVALID_HANDLE_VALUE) {
        // Handle error
    }
    ```
  - Example of using `CreateNamedPipeA`:
    ```c
    HANDLE hPipe = CreateNamedPipeA("\\\\.\\pipe\\MyPipe", PIPE_ACCESS_DUPLEX, PIPE_TYPE_BYTE | PIPE_READMODE_BYTE | PIPE_WAIT, 1, 4096, 4096, NMPWAIT_USE_DEFAULT_WAIT, NULL);
    if (hPipe == INVALID_HANDLE_VALUE) {
        // Handle error
    }
    ```
  - Example of using `CreateFileMapping`:
    ```c
    HANDLE hMapFile = CreateFileMapping(INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE, 0, 4096, "MyFileMapping");
    if (hMapFile == NULL) {
        // Handle error
    }
    ```
