Bitcoin version 0.3.8, updated with minimal to be ran on Ubuntu 10.04 (or other legacy debian systems), to mimic the legacy environmnet. 

Just out of hobby, i guess. But i hope this helps you study the early days of btc and what made it so promising and how it processed the transactions and cryptography. 

The original software was written in c++, i just made some adjustments, so i was able to compile it on the debian squeeze docker container, and then the final binary can be run either on the docker environmnet or a ideally on a standalone VM. 

I would advice against running it directly on the docker container, because of high likely of failure due to kernel sharing with the host operating system.

Better just create the VM for the linux 10.04, install the required dependencies and run it.

On such old versions of Ubuntu, apt is generally not maintained, so you'll need to manually wget it.

If you're really noob, i've made it very simple, you can just run this script and it should fire up.

I'll write a small guide on compiling it on debian squeeze as well, but for now, I guess its easy enough for you figure out.

If you're not interested though, you can just download the binary and run it on the ubuntu 10.04.

Looking forward to your contributions.

It has continues with the same license attached to the original release, the same rules apply.
