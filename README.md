# Enhanced UNIX Shell

## Project Overview

This project was developed as part of my Systems Programming II course at Bowie State University. The objective was to design and implement an enhanced UNIX shell using the C programming language in a Linux environment.

The project was completed independently across two phases, focusing on process management, operating system functionality, performance analysis, and security.

## Technologies Used

- C Programming
- Linux
- Kali Linux
- Ubuntu
- CoCalc
- GCC Compiler
- UNIX System Calls
- POSIX

## Phase 1 – UNIX Shell Development

During Phase 1, I developed a functional UNIX shell with the following features:

- Command execution
- Foreground and background process management
- Signal and interrupt handling
- Process group management
- Job tracking
- Built-in commands: `jobs`, `bg`, `fg`, and `kill`

## Phase 2 – Performance Analysis and Security

During Phase 2, I expanded the project by conducting performance benchmarks and implementing additional security functionality.

### File I/O Performance

Compared the performance of four file I/O methods:

- read/write
- fread/fwrite
- mmap
- sendfile

### Process Creation Performance

Evaluated different process creation methods under varying memory conditions:

- fork/exec
- vfork/exec
- posix_spawn

### Security Implementation

Implemented an audit logging feature to record shell activity, command execution, and job management events. Restricted file permissions were used to protect the audit log from unauthorized access by other ordinary users.

## Project Documentation

This repository includes technical documentation and presentation materials covering both phases of the project, including implementation, testing, performance results, security features, and project demonstrations.

## Skills Developed

- Systems programming
- Linux administration
- Operating system fundamentals
- Process and memory management
- Performance benchmarking
- Security auditing
- Debugging and troubleshooting
- Technical documentation

## Conclusion

This project strengthened my understanding of UNIX operating systems, low-level programming, and system security. It also provided practical experience in developing, testing, and securing software within a Linux environment.****
