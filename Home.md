Welcome to the chaos-monitor wiki!
**Chaos Monitor TODO**

Use a code coverage tool to look for areas that are obviously broken.

Not everything, it can be forced to enforce certain policies, but it only checks a few of them by default.

Include description of current program functionality in the README, and include a section describing desired features.

Include setup files that prepare the code for packaging.

And finally, figure out how to notify that package repository that we have a new package for them to provide

I am sure there are other things, but that is a start.

I think for the README, we should be as specific as possible on what we currently have implemented. For example, note that the code only uses a local database to store user and checksum data and that we are going to start writing the code to make it a remote database by default.

We also need to make a requirements.txt file.

**Chaos Toolkit**

We aim to provide an simple GUI wrapper for information security tools that make it simple for security naive individuals to protect their systems.

The high level view of this project is an information security management system tool.

The goal is to automate the security process as much as possible Humans are usually the weakest link in the information security chain, so by minimizing their involvement we decrease the risk that the human element can be exploited to gain access to information systems.

To accomplish this goal, we aim to make an ‘all in one’ tool that manages as many aspects of system security as possible including configuration management, vulnerability scanning, system auditing, integrity checks, IDS/IPS, etc.

Tools already exist for every one of these tasks, but they do not come installed and configured on most systems by default and they usually require a high level of expertise to use. Our goal is to write new tools and combine existing solutions into a single, cohesive tool that 'just works'. It should be easy to install and come pre configured to enforce security best practices. Due to the nature of security, this won't be a silver bullet that provides an impenetrable security shield that anyone can use to protect their system, but we aim to get as close to that as possible.

We think the best way to start making progress towards this goal is to have the project be composed of tiny, modular tool which provide the desired functionality. These tools than can then be wrapped in a GUI interface that deploys them together and provides an easy to use interface that a security naive user can understand.

The easiest way to move forward on this is to pick one of the features we want to support and build it as an independent command line tool. Once we complete 2-3, tools can can write a GUI application that wraps these tools together to function more as ISMS and less as just a single function security tool.

The first thing I think we should work on is the integrity verification tool. The idea behind this is that you have files on your computer that you want to make sure have not been tampered with, such as libraries and configuration files. You can verify the integrity of the files by calculating the checksum and storing it in a database. At a future time, you can verify that the files are the same by calculating the checksum and comparing them to make sure they are the same.

So our first tool is a command line tool that allows users to add folders and files to list. The program computes the checksum of these files and stores them in a remote database. The program also runs a daemon in the background that periodically wakes up and recalculates the checksum of every file in the list and compares it to what is stored. If any of the files don’t match up, then you know that file has been changed and it should be reported.

We have already started working on this project and are hosting it on github here: https://github.com/mikefeneley/chaos-monitor

We plan on having this completed and tested by January 15. After that, we hope to complete our second tool, an encrypted cloud service, by February 15.

Below is a list of tools we would like to implement as part of the larger, information security management system. Most of these tools are already implemented and will likely be used instead of writing our own from scratch.

**List of Tools in the Toolset**

File Integrity Checker
Configuration Management Tool
Configuration Auditor
Vulnerability Checker (Different from auditor?)
Access Control
Cloud Storage
Backup Management Tool - Encrypted file uploads to cloud storage
GUI To Encapsulate This Functionality
Full Disk Encryption?

Currently there are 3 of us working on the project. But the project is modular enough that we think multiple, discrete teams working on different components is the most effective way to implement a solid solution.


**BrainStorm**

Information security goals: Confidentiality, Integrity, Availability

Individual solutions exist for of all of these, but individual programs have to be tailored to meet the exact requirements of the user and their system. This requires a high degree of technical competence and security awareness. Our goal is to make a system which automates the security process as much as possible. Upon deployment, the system installs and configures all the tools necessary to ensure, Confidentiality, Integrity, Availability. Programs are installed with best practices and requires a minimum of user interaction. Once deployed, the system should operate with as little user involvement as possible.

Likely solution, write individual tools or utilize existing tools that already solve one aspect of security, then combine them together with a user friendly interface that doesn’t require understanding of the underlying processes.

**MacroTool**
Chaos-Command-Center

**Sub Macro**
Chaos-Scanner
Chaos-Scanner (Config Auditor, Openscap)

**Confidentiality**
Chaos-Encryption

**Integrity**
Chaos-Monitor

**Availability**
Chaos-Cloud



**Summaries**

Chaos-Monitor: Tool to guarantee the integrity of a user's files. Important system files should be added to the list to verify that they have not changed by a malicious hacker. Users data in long term storage should be added to prevent bit rot.
