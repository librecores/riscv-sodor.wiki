
## hands on example comments

1. Adder
    This was straight question but I was also thinking about the handling "carry" as well, and trying to figure out how to make this work. It turned out we don't have to consider about it for this problem, it might be nice to mention to ignore carry for this problem, and if user wants, providing some more problem with carry component would be helpful.

2. Counter
    This problem was not so much of issue other than syntax, for the first user like me I think.

3. Accumulator
    This is very straightforward

4. Vector Shift Register
    I had struggled with how to represent shift register with Vectors. I was under the impression that there is some way of representing a shift register as a block without instantiating as many as vector element counts; now I understand how to describe them.

5. Dynamic Memory Search
    Other than syntax issues, this is very straightforward once I read thru the test code part as to how it's operated.

6. Vending Machine
    This was the first problem I did not have any issue running thru to pass by myself, however when I checked the solution code, I am shocked how simply the code could be written... so I think for me this is rather a coding style issue and requires more coding experiences, or maybe I should see & understand good number of "elegant" codes so that I can write these good codes myself.

7. Memo
    This is very straightforward, except one thing; It requires memory output initialization... so I guess Chisel does not have logic state "X"...? I remember I either heard or saw something like this. 

8. Mul
    At first I had no idea how to create table; and ArrayBuffer is one dimension list. When I figured out how to put each data, then I had the next problem; how to look up. For this part I had no idea how to do it, so I searched on the net...but didn't find one; so I looked at the solution code, but at first I did not figure out why row/col(whichever the reference is) input has to be shifted. This was because I did not know when data is shifted to left, the data width will be increased to as many as shifted amount. Once I figure out that, I fully understood how it's done. I think this shifting code is not something physical design engineers might not immediately understood... as I thought the data width will not change at first.

## higher level

I think my question would be the following two categories I can think right now:
1) Chisel/scala syntax/coding style questions
2) RISC-V architecture related questions within codes
I suppose I can ask on stackoverflow and hangout for answers right?

The first thing I was trying to figure out is, what codes are located where...and rv32_1stage one is rather simple... but probably as things get more complex, probably I may run into some tough time what the code structure would be... so if there's some explanations for that, it would be great

At 10,000 feet view, I would like to understand code block partitions, and within each block, what it does roughly, along with variable descriptions, then deep dive into the code as an ideal procedure I would do...without it, I think it will be harder to jump onto them, especially for beginners

## parameter system questions

the very first one, would be: nxprlen, nxpr, neprbits, rvc, vm, usingUser(all in common/configurations.scala) for example; I can 'guess' what they might be but it's far better if there's comments in the code...or, as I asked, a document...
in csr.scala, there are a lot more; if I don't figure out that easy, I have to trace codes and dig into them one by one to find out a)what they are, b)for what and how they're used, and c)where they're referenced

## parameters take 1

Hi, I've been looking into rv32_1stage codes, and the very first question I came up with, is the following:

  Q)There are just so many parameters in the codes... Is there a "single" table of entire parameters for the chip, with the descriptions, and in which file they're defined?

  I mean also val variables (am I using this terminology right...?) defined in the codes. 

And, for parameterized cores such as rocket/boom, a descriptions of parameters as well. I can figure out some obvious ones, but others are not.

I'm very new to here, as well as RISCV ISA/chisel, so I might be asking some obvious questions or different conventions for you, but I think the list/descriptions of them in the code is good for everyone, especially for starters, to get familiar with the codes very quickly.

Also, if there is some description as to which pipestage these variables are used, it would be very useful, especially for long pipestage cores.

Initial coding examples/problems were rather straightforward as we know what they do does and how to code to match expected behaviors, but when reading thru sodor(, rocket and boom as well) codes, I find them hard to figure out without these object's descriptions...and how/why they interact with other code blocks.