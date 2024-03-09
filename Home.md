# Procedural Abstraction
### 
Procedural abstraction refers to the idea that you can write a piece of code once and then use it multiple times, This piece of code becomes a fundamental operation, much like a basic math operation or a simple command, and you can use it easily and conveniently .
<p align="center"> <img src="https://github.com/mithraapoorva/Computer-organisation/assets/116264695/8ff2b9f1-7429-4f08-a9f0-9d906b422d08" width="75%" height="75%">

###
 In this example, there's a main program that includes two procedures, P and Q. The program calls procedure P, performs some computations, and then encounters a return statement. At another point, procedure Q is called, some operations are carried out, and then there's a return statement.

### 
The execution of a procedure, the program must follow these six steps:
1. Transfer control to the procedure: The control flow is managed in a way that when a procedure completes, it goes back to the exact point where it was called. This requires a linkage process, Knowing the origin point is crucial, as calls can happen from various places, and the return must be directed accordingly. This linkage is a critical aspect of the process.
2. Parameters passing  in procedure: Procedures have a set of parameters. When a procedure is called, data is sent into these parameters for the computation. Once the computation is complete, the results flow back to the calling program. So, some parameters bring values in, while others carry values back out to the caller.
3. Acquire storage resources for procedure: If you repeatedly call a function, each call is treated as a new allocation of storage. Managing this involves handling the storage allocation for each instance separately. Additionally, a procedure might need to access data that is defined both globally and locally. This means the procedure should be able to reach both global and local data for effective functionality.
4. Perform the desired task: Executing a specific task by using a pre-set set of instructions simplifies the overall design.
5. Return appropriate result: We need to know where you came from so that return can be appropriately made because call may occur from several different points and return has to be made accordingly.

# Registers in procedure abstraction

###
 Registers are the fastest place to hold data in a computer because they are physically located on the CPU chip, reducing access time. Their design prioritizes speed and low latency, making them ideal for temporarily holding small amounts of data that the CPU is actively processing,so we want to use them as much as possible . RISC-V software follows the following convention for procedure calling in allocating its 32 registers:
1. Register x10–x17: Eight parameter registers which is to pass parameters or return values.
2. Register x1: one return address register to return to the point of origin.

RISC-V assembly language includes an instruction just for the procedures:_**jump -and-link **_instruction .
jump-and-link instruction  :A command that jumps to a specific location in the program while also remembering where to go next by saving that address in a register.
 
Example:
```
jal x1, ProcedureAddress    // jump to Procedure Address and write return address to x1
```
**ProcedureAddress**: This is the destination address to which the program will jump. The control flow is transferred to this address.

**x1**: The address of the next instruction after the jump, will be stored in register x1

The "link" part of the name indicates that an address or link is created, pointing back to the place where the procedure was called, ensuring the procedure can return to the correct location. This "link," saved in register x1 and known as the return address,it is essential because the procedure might be called from different parts of the program.

we have jump-and-link register instruction :

Jump and link register: This instruction is used to jump to an address specified by a register and simultaneously save the address of the next instruction in the register specified.

Example:
```
jalr x0, 0(x1)
```

**x0**:  the address of the next instruction after the jump, will be stored in register x0.

**0(x1)**: This is the offset addressing mode. It means the address to jump to is calculated by adding the value stored in register x1 to the offset of 0. In other words, it's a direct jump to the address contained in x1.

### Caller

The program that initiate a procedure and provides the necessary parameter values.

### Callee

A procedure that executes a series of stored instructions based on parameters provided by the caller and then returns control to the caller.

# Registers in RISC -V
Symbolic Name | Number | Usage 
-- | -- | --
zero | 0 | Hard-wired zero
ra | 1 | Return address
sp | 2 | Stack pointer 
gp | 3 | Global pointer
tp | 4 | Thread pointer
t0 | 5 | Temporary / alternative link register
t1 - t2 | 6 - 7 | Temporaries
s0/fp | 8 | Saved registers/Frame pointer
s1 | 9 | Saved register
a0-a1 | 10-11 | Functional arguments/Return values
a2-a7 | 12-17 | Functional arguments
s2-s11 | 18-27 | Saved registers
t3-t6 | 28-31 | Temporaries















