Welcome to the popcorn-kernel wiki!

The goal of this project is to expand the execution boundary of process beyond a single machine by allowing threads to run on distributed nodes.

Popcorn can be run on **the real hardware setting** or **the VM setting**. If you are the first time using popcorn, we strongly suggest you to follow the instructions for [[Setting up Popcorn on VMs|Quick VM Setup]] and [[Migrating Threads|Compile and Run Applications]]. It allows you to setup the popcorn Linux environment _on a x86 machine_ using QEMU to simulate the **x86_64<-->arm64** machine pair and migrate threads from one machine to another and vice versa.

Several wiki pages you may want to read:

Setup and Testing
* [[Quick VM Setup|Quick VM Setup]]
* [[Build VM Images|Build VM Images]]
* [[Compile and Run Applications|Compile and Run Applications]]
* [[Cavium ThunderX Setup|Cavium ThunderX Setup]]

Internals
* [[How Migration Works|How Migration Works]]
* [[Page Fault Handling|Page Fault Handling]]

Troubleshooting
* [[Common Issues|Common Issues]]
* [[Kernel Debugging|Kernel Debugging]]

Support
* [[Contact Us|Contact Us]]
* [[Submit an Issue|Submit an Issue]]