https://liodeus.github.io/2020/08/11/bufferOverflow.html
# Steps to Buffer Overflow

1. **Spiking**: a method to find the vulnerable part of a program
2. **fuzzing**: is similar to spiking. we are going to send a bunch of characters at a program to see if we can break it.
3. **Finding**: the offset: At what point we did break it.
4. **Overwriting the EIP**: we use the **Offset/pointer address** to overwrite the EIP
5. **Finding Bad Character**
6. **Finding the right module**
7. **Generating Shellcode**
8. **ROOT!!!**

## Spiking
1. Turn off Windows Real-Time Protection > Under Virus & Threat Protection Settings
