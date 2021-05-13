:toc:

== gas (GNU assembler) on Linux

=== gas (GNU assembler) on 32 bit Linux

Consider the following gas code for 32 bit linux:

[source,asm]
----
        .section .data

        .section .text
        .globl _start
_start:
       	movl $1, %eax
        movl $0, %ebx
        int $0x80
----

[source,bash]
----
rm  -f exit   # clear any previous binary

# create binary exit from code in exit.s
gcc -o exit -m32 -nostartfiles -pie -x assembler   exit.s
#           -m32 -> 32 bit assembly
#                -nostartfiles -> no startfiles (crt*) [avoid error "multiple definition of `_start'", "undefined reference to `main'"]
#                              -pie (default: dynamically linked position independant executable)
#                               -x assembler -> needed is file were named exit.asm (gas detects .s files as assembly, but not .asm)

file exit
# -> exit: ELF 32-bit LSB pie executable, Intel 80386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=b212b6424643b53da35c51568712529108a329d5, not stripped
# Note: 32-bit pie

ldd exit
# ->
#	linux-gate.so.1 (0xf7ee3000)
#	libc.so.6 => /lib32/libc.so.6 (0xf7cc9000)
#	/lib/ld-linux.so.2 (0xf7ee5000)

nm exit
# ->
# 00003000 D __bss_start
# 00002f90 d _DYNAMIC
# 00003000 D _edata
# 00003000 D _end
# 00001000 T _start

ls -l exit
# -> 13132 bytes
----

=== gas (GNU assembler) on 64 bit Linux


== gas (GNU assembler) on Windows

=== gas (GNU assembler) on 32 bit Windows
=== gas (GNU assembler) on 64 bit Windows