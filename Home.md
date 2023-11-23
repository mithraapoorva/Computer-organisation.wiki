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









