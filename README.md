# ATT-x86-assembly-ISA-format

AT\&T 汇编针对x86指令集格式

​
目前很多开源基于 x86 处理器环境的 C/C++，Objective-C/C++ 编译器所带的汇编器使用 AT&T 语法格式。AT\&T 汇编针对 x86 指令集与其它处理器（比如 ARM、Blackfin 等）有所不同，它与 Intel 自定义的汇编格式有比较大的偏差。GCC 的汇编器能支持 Intel 语法特性，可以在汇编文件头部声明：**`.intel_syntax  noprefix`**，默认情况下用的是 AT&T 语法规则，即：**`.att_syntax`**。

首先，AT&T汇编在对于存储器访问上，如果要指定访问字节的宽度，是通过加后缀来实现的，而Intel则是在存储器操作数之前加访问宽度限定词，比如：

```nasm
// Intel
mov    dword ptr [edx], eax

// ATT
movl    %eax, (%edx)
```

大部分指令对于 AT\&T 使用以下后缀：

后缀 | 位宽 | 语义
---- | ---- | ----
**`b`** | 字节（8位） | 对应于 Intel 的 **`byte ptr`**
**`w`** | 字（16位） | 对应于 Intel 的 **`word ptr`**
**`l`** | 双字（实际是表示 **`long`**，32位） | 对应于 Intel 的 **`dword ptr`**
**`q`** | 四字（64位） | 对应于 Intel 的 **`qword ptr`**

然而，如果是 x87 浮点指令的话，则用以下后缀：

后缀 | 位宽 | 语义
---- | ---- | ----
**`s`** | 单精度浮点（**`short`** 或 **`single`**，32位） | 对应于 Intel 的 **`dword ptr`**，如果 x87 关于存储访问的指令后缀缺省，则默认为后缀 **`s`**。
**`l`** | 双精度浮点（**`long`**，64位） | 对应于 Intel 的 **`qword ptr`**。
**`t`** | 扩展双精度浮点——`twelve-byte`，96位（由于四字节对齐需要，实际精度是 80 位） | 对应于 Intel 的 **`tbyte ptr`**。

然后，像 **`FIADD`** 这指令，在 AT\&A 汇编格式中，**`fiadds`** 表示操作数是 **`short`** 访存数据类型；而 **`fiaddl`** 表示操作数是 **`int`** 访存数据类型。由于操作数是整数类型的存储器寻址，所以后缀 **`s`** 表示 **`short`**，而 **`l`** 则表示 **`long`**（不管是32位模式还是64位模式都是32位长）。

其次，AT\&T格式中，指令后面的操作数顺序与 Intel 格式是相反的。AT\&T 是源操作数在前，目的操作数在后：

```nasm
// Intel
mov    rax, rbx

// ATT
mov    %rbx, %rax

// Intel
mov    eax, cs:var

// ATT
movl    %cs:var, %eax

// Intel
pinsrw     xmm8, [rdi], 1

// ATT
pinsrw    $1, (%rdi), %xmm8

// Intel
pshuflw   xmm8, xmm9, 0xa1

// ATT
pshuflw    $0xa1, %xmm9, %xmm8
```

再次，AT\&T与 Intel 语法之间的寻址表示也不同：

```nasm
// Intel
sub eax, [ebx + ecx * 4h - 20h]

// ATT
subl    -0x20(%ebx, %ecx, 0x4), %eax
```

上面表示缩放因子以及偏移量的立即数前不需要加 **`$`** 符号。

这个可以总结为：Intel的寻址方式若表示为

**`[<base register> + <index register> * <scale> + <offset>]`**，

则 AT\&T 表示为：

**`<offset>(<base register>, <index register>, <scale>)`**

最后，AT\&T 与 Intel之间有些指令的表示也不同：

在 Intel 指令表示中，如果是带符号扩展的 **`MOV`** 指令是用 **`movsx`** 表示，而在 AT\&T 中用 **`movs`**；而 Intel 中零扩展 **`MOV`** 指令是 **`movzx`**，而在 AT\&T 中是用 **`movz`** 表示，比如：

```nasm
// Intel
movzx    rax, byte ptr [rsi + 3]

// ATT
movzb   3(%rsi), %rax

// Intel
movsx    rax, word ptr [rsi + 4]

// ATT
movsw   4(%rsi), %rax
```

而 **`MOVS`** 指令在 Intel 指令集中是被废弃的字符串操作指令。

而在 AT\&T 中也能通过 **`REP`** 指令来重复操作存储器拷贝工作，比如在 Apple LLVM 汇编器中，可以这么写：

```nasm
// 第一个参数在 %rdi，第二个参数在 %rsi，第三个参数在 %rdx
_MyMemCpy:

    mov     %rdx, %rcx
    rep movsb
    ret
```


​

