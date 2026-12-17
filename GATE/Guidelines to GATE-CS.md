---
title: Guidelines to GATE-CS
tags:
  - GATE/Guidelines
---
# Guidelines to GATE-CS

- [ ] Take mocks to experiment the exam. Practice . Do not worry about topping it.
- [ ] Do not completely avoid a subject. At least get an overall idea of the important concepts and practice the pyqs from important topics of a subject.
- [ ] Use mock tests to get used to the exam. Sit in a place for 3 hours and be at your heightened energy levels.
- [ ] Do not sleep in day-time.

- Not all the information given is useful. Read the question carefully.
- Look carefully at the question if they are asking for the **true** ones or **false** ones.
- If **all the options are wrong** for a question, do tick at the closest option, do not totally skip it.
- Before clicking the answer, always check if that's what they have asked in the question for you to answer.

![[Guidelines to GATE-CS-1754138293513.webp]]

![[Guidelines to GATE-CS-1747475923185.webp]]

## Guidelines to Math


> [!info] squaring and root
> [algebra precalculus - Why can't you square both sides of an equation? - Mathematics Stack Exchange](https://math.stackexchange.com/questions/568780/why-cant-you-square-both-sides-of-an-equation)

$$
\begin{equation}
\begin{split}
x = y \rightarrow x^2 = y^2 \\
x^2 = y^2 \not\rightarrow x = y \\
x^2 = y^2 \rightarrow \mid x \mid = \mid y \mid
\end{split}
\end{equation}
$$

The square root function returns only non-negative root.
The equation $y^2 = x$ has two solutions, but the function $\sqrt{ x }$ is defined to return only the non-negative root.
$$
\sqrt{ x^2 } \;=\; \mid x \mid
$$

- Whenever there are questions with fractions equality, solve it by taking it to some variable k

![[Guidelines to GATE-CS-1755085818673.webp]]

![[Guidelines to GATE-CS-1788873294435.webp]]

![[Guidelines to GATE-CS-1794484081893.webp]]

- Co-prime numbers are those numbers whose GCD is 1.

![[Guidelines to GATE-CS-1796907725123.webp]]

## Guidelines to Algorithms

### Asymptotic Analysis

![[Guidelines to GATE-CS-1755104891568.webp]]


> [!NOTE] Comparison of asymptotic functions
![[Guidelines to GATE-CS-1755107390202.webp]]

![[Guidelines to GATE-CS-1796909803646.webp]]

- after taking log on two functions, we have these cases only.

![[Guidelines to GATE-CS-1796908012897.webp|log function is order preserving and we cannot say asymptotically what might be the case in case of equal values after taking logarithms]]

![[Guidelines to GATE-CS-1796907725123.webp]]

- For the three big functions, for some $c \gt 0$ , it has to hold, but for two small functions, it has to hold for every $c \gt 0$.

![[Guidelines to GATE-CS-1796911999345.webp]]

![[Guidelines to GATE-CS-1796923238662.webp]]

- If bases are same, try to compare powers.
- Look carefully if they are asking for asymptotic analysis or just simply solve a recurrence relation. If there is no $\theta, \mathcal{O}, \mathcal{\Omega}$ then get the exact value of the recurrence relation.
- Beware when non-asymptotic comparsions are given (the ones without the notations but just plain relative and equality operators).
- Do not forget $\frac{1}{n}, \frac{1}{n^2}$ because they are also positive functions.

### Recurrence Relations

- In case of doubts in solving the recurrence relations, just substitute some values and look for the pattern if it clears.

![[Guidelines to GATE-CS-1796997767653.webp]]

![[Guidelines to GATE-CS-1796997777530.webp]]

![[Guidelines to GATE-CS-1796997139071.webp]]

- Where there are recurrence relations with multiple divisions of different factors, use the [[Tree Method|tree]] method instead.

![[Guidelines to GATE-CS-1796997884573.webp]]
![[Guidelines to GATE-CS-1796997819045.webp]]
![[Guidelines to GATE-CS-1796997867514.webp]]

- If cost function is not $n$, then work done at each nodes can be summated as well.

![[Guidelines to GATE-CS-1796998576729.webp]]

- Even without using the tree, it can solved by simply deducing like below,

![[Guidelines to GATE-CS-1796998741437.webp]]

![[Guidelines to GATE-CS-1797001101985.webp]]
![[Guidelines to GATE-CS-1797001090999.webp]]


![[Guidelines to GATE-CS-1797001062863.webp]]

![[Guidelines to GATE-CS-1797008794070.webp]]

- polynomial comparsion can be used with transitivity (trick)
- If polynomial comparison can be made, then generalized and extended master's theorem can be used.

![[Guidelines to GATE-CS-1797006258845.webp|Still change of variables can be used to make it to a desired format to solve by substitution to evaluate to exact value]]


![[Guidelines to GATE-CS-1797078226826.webp]]

![[Guidelines to GATE-CS-1797078742692.webp]]


---
## Guidelines to Programming with C

also do checkout [[Analysis and Doubts in C]]

![[Guidelines to GATE-CS-1788353079398.webp|Matching Bit patterns|836]]

![[Guidelines to GATE-CS-1788363115826.webp]]

- `goto` makes it difficult to verify or debug programs.

![[Operators in C-20240622201510103.webp]]

**PUMAS REBL TAC**
**AUT** - right to left associativity, 
all the others are left ro right associativity.

Postfix = L to R
Prefix  = R to L
Bitwise = & > ^ > |

**P**aranthesis **U**nary **M**ultiply **A**ddition **S**hift **R**elational **E**quality **B**itwise **L**ogical **T**ernary **A**ssignment **C**omma

![[Guidelines to GATE-CS-1787935378394.webp]]

- Between two sequence points, **never modify a variable more than once**, or modify it and read it in the same expression.


- $\text{sizeof}()$ is a compile time constant, its calculation of pointer arithmetic is different from the usual way I do arithmetic, but there are some VLA exceptions as well.

![[Guidelines to GATE-CS-1787934939074.webp]]


what does a point to? a points to first row of 4 integers
$\ast a$ is the row of 4 integers, so

![[Guidelines to GATE-CS-1753599478927.webp]]

![[Guidelines to GATE-CS-1751605296203.webp]]

![[Guidelines to GATE-CS-1751652664102.webp]]

![[Guidelines to GATE-CS-1753094155298.webp]]

![[Guidelines to GATE-CS-1753108618768.webp]]


- when doing comparisons of signed, unsigned integers, always think of integer promotion.

- Be careful if they are mentioning compiler error or linker error.

```c
y += funcf(x) + funcg(x);
```

![[Guidelines to GATE-CS-1788544784940.webp]]

![[Guidelines to GATE-CS-1751726835045.webp]]

> Array names decay to a pointer to its first element when used in expressions

![[Guidelines to GATE-CS-1788712171159.webp]]

- Be careful about how a loop counter gets updated, sometimes there might be one update in the for-loop's body and in the update-coutner statement, don't miss it out.

![[Guidelines to GATE-CS-1753166567126.webp|In LINE 6, 8, there are two updates for the counter i|836]]

- when passing array as parameter in recursion, look for what base address of array and the value of n passed in recursive function calls, n is applied as the per the modified base address passage and not as same as the base array.

![[Guidelines to GATE-CS-1753166683515.webp|for the recursive calls, n is looked upon as per the passed array address|836]]

- If $(a + 4)$ is the base address passed for a recursive call, then $n = 3$ means, $a[n] = \ast(a + 4 + 3) = \ast(a + 7)$ 

- Remember: **L**ittle endian => **L**east significant byte at **L**ower memory address

- Unlike `array`'s names decaying to a pointer to its first element, a `struct`'s name doesn't point to anything.

![[Guidelines to GATE-CS-1788875846072.webp]]

---
## Guidelines to Data Structures





---
## Guidelines to Digital Logic

- When converting from base 10 to any other base, you are basically finding the co-efficients of their powers in the desired base.

![[Guidelines to GATE-CS-20250223170629613.webp|What are those co-efficients?|836]]

- If you are getting confused about the range of numbers for a particular representation, use a small example such as 3 bits and get the range.
- In subtraction of unsigned numbers using diminished radix complement, make sure to add the carry to the sum, if there had happened to be a carry out from the sum.

- Some questions on boolean algebra can be solved by evaluating the boolean expressions in the options.
- If there is a doubt in a boolean equation or if you feel like you are confusing a known boolean law, just use by case method and verify.
- Use by-case method to verify large boolean equations.
- Its easier to find the complement of a large boolean expression from its dual rather than applying de-morgans's law.
$$
\overline{f} (a, b, c, d) = f^d (\overline{a}, \overline{b}, \overline{c}, \overline{d})
$$
![[Guidelines to GATE-CS-20250227111645962.webp]]

- Given that two boolean expressions are equaivalent, we can observe certain things from the equations from by-case method.

![[Guidelines to GATE-CS-20250227122944795.webp]]

- Cancellation laws do not hold in boolean algebra.

- To count the different boolean functions possible over $n$ variables.

![[Guidelines to GATE-CS-20250227153127858.webp]]

![[Guidelines to GATE-CS-20250227162142750.webp]]

![[Guidelines to GATE-CS-20250227153152261.webp]]

- If not specified, the default order of boolean variables in a function is the alphabetical order.
- The order of variables matters only in case of minters and maxterms definition. The order of variables doesn't change the output from k-maps.

![[Guidelines to GATE-CS-1790851554560.webp|Order of variables matter in minterm and maxterm expansion]]

![[Guidelines to GATE-CS-1790851864494.webp]]

$$
\begin{align}
f(a, b, c) &= \overline{f}(a, \overline{b}, \overline{c}) \\
&\Downarrow  \\
f(a, b, c) &\not= f(a, \overline{b}, \overline{c})
\end{align}
$$

- When truth table is given, it is easier to find dual of a boolean expression using the complement.

![[Boolean Function-20240527175758734.webp]]

- When it comes to minterms and maxterms and k-maps, DO NOT CHANGE the order of the variables assumed initially.
- Find Canonical SOP first and it will be easier to find Canonical POS i.e. $f = \sum m (f = 1) = \prod M (f = 0)$.
- To visualize a function in a k-map, firstly convert the given expression to either standard or canonical SOP for better visualization.
- See if there are any redundant larger cubes after identifying all the cubes in k-maps.
- Look for the corner 1-cells and the folding 1-cells while creating cubes.
- In case of 'x' marks in a k-map, make sure it is given that 'x' represents don't cares.
- In case of partial boolean functions, the function outputs will be don't cares (x), not the outputs, we only mention that the input combinations (interpretations) corresponding to don't care outputs i.e. Inputs are not don't cares, but the corresponding output is.
- When you look at the k-map, make sure that the decimals are in the standard order of change over 1 variable.

![[Guidelines to GATE-CS-1791006388176.webp|Here for BC, the order of decimals are not in k-map standard order|836]]


- Do not try to remember subtraction of unsigned numbers using complements. Just apply the expansion technique and find the difference.
- Sign-magnitude, 1's complement, 2's complement representation are only for signed binary numbers in digital systems. They are not operations here, they are number systems specific to signed binary numbers in digital systems. There is no 9s complement or 10s complement representation.
- The minimum number of 1's complement is found from the complement of maximum number of 1's complement in $n$ bits. It is not a weighted system unlike 2's complement.
- Most of the signed binary addition concepts are cleared by simply adding the given two numbers.
- Binary codes are any strings of 0s and 1s derived from a systematic calculation. Each element encoded has a distinct binary code.
- Binary codes for decimal digits means binary codes for each digit of a number and not for the entire number.
- Gray code is a binary code for the entire number and not for each digit.
- Shannon's expansion theorem and compact truth table go hand in hand.
- If you are stuck with MUX, just write the canonical SOP expression of the given function and try to write the compact truth table. It will give you more ideas.
- In MUX, the functions at the input data lines have no influence on the MUX itself. The control inputs influence the MUX.
- If a MUX is given and the options are to find the function realized by the MUX, just plug in the control input values and see what happens to each of the options. Use compact or standard truth table. Use k-map when a minimized expression is required.
- If the working of a given boolean function can be mimiced using a digital circuit, then the function has been realized or implemented by the digital circuit.
- A decoder can act as a DEMUX whereas a decoder can be used to implement MUX. 

![[Guidelines to GATE-CS-1763891460227.webp]]

![[Guidelines to GATE-CS-1764167993162.webp]]


- If an unknown flip flop with combinational logic is given in the question, then apply inputs into find what kind of flip flop it is.


---
## Guidelines to Database Management System

### Guidelines to Relational Model

- If there are more than one fks in the given question, criss-crossing the relations, then just go one by one, check violation for each foreign key integrity constraint, as in [this gate question](https://gateoverflow.in/118236/gate-cse-2017-set-2-question-19)

![[Guidelines to GATE-CS-1782029532107.webp]]

- If an attribute has a set-valued attribute, then it is not in 1NF as the values are not atomic. For 1NF, an attribute cannot be composite.
- When asked for candidate keys, check if the options are minimal or not. Just don't blindly find the closure of attributes of options given.
- When talking about candidate keys, it automatically means they are also super keys, but minimal. Check for both options showing 'candidate key' and 'super key'. Both are correct. But when talking about super keys, you are not sure about whether they are (is a) 'candidate key'.

- Since sets of attributes are used, for counting the different combinations, subsets counting can be used to find out the different possible combinations.

![[Guidelines to GATE-CS-1758723973353.webp]]

- FD's cannot be split on LHS (i.e. left cannot be split, only combined)

![[Guidelines to GATE-CS-1787044547214.webp]]

![[Guidelines to GATE-CS-1787052819677.webp]]

- To prove or verify a FD is inferred by an FD set, always use **closure method** as it is easy and fast rather than fiddling with Armstrong's axioms. Take the closure of the given FD and check in the given FD set, whether the RHS can be obtained or not.

![[Guidelines to GATE-CS-1758734019058.webp]]

![[Guidelines to GATE-CS-1787059998202.webp]]

![[Guidelines to GATE-CS-1787060011869.webp]]

- these FD's infer each other, but still they are different each other, and this misconception is because of the consequences of the understanding and the lectures so far. This understanding is a precursor to understand *closure of FDs*.

![[Guidelines to GATE-CS-1787060025377.webp]]

![[Guidelines to GATE-CS-1787852089585.webp]]

- Minimal cover is also called as canonical cover, irreducible set of FDs, minimal bases.

![[Guidelines to GATE-CS-1787066983578.webp]]

- Given a relation, always start checking from the highest normal form and descend. BCNF $\to$ 3NF $\to$ 2NF. Because if $R$ is in 3NF, then it is definitely in 2NF, you can stop there.
- Only BCNF completely removes redundancies due to FDs, the lower normal forms may still cause redundancies due to FDs.
- Please make sure you are checking against non-prime attributes for violations in 2NF and 3NF.
- Create a simple relation schema and some FDs to test out options in case of confusions.

| ![[Guidelines to GATE-CS-20240908152842090.webp]] | ![[Guidelines to GATE-CS-20240908152854230.webp]] | ![[Guidelines to GATE-CS-20240908152913537.webp]] |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |

![[Guidelines to GATE-CS-1758788545268.webp]]

![[Guidelines to GATE-CS-1787130852657.webp]]

| Normal form    | Based on                |
| -------------- | ----------------------- |
| 1NF            | Domain                  |
| 2NF, 3NF, BCNF | Functional Dependency   |
| 4NF            | Multi-valued Dependency |


![[Guidelines to GATE-CS-1787132372551.webp]]

- Not every decomposition (2NF, 3NF, BCNF) are lossless and dependency preserving. But there always exists (at least one) 2NF or 3NF decomposition for a relation that is lossless and dependency preserving.
- There can be multiple ways (multiple algorithms) to decompose a relation to either 2NF, 3NF or BCNF.
- There is always a lossless BCNF decomposition possible for a relation. It may not be possible to get any BCNF decomposition of some relation $R$ that is dependency preserving.
- Check the closure of preserved FD by each individual relations to check for dependency preserving decomposition.
- Deletion operation never violates any FD, so no FD checking is needed.
 
- In the relational model queries (rel. algebra, rel.calculus), NULL does not occur in the table except for outer join.

![[Guidelines to GATE-CS-1787372043989.webp]]

### Guidelines to Relational Algebra

- For relational algebra, first figure out how many tuples gives our desired answer, in case of comparisons are needed across tuples. And then take the cross product as the tuples required.
- In relational algebra, Natural way of joining relations is different from cross product of two relations.
- $a\backslash b$ is set difference and $a / b$ is division operator

- Just have an overview that relations are nothing but sets of tuples. It will help you simplify relations mentally.

![[Guidelines to GATE-CS-1762393503341.webp]]

![[Guidelines to GATE-CS-1789472947011.webp]]

![[Guidelines to GATE-CS-1789472936948.webp]]


### Guidelines to SQL

- `SQL-92` standard is followed for GATE.

- In SQL, FROM keyword is *cross product* and not natural join.

![[Guidelines to GATE-CS-1789310523628.webp|836]]

![[Guidelines to GATE-CS-1789310352567.webp|Order of keywords|836]]

- `WHERE` clause is optional, and also applies to each tuple individually and independently.

![[Guidelines to GATE-CS-1789138802325.webp]]

- Though SQL queries are declarative, DBMS will optimize the query for faster retrieval and those details are not necessary. It is different from the conceptual evaluation.

![[Guidelines to GATE-CS-1789119642567.webp]]

- Be careful when UNION, INTERSECT, EXCEPT is used on a non-key attribute, which may contain duplicates.
- Be careful when AND is used on the same attribute. When used on different attributes, it selects the desired tuple. When used on the same attribute, it cannot select any desired tuple. In such case, use intersect or intersect all.

![[Guidelines to GATE-CS-1789215819899.webp]]

![[Guidelines to GATE-CS-1789230512621.webp]]

![[Guidelines to GATE-CS-1789233480409.webp]]

![[Guidelines to GATE-CS-1789271588793.webp]]

- `NULL` cannot be used as a direct operand, instead we have `IS NUL` and `IS NOT NULL`

![[Guidelines to GATE-CS-1789289714649.webp]]

![[Guidelines to GATE-CS-1789307069383.webp]]

![[Guidelines to GATE-CS-1789307973236.webp]]

![[Guidelines to GATE-CS-1789308018116.webp]]

![[Guidelines to GATE-CS-1789308385688.webp]]


![[Guidelines to GATE-CS-1789312743942.webp]]


### Guidelines to Disk

- Consider using Average seek time and Average rotational latency unless explicitly mentioned otherwise.
- For every rotation, always calculate the average rotational latency no matter the assumption of the arm.
- Data is expressed in terms of powers of 2
- Time is expressed in terms of powers of 10

![[Guidelines to GATE-CS-20241007182239966.webp]]

- Both lba and chs are 0-indexed. 
- Evaluating chs gives the position of a sector i.e. logical block addressing. The answer that is obtained is the correct one. No need to add or subtract anything.
- Disk addressing = address of a sector.
- Cylinder numbers also start from 0. It is important for disk scheduling algorithms.

- In C-scan algorithm, the empty trip is also counted for average calculation.
- A block is a consecutive sectors within a track.

- Data transfer rate means how much data can be transferred in a given unit time (1 sec or 1msec). It has nothing to do with tracks, or useful data, block gaps etc...
- btt (block transfer time) - time required for 1 block transfer.

- scanning a full disk is different from searching for a record in the disk.

- Disk = sector is the smallest unit of data access
- DBMS = block is the smallest unit of data access

### Guidelines to Indexing

- By default organization is unspanned and records are of fixed-length.
- Indexes are always created on a single attribute.
- Data access always happens block by block. Even if a record address, that block that which contains that record has to be accessed. 
- Index blocking factor is also called index fan-out.
- **Access cost = number of disk block accesses**
- index fan-out = referencing capability per block.
- Doing a search on index blocks and finding the correct entry also requires disk block access of the original file. If the index is already on the memory, then disk block accesses are those that are done from the disk.
- Ordered index files contain index entries in sorted manner physically.
- Block access is nothing but reading of blocks by main memory.
- Take the size of record pointer for the secondary index if both block and record pointer size are given.

- Unclustered index is the secondary index.
- Some authors consider both primary and secondary index are same.
- Secondary index is not useful on range queries or when we have to access too many records. A single sequential scan of the original file is better than searching through secondary index. 
- Any ordered is not better than a sequential scan when almost every record has the data we need.

![[Guidelines to GATE-CS-20241106101022316.webp]]

![[Guidelines to GATE-CS-20241105231854595.webp]]

- In second level index, check for Blocking factor again in case of first block being secondary index.
- ISAM - ordered file + multi-level primary index file.

- Do not confuse search keys from "keys" in relational model.
- Be careful about what I/O cost are they asking for? Like "IO cost for search key" or "IO cost for data record".
- In B-trees, by default take record pointer for *<key, record>* pairs. If record pointer is not given, then consider block pointer.
- If there is only one node in the tree, then it is a leaf node.
- Use combinatronics to keep track of the nodes.
- Searching for the key and searching for the data record having the search key have different number of disk block accesses.
- In case of doubt in analysis questions, just have some different key values and insert them into a B-tree and arrive at conclusions.
- For B-tree questions, the order can be defined in different ways.
- Whenver got confused to take whether ceil or floor, just do take some small value and see.
- For even order we prefer right-biased splitting, as the right node will have more nodes.


- For a given height, if stuffed each node with maximum possible keys, then B+ trees can account for more keys than B trees
- For the same setup, B+ tree will take less levels and nodes than B tree.


### Guidelines to Transaction management

- Any transaction must preserve database consistency.
- DB must go from one consistent state to another consistent state after concurrent execution of transactions.
- ACID properties are there to preserve database consistency.
- Consistency preservation of a transaction is when it is run from a consistent state of DB without any failures or interleaving, it results in another consistent state of DB. 
- Consistency property is partially on programmers hand.
- App dependent constraints are implicit and Integrity Constraints are explicit constraints as they are enforced by DBMS.
- The original order of operations within a transaction must not change in any execution.

![[Guidelines to GATE-CS-1760266465726.webp]]

- For isolation, transactions must be appear to execute serially. But for performance measures, transactions are executed concurrently. To ensure isolation amidst concurrent execution, serializability is used.
- For ensuring isolation property, don't read changes by uncommitted transactions.
- Serializability ensures isolation property and consistency of a schedule and consistency of database (assuming that no failure occurs).

![[Guidelines to GATE-CS-1760282661861.webp]]

- Transactions are analogous to processes in Operating systems.
- Scheduler component takes care of concurrency control.
- Every serial schedule is also a concurrent schedule.
- For serializability, commit operation is irrelevant.
- Serializability is discussed on the same set of transactions, not on different set of transactions.

![[Serializability-20231213131409716.webp]]

- Swapping two non-consecutive operations in any schedule necessarily makes the schedule invalid.
- We are swapping only **consecutive non-conflicting** pair of operations in conflict serializability.
- In case of conflict serializable equivalent schedules question, just identify the conflicting pairs and check whether those are swapped in the options to eliminate some.
- Serializability graph = precedence graph
- two schedules are not conflict equivalent if their precedence graphs are isomorphic.
- For view serializability,
	1. handle write
	2. handle read
- Get the equations and see if there are any contradictions.
- Be careful when a transaction writes the same element more than once in view serializability

![[Guidelines to GATE-CS-20241108103142182.webp]]

- View serializability takes blind writes as a benefit, but conflict serializability does not take advantage of it.
- Any view serializabile schedule that is not conflict serializable contains a blind write.
- Buffer in main memory is shared by transactions in a schedule, but each transaction has its own private temporary variables.

- Transactions which has computations and operations mentioned are serializable, but not VS.

![[Guidelines to GATE-CS-1760548819483.webp]]
![[Guidelines to GATE-CS-1760547839975.webp]]

- We cannot undo a committed transaction.
- Serializability and Recoverability are **for schedules and not for transactions** and both concepts have no correlation between them.
- In cascading rollback schedules, there is a dependency between transaction, but in cascadeless schedules, there is no dependency between transactions.

- When only read, write operations are given and asked for serializability, consider serializability as view serializablity.

- Concurrency control protocols are followed by each and every **individual transactions** so that the schedule becomes serialiazble and ensures isolation and preserves consistency
- strict schedule $\subset$ Avoiding cascasing rollback $\subset$ cascading rollback schedule.

- A 2PL scheduler generates a **conflict** serializable schedule.
- A conflict serializable schedule may not be generated by a 2PL scheduler, but the schedule that is generated by a 2PL scheduler is definitely conflict serializable.
- If a schedule is not conflict serializable, it must not have been produced by 2PL protocol.

![[Lock-based Protocols-20231215213208633.webp]]

- In basic 2PL, for a transaction, when it needs to read and write the same element, an exclusive lock is taken. But in lock conversion 2PL, a shared lock is taken, since it can be upgraded (but this same case can lead to deadlock)

![[Guidelines to GATE-CS-20241109213835953.webp]]

- Deadlock can be dealt with by rolling back one of the transactions, but we cannot deal with irrecoverable schedule.

![[DBMS PYQs-20241021185655661.webp]]

- In deadlock handling, transaction respawns with old timestamp to avoid starvation, but in Time-stamp protocol, transaction respawns with new timestamp to get more priority.

- In 2PL protocol, the serializability order is decided at execution time. For time stamp protocol, the serializability order is already decided.

- By default, do not use thomas write rule.

- In timestamp protocol, the conflict operations must be in order of time stamp of transactions, which is not the same as conflict equivalent serial schedules. Those other CESS schedules which are not in the order of timestamps are not allowed by TSP scheduler.

---

## Guidelines to COA

- If a particular instruction is not possible in a processor (machine), then a program can be written as a sequence of primitive instructions from the instruction set that the processor can perform i.e. multiplication written as a series of addition.

![[Guidelines to GATE-CS-1797228749990.webp]]

- When there is no information on whether the memory is word or byte-addressable, byte-addressable is considered, eventhough if there is an information on word length.
- A memory is word-addressable, only if the word, "word-addressable" is mentioned.

![[Guidelines to GATE-CS-20241101163421493.webp|there is no information on addressability of main memory in this question]]

![[Guidelines to GATE-CS-1797499430493.webp]]

- CPU does not care whether the memory is byte or word-addressable. If a CPU is a 32-bit processor (word length is 32 bits), then it processes 32 bits in one go as a unit of data.
- CPU only generates the address, decoded by an address decoder.

- k-bit addressing = k-bits are required to uniquely identity each address.
- p-bit addressable = every p-bits has an address.

![[Guidelines to GATE-CS-1797411787345.webp]]

![[Guidelines to GATE-CS-1797412118618.webp]]
![[Guidelines to GATE-CS-1797412128591.webp]]

![[Guidelines to GATE-CS-1797412227504.webp]]

![[Guidelines to GATE-CS-1797413489216.webp]]

![[Guidelines to GATE-CS-20241030134650714.webp]]

![[Guidelines to GATE-CS-1797249972384.webp]]

- Endianness is a concept of CPU and needs a byte addressable memory (CPU can be word-addressable) and only for primitive data types of multi-bytes.

![[Main Memory-20240318115331778.webp]]

![[Guidelines to GATE-CS-1797412332564.webp]]

![[Guidelines to GATE-CS-1797412359454.webp]]

![[Guidelines to GATE-CS-1797412718062.webp]]

- read enable input is also called as output enable.

- Be careful with the notation of the pins.

![[Guidelines to GATE-CS-20241030193532252.webp]]

![[Guidelines to GATE-CS-1797413100043.webp]]

![[Guidelines to GATE-CS-1797417488503.webp]]

![[Guidelines to GATE-CS-1797417607517.webp]]

In interleaved memory organization, 
- consecutive words are stored in consecutive memory modules in low order interleaving.
- consecutive words are stored within the module in high order interleaving.

- Number of memory banks = number of vertical chips. Horizontal chips are not counted separately, since horizontally the cells are added and considered as one cell / memory address.

![[Guidelines to GATE-CS-1797432048122.webp|Number of banks = number of vertical levels]]

![[Guidelines to GATE-CS-1797412254079.webp]]

![[Guidelines to GATE-CS-1797435348154.webp]]

![[Guidelines to GATE-CS-1797435594305.webp]]
![[Guidelines to GATE-CS-1797435612407.webp]]

![[Guidelines to GATE-CS-1797435703000.webp]]

![[Guidelines to GATE-CS-1797435775807.webp]]

![[Guidelines to GATE-CS-1797435878171.webp]]

![[Guidelines to GATE-CS-1797436010759.webp]]
![[Guidelines to GATE-CS-1797436375529.webp]]

- Refer the [[Registers and Status Flags in CPU#Status Flags|6 flags]].

![[Guidelines to GATE-CS-1797437034841.webp]]

![[Guidelines to GATE-CS-1797487141457.webp]]

![[Guidelines to GATE-CS-1797487716699.webp]]

![[Guidelines to GATE-CS-1797487912357.webp]]

![[Guidelines to GATE-CS-1797488536271.webp]]

- stack based ISA uses its own separate stack from main memory for operations, not the stack from a running process.

![[Guidelines to GATE-CS-1797488940238.webp]]

![[Guidelines to GATE-CS-1797489193163.webp]]
![[Guidelines to GATE-CS-1797494042271.webp]]


![[Guidelines to GATE-CS-1797494156577.webp]]


![[Guidelines to GATE-CS-1797494235418.webp|Memory-Memory ISA]]

![[Guidelines to GATE-CS-1797494320090.webp]]

![[Guidelines to GATE-CS-1797494426970.webp]]

![[Guidelines to GATE-CS-1797494613420.webp]]

![[Guidelines to GATE-CS-1797495135168.webp]]
![[Guidelines to GATE-CS-1797495229676.webp]]

![[Guidelines to GATE-CS-1797495062407.webp]]
![[Guidelines to GATE-CS-1797495191582.webp]]


![[Guidelines to GATE-CS-1797497262212.webp]]

![[Guidelines to GATE-CS-1797497474931.webp]]
![[Guidelines to GATE-CS-1797497495053.webp]]

![[Guidelines to GATE-CS-1797498189447.webp]]

![[Guidelines to GATE-CS-1797499569308.webp]]

![[Guidelines to GATE-CS-1797499725827.webp]]

![[Guidelines to GATE-CS-1797500120305.webp]]

![[Guidelines to GATE-CS-1797500447304.webp|Quick verification with "number of encodings" method]]

![[Guidelines to GATE-CS-1797502089038.webp]]

![[Guidelines to GATE-CS-1797501018979.webp]]
![[Guidelines to GATE-CS-1797501026640.webp]]

- If the instruction size is larger than word size, then first fetch and decode the opcode and then again fetch the remaining part of the instruction and decode. The **opcode** tells how many addresses (operands) are needed form the instruction set.


![[Guidelines to GATE-CS-1797502563519.webp]]
![[Guidelines to GATE-CS-1797502587939.webp]]

- direct 'memory to memory' data transfer instructions are not possible.

![[Guidelines to GATE-CS-1797510770992.webp]]

- logical operations are applied bitwise.

![[Guidelines to GATE-CS-20241102191425658.webp|notation for control signals]]

![[Guidelines to GATE-CS-1797512802710.webp]]

![[Guidelines to GATE-CS-1797513360266.webp]]
![[Guidelines to GATE-CS-1797517482509.webp]]

![[Guidelines to GATE-CS-1797521536460.webp]]

![[Guidelines to GATE-CS-1797513328171.webp|CMP internally does non-destructive SUB]]

- Be careful with arithmetic shifts.
- to avoid confusion, perform shift and rotate operations step by step.

![[Guidelines to GATE-CS-1797514076118.webp]]

![[Guidelines to GATE-CS-1797514578353.webp]]
![[Guidelines to GATE-CS-1797514587983.webp]]

- take examples for operations on signed or unsigned data to figure out which shift works.

![[Guidelines to GATE-CS-1797515562868.webp|division by 2]]

![[Guidelines to GATE-CS-1797515833115.webp]]

![[Guidelines to GATE-CS-1797515939178.webp]]

- With rotate operatoins, we do not worry about sign bit.
- both shift and rotate operations affect the carry flag. In rotate without carry, CF is still affected without rotating through it.

![[Guidelines to GATE-CS-1797516313686.webp]]

![[Guidelines to GATE-CS-1797516412437.webp]]

![[Guidelines to GATE-CS-1797517010748.webp]]

![[Guidelines to GATE-CS-1797517162814.webp|how PC is updated in unconditional jump]]

![[Guidelines to GATE-CS-1797517306861.webp]]
![[Guidelines to GATE-CS-1797517332536.webp]]


- If a data path is given, look at it carefully and see how data travels through the data path. The same route cannot be used in the same cycle.

![[Guidelines to GATE-CS-1797529230041.webp]]

- If the question asks for if there is any hazard, just draw the cycle diagram of normal pipeline execution and see if any problem exists. Don't overdo the problem.
- Don't assume split phase by default. By default implementation is not split phase (the other one).


- If the starting address of an array is given, then use it to identify the block number of the starting block of the array in the main memory. The block offset can be used to identify the position of the first element of the array.
- The starting address of an array may be not be 0 in the main memory. So be careful.


---

## Guidelines to Operating Systems

### Process, Threads, Modes

- A process is a running program.

![[Guidelines to GATE-CS-1797140726890.webp]]

- Process control Block is a data structure.

![[Guidelines to GATE-CS-1797145302343.webp]]

![[Guidelines to GATE-CS-1797145426411.webp]]

- How to create a process?
	- Create space in the memory - `fork`
	- Load in the memory - `exec`

- `pid = 0` if a process is a child process
- `pid` is non-zero if a process is a parent process

![[Guidelines to GATE-CS-1797146843820.webp|fork-exec pair]]

- unwind the code in loops to understand fork execution and draw process graphs.
- wait() waits until the child process finishes before going for the statement below wait().

![[Guidelines to GATE-CS-20241024101745436.webp]]

![[Guidelines to GATE-CS-1797153328524.webp]]

![[Guidelines to GATE-CS-1797163351523.webp]]

![[Guidelines to GATE-CS-1797163393956.webp]]

![[Guidelines to GATE-CS-20241023135857439.webp]]
![[Guidelines to GATE-CS-20241023140150769.webp]]

![[Guidelines to GATE-CS-1797165067562.webp]]

![[Guidelines to GATE-CS-1797163596600.webp]]

![[Guidelines to GATE-CS-20241023153705018.webp]]
![[Guidelines to GATE-CS-20241023153711796.webp]]
![[Guidelines to GATE-CS-20241023154337350.webp]]

- Kernel knows about kernel level threads, but user level threads are nothing but processes to kernels.

![[Guidelines to GATE-CS-1797167240438.webp]]
![[Guidelines to GATE-CS-1797165610897.webp]]

![[Guidelines to GATE-CS-1797168639525.webp]]

![[Guidelines to GATE-CS-20241023165744711.webp|the context of "Transparent" here is working without their knowledge.]]

- In multithreading, the number of user level threads mapped onto kernel level threads are either equal or greater than the kernel level threads. There is NO **one to many** modeling or ULT to KLT, only one-one, many-one, many-many.

- Every process has user level stack and kernel level stack, because of use during two different modes, and both stacks are at different address spaces and different pages.

![[Guidelines to GATE-CS-1797170308271.webp]]

![[Guidelines to GATE-CS-1797178077330.webp]]

![[Guidelines to GATE-CS-1797175456954.webp]]
![[Guidelines to GATE-CS-1797175467785.webp]]


![[Guidelines to GATE-CS-1797175441744.webp]]


![[OS PYQs-1797176695103.webp|https://gateoverflow.in/1215/gate-cse-2007-question-17?show=331791#c331791]]

![[Guidelines to GATE-CS-1797176758583.webp]]

### Process Scheduling

- Any transaction between states is using a system call.


![[Guidelines to GATE-CS-20241024090159841.webp]]

- Do not forget to stop at each time unit for shortest time first scheduling algorithm.

- In scheduling, there is also an overhead for context switching, but is ignored while doing problems if not mentioned in the problem.
- Look carefully at the question, if they are asking for average or total waiting time.
- tie breaker condition for algorithms will be mentioned in the question.

- A process is running and another process arrives, when looking at the next process burst time to schedule it or not in pre-emptive scheduling (SRTF, LRTF), context switching **does not occur** there.
- Checking for pre-emption is not context switching. Do not get confused.
- the order of instructions (the order of operations in a process) cannot be scheduled differently. It has to be in the same order or else the computation is itself wrong.
- I/O overlapping will be mentioned in the question (there are many io devices in a computer but only one cpu in a uniprocessor computer).

- When a process is waiting for I/O, it is in waiting state, after I/O is over, it goes to the ready queue. It cannot quickly enter the running queue as other process might be running.
- Like transactions, the order of execution of instruction in each of the process will never change.

### Process Synchronization

![[Guidelines to GATE-CS-1797318201601.webp]]

![[Guidelines to GATE-CS-1797328521949.webp|systematic way to check for critical section]]

- Critical section problems questions are about checking whether the given code is satisfying the requirements or not, so **check all the possible inputs** for uninitialized shared variables.
- Look for semicolon at the end of while loops in critical section problems. 
- Initial setup of Bounded waiting is one process is in CS and one more process is in waiting area. Because this is essential to prove that the same process does not re-enter immediately while there are process waiting in the entry section. If there are no processes in the waiting area, then it can enter the CS.

![[Guidelines to GATE-CS-1797329549242.webp]]

- Even if there is no deadlock, progress might not be satisfied because progress depends on two conditions, but if progress is satisfied, then it is dead-lock free.

- In peterson's solution, whoever updates the 'favoured' at last, it lets the other person enter, preventing the deadlock.

![[Guidelines to GATE-CS-1797341454061.webp]]

- In a single processor system, processes cannot be parallely (overlapped) executed in concurrent execution, they can only be interleaved.
- In a multi-processor system, processes can be overlapped in concurrent execution as there are many processors. 

- waiting area is just one line of code in atomic instructions. So more than one process cannot be in waiting area.

![[Guidelines to GATE-CS-1797343917331.webp]]

![[Guidelines to GATE-CS-20241115084254322.webp]]

- Semaphore, by default is counting semaphore.

---
## Guidelines to Computer Networks

- Do not forget about network address and broadcast address, when a subnets are asked to divided, based on the number of hosts. No. of addresses = No. of host addresses + Network address + Broadcast address

- In old classful subnetting, the subnet containing the original network address (first subnet) and the subnet containing the original Direct Broadcast Address (last subnet) are not counted as usable subnets, because in those old routers, net mask cannot be passed, and they cannot identify/differentiate original network boundaries and subnetted networks' boundaries.

![[Guidelines to GATE-CS-1782751430594.webp]]

- In modern routing, once subnetting is done, the original network boundaries are vanished, and given to first and last subnets, so no need to subtract 2, in modern routing calculations.
- In 1993, CIDR (Classless Inter-Domain Routing) was introduced. Routers became smart enough to carry the subnet mask (like /21) with every routing packet. Because the mask tells the router exactly where the boundary lines are, the confusion disappeared completely. Today, we use all subnets without any issues.
- For a host outside of the network with subnet divisions, it is unaware of the subnetting, so it identifies either the network address or direct broadcast address normally. But within a network, its subnets are known and they operate accordingly.

![[Guidelines to GATE-CS-1787390644701.webp|Suppose the network 192.168.9.0/24 is classified into 4 subnets|836]]

- Inside the network, hosts are aware of the subnet boundaries, unlike some host from outside the network.

![[Guidelines to GATE-CS-1787390612509.webp]]


- While solving routing problems and if many of the addresses with netmask given are same, try to solve from the ones with longest netmask, since you are very likely to identify the solution sooner by eliminating the non-matching longest prefixes to find the matching one.

- Taking xor between two codes of same size, gives you the hamming distance between them.

![[Guidelines to GATE-CS-1787659202768.webp]]
$$\text{No error detected} \not\to \text{No error occurs}$$
- No error detected doesn't mean that there is no error for sure. A particular error detection method might not be able to detect an existing error.

$$\text{Error detected} \to \text{Error exists i.e something is wrong}$$
- Error detected means an error exists for sure.

![[Guidelines to GATE-CS-1784533805589.webp]]

![[Guidelines to GATE-CS-1784533751532.webp]]

- ***Single parity codes*** means even parity or odd parity codes, and their minimum hamming distance is 2.
- Hamming distance may not have to be uniform, that's why we do care about <mark class="hltr-cyan">minimum</mark> hamming distance.

![[Guidelines to GATE-CS-1784541146016.webp]]

- Correcting an error is different from detecting an error. Please make sure, you see the difference in the question. And also check whether the given noise channel make atmost $k$ errors or upto $k$ errors.

![[Guidelines to GATE-CS-1785656997898.webp]]
![[Guidelines to GATE-CS-1785656971023.webp]]

![[Guidelines to GATE-CS-1785658210532.webp]]

![[Guidelines to GATE-CS-1785740301413.webp]]


![[Guidelines to GATE-CS-1785764409488.webp]]


![[Guidelines to GATE-CS-1785930433185.webp]]

![[Guidelines to GATE-CS-1786345957779.webp]]


- CRC mathematics is done in $mod2$ arithmetic
- error detection with a CRC works by appending the CRC value to the bit sequence to make it a multiple of generator polynomial $G(x)$.


- Checksum is of [[Signed Binary Numbers#1's Complement Representation|1s complement]] arithmetic.

- Remember, while solving delay calculation problems, at each stage/router, the packets will *store, then forward* one after another, so parallel sendings won't happen. Only one packet will be trasmitted to a link at a given time $t$ because of Queuing delay.

![[Guidelines to GATE-CS-1786713345254.webp]]

- On problems regarding delays, check [[Delays in Networking|this]] once

- In questions where all the link bandwidths and transmission rate are uniform, trace and calculate the time taken by the **first packet** to reach the final destination, and *each* of the rest of the packets will take $t_{\text{propagation of last link}}$ to reach the final destination.

> [!NOTE] solving steps of [GATE CSE 2014 question 44](https://gateoverflow.in/2153/gate-cse-2012-question-44)
>![[Guidelines to GATE-CS-1786714203590.webp|]]


- In questions, where there are non-uniform trasmission and propagation delays, focus on the ***last packet's travel*** and you will get the answer.


---

## Guidelines to Discrete Mathematics

### Guidelines to Propositional Logic

![[Guidelines to GATE-CS-20250209230032980.webp]]

![[Guidelines to GATE-CS-20250209204339046.webp]]

- Implication is property and bi-implication is definition.

![[Guidelines to GATE-CS-20241214173210880.webp]]

- T and F are constant propositional expressions or propositional formulae and also logical connectives.

![[Guidelines to GATE-CS-20241214181910091.webp]]

- Every atomic proposition is a compound proposition, but not every compound proposition is an atomic proposition.

![[Guidelines to GATE-CS-20241215111853760.webp|All operators are right-associative|836]]

- $\alpha \leftrightarrow \beta \equiv (\alpha \rightarrow \beta) \land (\beta \rightarrow \alpha)$
- If two expressions $\alpha, \beta$ are equivalent then $\alpha \rightarrow \beta$ is a tautology and $\beta \rightarrow \alpha$ is a tautology.
- If a propositional formula $\alpha$ has $k$ propositions in it, then there are $2^k$ rows in the truth table of $\alpha$.
- Interpretation of a propositional formula is a row of its truth table i.e. a combination of truth values of propositions it is composed of.

- $\leftrightarrow$ is bi-implication and $\Leftrightarrow$ is logical equivalence.

![[Guidelines to GATE-CS-20240927182739123.webp]]
![[Guidelines to GATE-CS-1756290015810.webp]]
![[Guidelines to GATE-CS-20250104215254609.webp]]
![[Guidelines to GATE-CS-20250104221900706.webp]]
![[Guidelines to GATE-CS-20250106164346108.webp]]

- Do not apply the precedence of logical operators for english statements, instead understand the feeling of the english statements.

![[Guidelines to GATE-CS-20250106164824647.webp]]
![[Guidelines to GATE-CS-20250106164834452.webp]]

![[Guidelines to GATE-CS-20250216085746933.webp|Neither....nor|836]]

![[Guidelines to GATE-CS-20250216085850787.webp]]

![[Guidelines to GATE-CS-1794485366069.webp]]

![[Guidelines to GATE-CS-1790395499451.webp]]


- If P is not true, then Q will be true, or, P or Q i.e. $\neg P \to Q \equiv P \lor Q$

- Do not confuse with solving by-case method in logical equivalence. Just take one of the propositional variables and see what happens to the both the expressions for the variables' truth values.

![[Guidelines to GATE-CS-20240920225711275.webp]]

![[Guidelines to GATE-CS-20250104224952181.webp]]

- Implication is neither commutative nor associative.
- $a \rightarrow b \rightarrow (b \rightarrow c)$ can be treated as either,
	- $(a \rightarrow b) \rightarrow (b \rightarrow c)$ or
	- $a \rightarrow (\, b \rightarrow (b \rightarrow c) \,)$
	- $(a \rightarrow b) \rightarrow (b \rightarrow c) \not\equiv a \rightarrow (\, b \rightarrow (b \rightarrow c) \,)$
- If nothing is mentioned, then assume right associativity by default i.e. $a \rightarrow (\, b \rightarrow (b \rightarrow c) \,)$

- unless = if not = OR
- unless splits a compound proposition.

![[Guidelines to GATE-CS-20241216220734994.webp]]
![[Guidelines to GATE-CS-20250106171037000.webp]]

- For checking the validity of an argument, 
	- when premises are true, then conclusion have to be true.
	- when conclusion is false, then premises have to be false.
- To put it simply, $A_{1}, A_{2}, \cdots, A_{n} \to C$, in this $T \to F$ should not occur.
- For checking if a set of premises are consistent, then try to make it true at least once.

- If some propositional expression has been given, it has either of the two truth values. Look at an expression in an proposition point of view.
- In case of implications in a verification of tautology for a propositional expression, validity of argument method can be used.

![[Guidelines to GATE-CS-20240922123521612.webp]]

- If $p$ is a propositional variable, it can have either true or false as its truth value. So a propositional variable is necessarily a contingency.
- If you cannot comprehend something into a logical argument in case of propositional forumlae, just use the truth table and find counter examples and arrive at solutions.

![[Guidelines to GATE-CS-20240924100725280.webp]]

- Conjunctive normal form CNF = product of sums POS
- Disjunctive normal form DNF = sum of products SOP

- When asked to prove a logical equivalence, just go for by-case method. Its simple. Or prove that their bi-implication is a tautology.
- If the premises are contradictory (always evaluate to false), anything can be a conclusion.

![[Guidelines to GATE-CS-20241220135301150.webp]]
![[Guidelines to GATE-CS-20241220140229849.webp]]

- Whenever an implication $P \to Q$ is ***<mark style="background-color: #fff88f; color: black">given</mark>***, it means whenever $P$ is true, then $Q$ is true. Don't ovethink about the false case where P = T and Q = F. 

![[Guidelines to GATE-CS-1756462518106.webp|Rules of Inference|836]]


### Guidelines to First Order Logic

![[Guidelines to GATE-CS-20241217202525003.webp]]

- Domain in FOL is always non-empty, unless explicitly stated otherwise. Domain can be finite or infinite.
- In an FOL expression, all the variables have the same domain, unless explicitly stated otherwise.

- The elements of domain are also called as constant or object.
- Quantifiers cannot affect any propositions i.e. predicates with no predicate variables.
- The name of the free variable should not be changed, but the name of the bounded variable can be changed to avoid confusion.

![[Guidelines to GATE-CS-20240928122013459.webp|Precedence of operators|836]]

- For universal quantified statement to be false, you need a counter example. It is usually paired with $\rightarrow$
- For existential quantified statement to be true, you need a witness. It is usually paired with $\land$

![[Guidelines to GATE-CS-20241220162654821.webp]]

- some $p$ is $q$ $\equiv$ $\exists x\: (\,p(x) \land q(x)\,)$
- all $p$ are $q$ $\equiv$ $\forall x\: (\,p(x) \rightarrow q(x)\,)$

![[Guidelines to GATE-CS-1791697208258.webp]]

![[Guidelines to GATE-CS-20241231082647845.webp]]

![[Guidelines to GATE-CS-20240924232034926.webp]]

````col
```col-md
flexGrow=1
===
![[Guidelines to GATE-CS-20240924233015254.webp]]
```
```col-md
flexGrow=1
===
![[Guidelines to GATE-CS-20240924233031511.webp]]
```
````

- A bounded variable cannot be replaced by any value from the domain. A bounded variable is just a placeholder.

- Order of quantifiers does NOT matter if all the quantifiers are same, but it does matter in case of different quantifers.

![[Guidelines to GATE-CS-20241223223623784.webp]]

![[Guidelines to GATE-CS-20241224181509098.webp]]

![[Guidelines to GATE-CS-20241224184210675.webp]]

- For satisfiability of FOL expression, see if it can be made true, or else it is NOT satisfiable.
- For validity of FOL expression, see if it can be made false, or else it is valid.

- For logical equivalence of FOL expressions, check validity for both implications. 
- $\alpha \equiv \beta$ iff $(\alpha \rightarrow \beta)$ is valid and $(\beta \rightarrow \alpha)$ is valid.

- When confusions arise with nested quantifiers equality or validity, take a small finite domain $\{a, b, c\}$ and work on it, to avoid any confusions.

![[Guidelines to GATE-CS-1792604125814.webp]]

![[Guidelines to GATE-CS-20241228192301789.webp|Distributive property of quantifiers over logical connectives|836]]

- wff (well-framed (propositional) formula) is a proposition which has **no free** variables.

![[Guidelines to GATE-CS-20241230182726949.webp]]

![[Arguments in FOL-1792336335811.webp]]

- If there are commas in FOL expressions, then they mean scope. Refer [this](https://gateoverflow.in/3283/gate-it-2008-question-22) gate question
$$\forall x, \alpha \rightarrow (\exists y, \beta \rightarrow (\forall u, \exists v, y)) \equiv \forall x\,(\alpha \rightarrow \exists y \,(\beta \rightarrow (\forall u \,\exists v \,(y))))$$

![[Guidelines to GATE-CS-1792290950263.webp]]

![[Guidelines to GATE-CS-1792290973277.webp]]

- In FOL, for model and co-model interpretations, don't take empty domains. They cannot exist for empty domains.

- [Tautology in FOL - Deepak Poonia answer](https://gateoverflow.in/8259/gate-cse-2015-set-2-question-55?show=359457#a359457)

![[Guidelines to GATE-CS-1792590509524.webp]]

---
### Guidelines to Set Theory

#### Guidelines to Sets

- Membership operator is only used for a member of a set, and not for the subset of the set.
- Subset relationship is transitive.
- Infinity $\infty$ is never a member of any set. Its not even a number
- While building a set, do not forget the negative portion.
- The resultant of the operations on a set is again a set.

![[Guidelines to GATE-CS-20250102202905217.webp|cardinality of power sets|836]]

![[Guidelines to GATE-CS-20250101103944450.webp]]

![[Guidelines to GATE-CS-20250101104028129.webp]]

- Dont shade the sets, instead use numbers to represent each area in the venn diagram.

![[Guidelines to GATE-CS-20240830180026648.webp]]

- Mostly use venn diagrams to avoid confusion and time for set equality or subset proofs.
- Since identities are equalities, in case of doubt a venn-diagram can be helpful.

![[Guidelines to GATE-CS-20250101142718041.webp]]

- Venn diagrams are NOT helpful in powerset related identities. Only formal proof techniques are helpful.

![[Guidelines to GATE-CS-20250101161246660.webp]]

- Also make use of cardinality of powersets in case equality proofs involving powersets to check the answers solved using formal proof techniques.

- The complement of a set depends on its universal set. Keep that in mind.
- Universal set is similar to True and Empty set is similar to False in propositional logic.
- If two sets $A, B$ are disjoint iff $A \cap B = \phi$.
- Take a simple set to work on subsets and powersets to avoid confusion and also confirm the results using a non-simple set such as $S = \{ \phi \}$ 

![[Guidelines to GATE-CS-20240831160352865.webp]]

- The size of each n-tuple depends on the number of sets in the cross product.

![[Guidelines to GATE-CS-20250101194028085.webp]]
![[Guidelines to GATE-CS-20250101215106538.webp]]

- Cross product of sets is neither commutative nor associative.

#### Guidelines to Relations

![[Guidelines to GATE-CS-20250102220513179.webp]]

- To define relations on a set, it has to be non-empty. **Base set has to be non-empty**. Base set can be either finite or infinite but non-empty.
- Relation is **one way statement** and it is just a set of tuples of elements between set(s).
- Relation defined on a base set $A$ is a subset of the set $A \times A$ i.e. cross-product of the base set.
$$
R_{A} \subseteq A \times A
$$
- Be keen about the base set on which the relation is defined. The term *base set* is only when the relation is defined on the **same set**.
- Every relation on $A$ is a subset of $A$. Every subset of $A$ is a relation on $A$.

- Identity relation : every element is related to itself and nothing more.
- Universal relation : every element is related to itself and every other element i.e. $A \times A$

![[Guidelines to GATE-CS-20250102214544660.webp|Graph repr. of Relation on a set]]

![[Guidelines to GATE-CS-20250103101202291.webp]]

![[Guidelines to GATE-CS-20250103153033495.webp]]
![[Guidelines to GATE-CS-20250103170558086.webp]]

- It is better to use graph representation for checking out transitive relation to avoid any imaginary errors. Also do not confuse graph representation with Hasse diagrams in case of POR analysis, where transitive relations might look confusing.
- for transitive relation checking from graphs, please look at the self loops in case bi-directional arrows. you miss that every time.

![[Guidelines to GATE-CS-1793107106920.webp]]

- If a relation is symmetric but not reflexive, then the relation is also not transitive.
- If a relation is not symmetric, then it doesn't mean its either anti-symmetric or asymmetric.
$$
\text{Not symmetric} \not\rightarrow \text{anti-symmetric} \\
\text{Not symmetric} \not\rightarrow \text{asymmetric}
$$
![[Guidelines to GATE-CS-1792606020299.webp]]

- For general questions on relations, also consider evaluating empty relations $\{\phi\}$ and universal relations.

- Matrix representation of a relation is a good way to count the number of relations

![[Guidelines to GATE-CS-20240911211145784.webp|Every cell has 2 choices and there are $n^2$ cells i.e. $2^{n^2}$ relations]]

- A partition of a set is also a set and every member of a partition set is also a set.
- Each equivalence relation on a base set corresponds to a unique partition of the base set and vice versa.
- Within a equivalence class, every element is related to every other element.
- Counting the number of partitions of a base (i.e. number of equivalence relations on a base set) is a tedious task. It won't be asked in GATE. 
- Just stick with the manual method of counting the partitions for a base set for smaller numbers like 3, 4, 5, etc...

![[Guidelines to GATE-CS-20250105110212343.webp]]

> set-theory/lec30-32.pdf Pg. No. 46

> [!question] 
> ![[Guidelines to GATE-CS-20250105130728504.webp]]
> 
>> [!answer]-
>> ![[Guidelines to GATE-CS-20240902133833342.webp]]

- The set of all equivalence classes of $A$ is a partition of the base set $A$.
- Every partition of a set $A$ by a relation $R$ is a sub collection (subset) of $\mathcal{P}(A)$.
- By definition of refinement of partition, every partition is a refinement of itself. Don't forget to count the given partition as one of the refinements.
- Set of equivalence classes (partition) is a different set and the equivalent relation set is a different set.
- "$\pi_{i}$ refines $\pi_{j}$" means "$\pi_{i}$ is a refiniment of $\pi_{j}$".
- For two equivalence relations $R_{1}, R_{2}$ on set $A$, $R_{1}$ refines $R_{2}$ iff $R_{1} \subseteq R_{2}$ i.e. the partition $\pi_{1}$ corresponding to $R_{1}$ refines the partition $\pi_{2}$ corresponding to $R_{2}$.

- Do not every forget the reflexive cases in analysing relations i.e. **self loops**.

![[Guidelines to GATE-CS-20250105180013391.webp]]

- To define a *subset* or *superset* relation, the base set must contain <mark class="hltr-pink">only sets</mark> as members instead of simple elements. For example, Powerset of a set.
- There is no concept of 'levels' in Hasse diagram i.e. these two nodes are on the same level, there is no such concepts. Only upward paths are there in Hasse diagram.
- To check for a POR, also check a set with cardinality 1.
- Least and greatest elements are unique, whereas there can be more than one minimal and maximal elements in a POSET.
- If a subset has a least upper bound, then the upper bound of the set has one of the maximal elements.
- If a subset has a greatest lower bound, then the lower bound of the set has one of the minimal elements.

![[Guidelines to GATE-CS-20250106101151305.webp|Elements of a POSET]]

- If the lower bound and upper bound of a singleton set $\{a\}$ is discussed, then the element must also be included, since its also related to itself.

![[Guidelines to GATE-CS-20250107182702887.webp]]
![[Guidelines to GATE-CS-20250107182718271.webp]]
![[Guidelines to GATE-CS-20250107182724833.webp]]

- LUB and GLB exists for every two comparable elements in a poset. So LUB and GLB exist for every two elements in a toset.

![[Guidelines to GATE-CS-20250106113218374.webp]]
![[Guidelines to GATE-CS-20250106113337236.webp]]

- In every lattice, the following properties hold for every two elements, regardless of them being comparable or not comparable.

![[Guidelines to GATE-CS-20240908224115126.webp]]

![[Guidelines to GATE-CS-20250107191604750.webp]]
![[Guidelines to GATE-CS-20250107191622131.webp]]

- To check for sub-lattice of a lattice, just check for LUB, GLB of non-comparable elements.
- A single element base set is a lattice in which the only element is both the greatest and least element.
- A Complete lattice is a lattice in which every non-empty subset has a LUB and a GLB. Every finite lattice is complete and bounded.

- If $L$ is distributive, then for every element there are <mark style="background-color: #1EFF00; color: black">at most</mark> one complement.
- Every toset is a distributive lattice.
- The smallest non-distributive lattices are $M_{3}$ and $N_{5}$ lattice.

![[Guidelines to GATE-CS-1793374332265.webp]]

![[Guidelines to GATE-CS-20250109120125164.webp]]

#### Guidelines to Functions

- $f(x) =  \sqrt{ x }$ is a function and every perfect square has only one image.
- $\sqrt{ 25 } = 5 \not= -5$

![[Guidelines to GATE-CS-20250110175639374.webp]]
![[Guidelines to GATE-CS-20250110181558106.webp]]

![[Guidelines to GATE-CS-1793525109556.webp]]

![[Guidelines to GATE-CS-1793543182234.webp]]
![[Guidelines to GATE-CS-1793543225375.webp]]

### Guidelines to Group Theory

![[Guidelines to GATE-CS-1793596915059.webp]]

- $\#, \ast$ can be used to denote a random binary operation i.e. $a\#b$ or $a \ast b$
- A binary operation on a set $S$ is a function $f: S \times S \to S$
- For any algebraic structure, there can be only one identity element, and identity element is fixed for a set under an operation. It cannot change.
- To satisfy inverse property, every element in the base set should have an inverse. Look out for 0s, 1s, -1s, 2 and -2.
$$
a \# a^{-1} = a^{-1} \# a = e
$$
- Inverses always come in pairs i.e. $a^{-1} = b$ and $b^{-1} = a$
- For each element, inverse may or may not vary, but identity element doesn't vary for every element, its is fixed.
- Right identity element checks only $a \ast e_{r} = a$ is true or not for all $a$, and similarly for left identity element.
- To check abelian from cayley table, check if the matrix is symmetric.

![[Guidelines to GATE-CS-1793610580157.webp]]

![[Guidelines to GATE-CS-1793771294959.webp]]

![[Guidelines to GATE-CS-1793771487577.webp]]

![[Guidelines to GATE-CS-1793784990710.webp]]

![[Guidelines to GATE-CS-1793795573520.webp]]

![[Guidelines to GATE-CS-1793794682444.webp]]
![[Guidelines to GATE-CS-1793796106657.webp]]

- Additive module n operation is commutative and associative.
- $(\mathbb{Z}_{n}, \oplus_{n})$ is an abelian group.

![[Guidelines to GATE-CS-1793794660548.webp]]
![[Guidelines to GATE-CS-1793843380961.webp]]

![[Guidelines to GATE-CS-1793795617158.webp]]

![[Guidelines to GATE-CS-1793795658720.webp]]

![[Guidelines to GATE-CS-1793845492623.webp]]

![[Guidelines to GATE-CS-1793847297723.webp]]

![[Guidelines to GATE-CS-1793857402762.webp]]

![[Guidelines to GATE-CS-1793857718042.webp]]

![[Guidelines to GATE-CS-1793858408107.webp]]

- If there is no positive integer $n$ such that $a^n = e$, then the order of a is **infinite**.

![[Guidelines to GATE-CS-1793869021255.webp]]

![[Guidelines to GATE-CS-1793870573252.webp]]

![[Guidelines to GATE-CS-1793871671418.webp]]

- Order of an **element** needs the smallest positive integer $\mathbb{Z}^{+}$, but order of **generator** needs any integer $\mathbb{Z}$.

![[Guidelines to GATE-CS-1793872799049.webp]]
![[Guidelines to GATE-CS-1793872842592.webp]]

- If $(G, \ast)$ is a group and $g \in G$ is the generator element, then $\mid g \mid = \mid G \mid$ i.e. order of generator element is equal to the order of the group itself.

- Every cyclic group is abelian.

![[Guidelines to GATE-CS-1793878946557.webp]]

![[Guidelines to GATE-CS-1793880495523.webp]]

![[Guidelines to GATE-CS-1793881315855.webp]]
![[Guidelines to GATE-CS-1793887077090.webp]]
![[Guidelines to GATE-CS-1793902982472.webp]]

![[Guidelines to GATE-CS-1793902888217.webp]]

- If the order of an element $a$ is finite, then it means there exists a small positive integer $n$ such that $a^n = e$ i.e. it forms the smallest subgroup containing the element $a$ i.e. $\langle a \rangle$
	- Why its guaranteed to be a sub-group? the sub-group will contain $a$ and $e$, (since the order of a is finite).

![[Guidelines to GATE-CS-1793968572141.webp]]
![[Guidelines to GATE-CS-1793968583992.webp]]
![[Guidelines to GATE-CS-1793969023650.webp]]

![[Guidelines to GATE-CS-1794029697662.webp]]
![[Guidelines to GATE-CS-1794029711276.webp]]


### Guidelines to Combinatronics

- By default, repetition is allowed in numbers and strings.
- If two objects are distinct or distinguishable, there is no need to count who goes first.

![[Guidelines to GATE-CS-20250126094526618.webp]]

![[Guidelines to GATE-CS-20250123000040735.webp]]

![[Guidelines to GATE-CS-1794121454566.webp]]

- In case of counting by cases, make sure the cases (sets) are mutually exclusive (avoids overcounting) and exhaustive (avoids undercounting).

![[Guidelines to GATE-CS-1794120251328.webp]]

![[Guidelines to GATE-CS-20250128205743075.webp]]
![[Guidelines to GATE-CS-20250128205752575.webp]]

![[Guidelines to GATE-CS-1794133309656.webp]]

![[Guidelines to GATE-CS-1794133284859.webp]]

- Take care of the extreme conditions first in arrangement.
- permutation decreases with repeated elements.
- Order does not matter for cards in (poker) hand. Just select some $r$ cards out of 52 cards, don't permute them in hand.

![[Guidelines to GATE-CS-1794226332637.webp|Results in Overcounting]]

![[Guidelines to GATE-CS-1794226385227.webp]]

- When atleast cases go on for a larger number on the upper limit, consider subtraction rule (total - atmost cases)

![[Guidelines to GATE-CS-1794227627203.webp]]

![[Guidelines to GATE-CS-1794227643932.webp]]

![[Guidelines to GATE-CS-1794297675075.webp|Removing the permutations of the same objects]]

![[Guidelines to GATE-CS-1794300951860.webp]]

![[Guidelines to GATE-CS-1794302114051.webp]]

![[Guidelines to GATE-CS-1794303888900.webp]]

![[Guidelines to GATE-CS-1794304074470.webp]]

![[Guidelines to GATE-CS-1794304089346.webp]]

![[Guidelines to GATE-CS-1794303995257.webp]]

- Within a box, the order of the objects does not matter.

![[Guidelines to GATE-CS-1794313905479.webp]]
![[Guidelines to GATE-CS-1794313921745.webp]]

- Don't shuffle (permute) the position of the boxes in DODB and IODB, since it will overcount the cases.

![[Guidelines to GATE-CS-1794318294688.webp]]

- Make sure the total number of objects distributed is equal to n in DODB i.e. $n_{1} + n_{2} + \cdots n_{r} = n$

![[Guidelines to GATE-CS-1794314448468.webp]]

![[Guidelines to GATE-CS-1794314528065.webp|This is just a notation]]

![[Guidelines to GATE-CS-1794317910986.webp|No restrictions on the distribution]]

- Before applying the star-bar, ==🔴make sure to remove the restrictions==. Each box must have atleast 0 i.e. $x_{i} \ge 0$

![[Guidelines to GATE-CS-1794381050781.webp]]

- Beware of chained IODB template, where tasks have to be performed one after another.

![[Guidelines to GATE-CS-1794381175702.webp]]

![[Guidelines to GATE-CS-1794381215094.webp]]

![[Guidelines to GATE-CS-1794381251936.webp]]

![[Guidelines to GATE-CS-1794381270923.webp]]

![[Guidelines to GATE-CS-1794395085661.webp]]

![[Guidelines to GATE-CS-1794394995513.webp]]

![[Guidelines to GATE-CS-1794395030782.webp]]

![[Guidelines to GATE-CS-1794395186452.webp]]

- Make sure to follow the rule that there is no 0 allowed to any boxes in integer composition.

![[Guidelines to GATE-CS-1794401675938.webp]]

- Monotonically increasing means strictly increasing.

![[Guidelines to GATE-CS-1794401935866.webp]]

![[Guidelines to GATE-CS-1794413382595.webp]]

![[Guidelines to GATE-CS-1794406218402.webp]]

- In each distribution, the boxes are still identical, so the repeated valued boxes's permutations are removed with division.

![[Guidelines to GATE-CS-1794412165229.webp]]

![[Guidelines to GATE-CS-1794413354263.webp]]

![[Guidelines to GATE-CS-1794419977227.webp]]

![[Guidelines to GATE-CS-1794421083113.webp]]

- Integer composition is an ordered one, but integer partition is unordered.

![[Guidelines to GATE-CS-1794421095155.webp]]

![[Guidelines to GATE-CS-1794485366069.webp]]

![[Guidelines to GATE-CS-1794486034363.webp]]

![[Guidelines to GATE-CS-1794486050607.webp]]

![[Guidelines to GATE-CS-1794491386066.webp]]
![[Guidelines to GATE-CS-1794491414895.webp]]
![[Guidelines to GATE-CS-1794491454647.webp]]
![[Guidelines to GATE-CS-1794491596542.webp]]
![[Guidelines to GATE-CS-1794492713700.webp]]
![[Guidelines to GATE-CS-1794499455518.webp]]
![[Guidelines to GATE-CS-1794499465001.webp]]
![[Guidelines to GATE-CS-1794500353670.webp]]

![[Guidelines to GATE-CS-1794500293138.webp]]

- In functions, elements of domain are considered as objects and elements of co-domain are considered as boxes, since domain elements are mapped to co-domain elements.
- Number of relations between two sets $A$ and $B$ is $2^{|A| . |B|}$ (refer lec-05-08A.pdf pg. no. 97)

![[Guidelines to GATE-CS-1794503750726.webp]]

![[Guidelines to GATE-CS-1794503928137.webp]]

![[Guidelines to GATE-CS-1794546636534.webp]]

1. If the negation of the claim is possible, then a counter example for the claim is found, hence the claim is false.
2. If there is no possibility for the negation of the claim, then the claim is guaranteed.

![[Guidelines to GATE-CS-1794546626566.webp]]

![[Guidelines to GATE-CS-1794548491198.webp]]

![[Guidelines to GATE-CS-1794562352130.webp]]

![[Guidelines to GATE-CS-1794549195127.webp]]
![[Guidelines to GATE-CS-1794570089546.webp]]

![[Guidelines to GATE-CS-1794571792277.webp]]

![[Guidelines to GATE-CS-1794572237075.webp]]

- In case of grid problems, every path can be considered as a unique sequence of the 2 directions allowed, and each path always has exactly the sum of number of rows and number of columns i.e. Downs D and Rights R.

![[Guidelines to GATE-CS-1794618741277.webp]]

![[Guidelines to GATE-CS-1794618771520.webp]]

- For solving recurrence relations, 
	- solve the **base cases first** and a few next to them to understand the recurrence.
	- Solving the base cases lets you eliminate certain options.

![[Guidelines to GATE-CS-1751809033231.webp]]

- In generating functions, we only care about the co-efficients of $x^k$ only which is $a_{k}$ and not about $x$ itself.

![[Guidelines to GATE-CS-1794649618005.webp]]

- the positions of the co-efficients start from 0 for both the sequence and the series.

![[Guidelines to GATE-CS-1794649631325.webp]]

- If the given sequence is finite, then consider the trailing zeroes and make it infinite to consider for power series generating functions.

![[Guidelines to GATE-CS-1794649892105.webp]]
![[Guidelines to GATE-CS-1794650083666.webp]]

![[Guidelines to GATE-CS-1794650814820.webp]]

![[Guidelines to GATE-CS-1794651147404.webp|Sum of finite GP series]]

![[Guidelines to GATE-CS-1794651183553.webp]]

![[Guidelines to GATE-CS-1794651424205.webp|Sum of an infinite geometric progression]]

![[Guidelines to GATE-CS-1794651557926.webp]]

- This ordinary generation function (power-series) will be in the form of an AGP.
- Perform $G - r \,G$ to get the formula or the answer for the sum of the generating function.

![[Guidelines to GATE-CS-1794654837317.webp]]

![[Guidelines to GATE-CS-1794654989641.webp]]

- Substitute value of $x=0$ only when finding the co-efficients after differentiating.

![[Guidelines to GATE-CS-1794655011172.webp|Finding co-efficient of the series using differentiation]]

- If the closed form of a gen. function is given, open it and expand if possible, to get the co-efficients.

> [!important]
> Don't do differentiation in the exam. Its not needed to find the answer for generating functions.

- Note the difference between an infinite GP with trailing 1s and a finite GP with trailing 0s.

![[Guidelines to GATE-CS-1794667105436.webp]]
![[Guidelines to GATE-CS-1794667079277.webp]]

![[Guidelines to GATE-CS-1794675774853.webp]]
![[Guidelines to GATE-CS-1794675801538.webp]]

In case of finite AGP, apply the $S-rS$ procedure.

![[Guidelines to GATE-CS-1794676051397.webp]]

- In the AGP, first term should be noted properly

![[Guidelines to GATE-CS-1794678057278.webp|first term of AGP, AP, and GP]]

- GP's $r$ must be 1, and $a$ can be different for AP, so as to apply the formula for the infinite AGP.

![[Guidelines to GATE-CS-1794678246772.webp|0 is added to the front so we get the desired format]]

- Binomial co-efficient application of **formula** is the same whether $n$ is a natural number of a real number.

| Binomial Theorem                              | Extended Binomial Theorem                     |
| --------------------------------------------- | --------------------------------------------- |
| ![[Guidelines to GATE-CS-1794715004645.webp]] | ![[Guidelines to GATE-CS-1794715025978.webp]] |
| ![[Guidelines to GATE-CS-1794715266187.webp]] | ![[Guidelines to GATE-CS-1794715200403.webp]] |

![[Guidelines to GATE-CS-1794714025668.webp]]

- $n_{C_{0}} = 1$ in all the cases, since there is only one way to pick no objects.

![[Guidelines to GATE-CS-1794715438419.webp]]

![[Guidelines to GATE-CS-1794715475186.webp]]

- If its $(a + b)^{n}$, where $n \in \mathbb{R}$, then try to make it become in the $\left( 1 + \frac{b}{a} \right)^{n}$ format.

![[Guidelines to GATE-CS-1794717322206.webp]]

- $n$ is taken as $+n$ on RHS, leaving out the negative sign.


### Guidelines to Graph Theory

- **Bi-partite** graphs have so many results and theorems attached to almost every concept, so always think of whether a given graph might be bi-partite as well.
- **Star graph** $K_{1, n}$ can be used as a counter example to prove many cases, so always think of it once.
- Also check for cases with **connected and disconnected** 

![[Guidelines to GATE-CS-1752802606340.webp]]

- there is no well-defined formula for counting graphs on unlabelled n vertices, have to count step by step, so large values won't be asked.

- do not forget the isolated vertex (degree 0 vertex)
- By default, assume the given graph is simple graph. If the graph is not simple (contains self loops), it will be mentioned in the question.

![[Guidelines to GATE-CS-1796544992159.webp]]

![[Guidelines to GATE-CS-1796548341516.webp]]

![[Guidelines to GATE-CS-1796548501986.webp]]

![[Guidelines to GATE-CS-1795958507290.webp]]

![[Guidelines to GATE-CS-1796016422920.webp]]

![[Guidelines to GATE-CS-1796016711485.webp]]

![[Guidelines to GATE-CS-1795962204933.webp]]

- There is no degree concept for directed graphs, so instead of summation of degress, we separately count in-degrees and out-degrees.

![[Guidelines to GATE-CS-1795962323942.webp]]

![[Guidelines to GATE-CS-1796039251238.webp]]

![[Guidelines to GATE-CS-1795962713591.webp]]

![[Guidelines to GATE-CS-1795962823102.webp]]

- Distance = shortest path between two vertices
- Diameter = the maximum of all distances (maximum of all shortest path)

![[Guidelines to GATE-CS-1796041691952.webp]]

#### Graph Isomorphism and Complement

- Graph isomorphism questions are done by elimination of options by ruling out the graphs with different graph invariant values, and not the other way around. Don't go hunting down the isomorphic graph, simply delete the options which are not isomorphic.

![[Guidelines to GATE-CS-1747223203132.webp]]


![[Guidelines to GATE-CS-1796046515636.webp]]

- The complement of a disconnected graph is always connected. 
- The complement of a connected graph is either connected or disconnected.

![[Guidelines to GATE-CS-1796046619230.webp]]

![[Guidelines to GATE-CS-1796046739983.webp]]
![[Guidelines to GATE-CS-1796049340000.webp]]
#### Bipartite Graphs

![[Guidelines to GATE-CS-1796105844093.webp]]

![[Guidelines to GATE-CS-1796106616848.webp]]

![[Guidelines to GATE-CS-1796106873083.webp]]

![[Guidelines to GATE-CS-1796107769504.webp]]

![[Guidelines to GATE-CS-1796107854100.webp]]

#### Trees and Rooted Trees

![[Guidelines to GATE-CS-1796108441821.webp]]

![[Guidelines to GATE-CS-1796108463909.webp]]

![[Guidelines to GATE-CS-1796128096963.webp]]

![[Guidelines to GATE-CS-1796128915852.webp]]

![[Guidelines to GATE-CS-1796370104739.webp]]

![[Guidelines to GATE-CS-1796128935134.webp]]

![[Guidelines to GATE-CS-1796131033905.webp]]

![[Guidelines to GATE-CS-1796133573701.webp]]

- Height vs Depth in a rooted tree.

![[Guidelines to GATE-CS-1747498266960.webp]]


> [!analogy] 
> Height vs Depth in a rooted tree "Someone from bottom looks up and the person at the height looks down"
> 
> ![[Guidelines to GATE-CS-1796134246156.webp]]
> 
> Children are always one level above from their parents.
> Root is at level 0

![[Guidelines to GATE-CS-1796135996342.webp|Look for the context of Tree whether its a free tree or rooted tree]]

![[Guidelines to GATE-CS-1796138365016.webp]]

![[Guidelines to GATE-CS-1796141489672.webp]]
![[Guidelines to GATE-CS-1796141500334.webp]]
![[Guidelines to GATE-CS-1796141647480.webp]]

![[Guidelines to GATE-CS-1796142802369.webp]]

- Each non null pointer in a node can be considered as an outgoing edge.

![[Guidelines to GATE-CS-1796211524705.webp]]

- Ancestors/descendents of a node include the node as well, and only proper ancestors/ proper descendants of a node doesn't include the note itself.

#### Planar Graph

![[Guidelines to GATE-CS-1796220363247.webp]]

- But the degree of each face may change with each planar representation of a planar graph, but the summation of degree of faces will always be twice the number of edges.

![[Guidelines to GATE-CS-1796220966909.webp]]

![[Guidelines to GATE-CS-1796221894914.webp]]

![[Guidelines to GATE-CS-1796221912444.webp]]

![[Guidelines to GATE-CS-1796223913414.webp]]
![[Guidelines to GATE-CS-1796223866550.webp]]

![[Guidelines to GATE-CS-1796224251466.webp]]
![[Guidelines to GATE-CS-1796224376093.webp]]

![[Guidelines to GATE-CS-1796229462273.webp]]

![[Guidelines to GATE-CS-1796229498232.webp|Smallest graphs which are non-planar]]

![[Guidelines to GATE-CS-1796287099493.webp]]

#### Graph Coloring

![[Guidelines to GATE-CS-1796268991961.webp]]

- If a graph $G$ is $k$-colorable, then $\chi(G) \le k$.

![[Guidelines to GATE-CS-1796272538449.webp]]

![[Guidelines to GATE-CS-1796271632642.webp]]

![[Guidelines to GATE-CS-1796272557287.webp]]

![[Guidelines to GATE-CS-1796272832262.webp]]

![[Guidelines to GATE-CS-1796276642871.webp]]

![[Guidelines to GATE-CS-1796277085006.webp]]

![[Guidelines to GATE-CS-1796277153159.webp]]

![[Guidelines to GATE-CS-1796282220036.webp]]

![[Guidelines to GATE-CS-1796282164691.webp]]
![[Guidelines to GATE-CS-1796282172816.webp]]

![[Guidelines to GATE-CS-1796490089016.webp]]

![[Guidelines to GATE-CS-1796403787383.webp]]

![[Guidelines to GATE-CS-1796404746681.webp]]

![[Guidelines to GATE-CS-1796404920640.webp]]

![[Guidelines to GATE-CS-1796405686732.webp]]

#### Havel Hakimi Algorithm

![[Guidelines to GATE-CS-1796283920561.webp]]

![[Guidelines to GATE-CS-1796285130031.webp]]

![[Guidelines to GATE-CS-1747589220229.webp|Be careful with english wordings and meaning]]

#### Clique Independent Vertex Cover Edge Cover Matching

- Look for the unfair and fair cases, when looking for minimum and maximum number of something.

![[Guidelines to GATE-CS-1747475923185.webp]]

![[Guidelines to GATE-CS-1796291239919.webp]]

![[Guidelines to GATE-CS-1796291411348.webp]]

![[Guidelines to GATE-CS-1748090986510.webp]]

![[Guidelines to GATE-CS-1796292009045.webp]]
![[Guidelines to GATE-CS-1796292024607.webp]]

![[Guidelines to GATE-CS-1796298309292.webp]]

![[Guidelines to GATE-CS-1796298443361.webp]]

![[Guidelines to GATE-CS-1796298595621.webp]]

![[Guidelines to GATE-CS-1796379431209.webp]]

![[Guidelines to GATE-CS-1796394303276.webp]]

![[Guidelines to GATE-CS-1796394609019.webp]]

![[Guidelines to GATE-CS-1796394826067.webp]]

![[Guidelines to GATE-CS-1796304327873.webp]]

![[Guidelines to GATE-CS-1796304519265.webp|$\alpha + \beta = \,\mid V \mid$]]

![[Guidelines to GATE-CS-1796302416169.webp|Each edge covers two vertices, and every vertex must be covered]]



![[Guidelines to GATE-CS-1796308135776.webp]]

![[Guidelines to GATE-CS-1796317618307.webp]]

![[Guidelines to GATE-CS-1796563493717.webp]]

![[Guidelines to GATE-CS-1796401107904.webp]]
![[Guidelines to GATE-CS-1796400893765.webp]]

![[Guidelines to GATE-CS-1796401163374.webp]]

![[Guidelines to GATE-CS-1796369371548.webp]]

![[Guidelines to GATE-CS-1796579369945.webp]]

![[Guidelines to GATE-CS-1796573541754.webp]]

> [!important]
> Empty matching set is also a matching, since there is no violation for a matching set.

![[Guidelines to GATE-CS-1796402026012.webp]]
![[Guidelines to GATE-CS-1796402033570.webp]]
![[Guidelines to GATE-CS-1796491522544.webp]]
![[Guidelines to GATE-CS-1796402040786.webp]]


#### Connectivity

![[Guidelines to GATE-CS-1796491027778.webp]]

- A cut edge can only be an acyclic edge.

![[Guidelines to GATE-CS-1796529773365.webp]]
![[Guidelines to GATE-CS-1796529783113.webp]]

![[Guidelines to GATE-CS-1796529870685.webp]]
![[Guidelines to GATE-CS-1796529887766.webp]]

![[Guidelines to GATE-CS-1796533324686.webp]]

![[Guidelines to GATE-CS-1796534101328.webp]]

![[Guidelines to GATE-CS-1796533401262.webp]]

- connectivity number $\kappa$ of a connected graph tells what is the minimum number of vertices needed to disconnect the connected graph.

![[Guidelines to GATE-CS-1796533880323.webp]]
![[Guidelines to GATE-CS-1796533860656.webp]]

![[Guidelines to GATE-CS-1796535266932.webp]]
![[Guidelines to GATE-CS-1796537127860.webp]]

![[Guidelines to GATE-CS-1796534203752.webp]]

![[Guidelines to GATE-CS-1796538469361.webp]]
![[Guidelines to GATE-CS-1796538482874.webp]]

![[Guidelines to GATE-CS-1796539015101.webp]]

![[Guidelines to GATE-CS-1796539445520.webp]]

![[Guidelines to GATE-CS-1796543152403.webp]]

![[Guidelines to GATE-CS-1796543651935.webp]]

![[Guidelines to GATE-CS-1796543757620.webp]]
![[Guidelines to GATE-CS-1796543768084.webp]]

#### Euler and Hamiltoninan Graphs

![[Guidelines to GATE-CS-1796551362844.webp]]
![[Guidelines to GATE-CS-1796551371403.webp]]

![[Guidelines to GATE-CS-1796551607505.webp]]

![[Guidelines to GATE-CS-1796552496376.webp]]

![[Guidelines to GATE-CS-1796552628143.webp]]

![[Guidelines to GATE-CS-1796552502872.webp]]

![[Guidelines to GATE-CS-1796552924434.webp]]

![[Guidelines to GATE-CS-1796553120712.webp]]

![[Guidelines to GATE-CS-1796553550626.webp]]

![[Guidelines to GATE-CS-1796558271869.webp]]

![[Guidelines to GATE-CS-1796553612694.webp]]

![[Guidelines to GATE-CS-1796553587653.webp]]

![[Guidelines to GATE-CS-1796558412578.webp]]

![[Guidelines to GATE-CS-1796558574266.webp]]

![[Guidelines to GATE-CS-1796558614417.webp]]

![[Guidelines to GATE-CS-1796562143181.webp]]

![[Guidelines to GATE-CS-1796562971251.webp]]

![[Guidelines to GATE-CS-1796554227910.webp]]

![[Guidelines to GATE-CS-1796559154334.webp]]


#### Adjacency Matrix

![[Guidelines to GATE-CS-1751027255363.webp]]


![[Guidelines to GATE-CS-1751306897723.webp]]
![[Guidelines to GATE-CS-1751306907305.webp]]
![[Guidelines to GATE-CS-1751306916371.webp]]

---
## Guidelines to TOC

### Guidelines to Finite Automata and Regular Languages

- For any alphabet $\Sigma$, $\lambda \not\in \Sigma$ and $\lambda \in \Sigma^\ast$ and $\lambda \not \in \Sigma^+$

- $\epsilon$ is a palindromic string

![[Guidelines to GATE-CS-1794743453295.webp]]

- For analysis questions on Kleene star and Kleene Plus on languages always check these two languages,
	1. $L = \{\lambda\}$
	2. $L = \{\}$

- For any language $L$,
	1. $L^0 = \{\lambda\}$ (by definition)
	2. $\lambda \in L$ iff $\lambda \in L^+$
	3. $\lambda \not\in L$ iff $\lambda \not\in L^+$
	4. $L^+ = L^\ast - \{ \lambda \}$ iff $\lambda \not\in L$
	5. $\phi^0 = \{ \epsilon \}$ i.e. empty language

- To check if a string belongs to closure of a language or not, see for which exponentiation of the language does the string belongs to.

- In TOC, powers are by-default $n\ge 0$
- Look carefully at what actually the input symbol is.

![[Guidelines to GATE-CS-20240915224039804.webp]]

- Whenever you see a language and want to construct a mathematical model, first figure out the states, inputs and transitions, it will be easier to arrive at the correct DFA, NFA or whatever. Just don't blindly draw circles and keep thinking.

- Do not forget the transitions of the dead state and the final state when drawing the diagrams.
- For a machine, it only accepts certain strings that are part of its language. So don't confuse it with going to $L^\ast$ or $L^+$.

- For a regular language $L$, every DFA is a refinement of the minimal DFA for $L$ i.e. Minimal DFA is the coarsest DFA.

- For construction of DFA, NFA
	- go step by step
	- for each state, look for each symbol where it goes

- Product automata does not guarantee minimal DFA.

![[Guidelines to GATE-CS-1794808943602.webp]]
![[Guidelines to GATE-CS-1746986025390.webp]]

![[Guidelines to GATE-CS-1794809071502.webp]]

![[Guidelines to GATE-CS-1794809922265.webp]]

- In a FA, $\delta(q_{i}, \epsilon) = q_{i}$ i.e. nothing to read on an empty tape.

![[Guidelines to GATE-CS-1794812026017.webp]]
![[Guidelines to GATE-CS-1794812163509.webp|Input symbols must be the same $\Sigma$]]

- The same $M_{1} \times M_{2}$ can be used for all union, intersection, difference, symmetric difference of languages.
- Product automata is commutative, since these are just languages are binary operands.

![[Guidelines to GATE-CS-1794815652892.webp|Transition in $M_1 \times M_2$]]

- When there is no information on what operation is needed for a product automata, by default, the assumption is language **intersection**.

- Use option elimination for identifying DFA for a given language.

![[Guidelines to GATE-CS-1747070801909.webp]]


![[Guidelines to GATE-CS-1794831567117.webp]]

![[Guidelines to GATE-CS-1794827691637.webp]]

![[Guidelines to GATE-CS-1794827702005.webp]]

![[Guidelines to GATE-CS-1794829479078.webp|State equivalence is transitive]]

- Minimial DFA doesn't contain any pair of equivalent states, that's why minimal DFA is unique for a regular language $L$

![[Guidelines to GATE-CS-1794836100371.webp]]

![[Guidelines to GATE-CS-1794840952679.webp]]

![[Guidelines to GATE-CS-1747156049974.webp]]

![[Guidelines to GATE-CS-1747328401728.webp]]

![[Guidelines to GATE-CS-1795013358090.webp|NFA is not deterministic]]

- In both NFA and DFA, only extended transition function can specify a string in its definition. But in NFA, null move can be specified on a transition, but that $\epsilon$ must not be confused with an empty string.

![[Guidelines to GATE-CS-1795015211946.webp]]

![[Guidelines to GATE-CS-1795015263072.webp|Lecture 41|355]]

> [!important] Transition vs Extended Transition in NFA
> $\delta(q, a)$ : Here $a$ is just a symbol and can make only one move. It cannot consider a null move for this transition, if a move on symbol $a$ from state $q$ is already defined. i.e. **JUST ONE MOVE**
> $\delta^\ast(q, a)$ : Here $a \equiv \epsilon a \equiv a \epsilon \equiv \epsilon a \epsilon$ is a string and all the null transitions defined can be considered. i.e. **A SERIES OF MOVES BECAUSE OF EXTENDED TRANSITION**

![[Guidelines to GATE-CS-1795076768493.webp]]

![[Guidelines to GATE-CS-1795015237843.webp|700]]

- In an NFA, $\delta(q, \epsilon)$ is defined only when there is a null transition defined for that state $q$, or else, it will be an empty set.

![[Guidelines to GATE-CS-1795071885604.webp]]

- $\delta(q_{0}, \epsilon) = {q_{1}}$ and $\delta(q_{3}, \epsilon) = \{  \} = \phi$

![[Guidelines to GATE-CS-1795015317178.webp]]
![[Guidelines to GATE-CS-1795053828336.webp]]

![[Guidelines to GATE-CS-1795057259514.webp]]
$$
\text{Null-closure} (q) = \delta^\ast (q, \epsilon)
$$
![[Guidelines to GATE-CS-1795066616322.webp|$\epsilon$-closure of multiple states]]

- Method to find out the extended transition for a string in an NFA. This method is also used for the subset construction algorithm. (for those null moves in the diagram, perform $\epsilon$-closure)

![[Guidelines to GATE-CS-1756040424810.webp]]

- During conversion from NFA to DFA,for each symbol, follow the transition with an empty symbol $\epsilon$

![[Guidelines to GATE-CS-1747503839151.webp]]

- Only in the $\epsilon$-steps in the above method, there will be null-closure (multiple steps), but for symbol steps it will be an edge function (only one step).

![[Guidelines to GATE-CS-1795149053930.webp]]

- In NFA to DFA conversion problems, try to understand the language itself and create the minimal DFA. But if you cannot understand the langauge, then convert NFA to DFA using the algorithm and get the result.

- Using subset construction algorithm, from an NFA we will get an equivalent DFA with at most $\le 2^n$ states, so the unique minimal DFA will be always $\le 2^n$ states. An equivalent DFA for an NFA of $n$ states can be of any number of finite states (probably constructed by some other algorithm or by adding many unreachable states).

![[Guidelines to GATE-CS-1795149226953.webp]]

![[Guidelines to GATE-CS-1795150881945.webp]]

![[Guidelines to GATE-CS-1795152270964.webp]]

![[Guidelines to GATE-CS-1795153787521.webp]]
![[Guidelines to GATE-CS-1795153876377.webp]]

- When building the regex for an automata, ignore the dead states as those strings won't be there in the language.

- variable power $(r^n)$ for regular expressions is not allowed.

![[Guidelines to GATE-CS-1747576337125.webp]]


![[Guidelines to GATE-CS-1747835225341.webp]]

![[Guidelines to GATE-CS-1747835075082.webp]]

![[Guidelines to GATE-CS-1749133238702.webp]]

- there can be infinite number of regular expressions (DFAs) for a given regular language, but every regular expression (DFAs) expresses a unique regular language.

![[Guidelines to GATE-CS-1756201479900.webp]]
![[Guidelines to GATE-CS-1795246140063.webp]]

![[Guidelines to GATE-CS-1756202673969.webp]]
![[Guidelines to GATE-CS-1795252401753.webp]]


- Factors that can independently repeat can be put together in union and closure, but whereas the ones that cannot independently repeat cannot be put together in a union and closure.

![[Error Journal for GATE CS-1795178501884.webp]]

- $0$ and $10$ CANNOT repeat independently, since it might produce a string such as $10000$ containing $100$.
- $1$ and $10$ CAN be repeated independently, since any of their sequence can produce $100$.

![[Guidelines to GATE-CS-1756203121519.webp]]

![[Guidelines to GATE-CS-1795264569631.webp]]

![[Guidelines to GATE-CS-1795267093223.webp]]

![[Guidelines to GATE-CS-1795268382132.webp]]

![[Guidelines to GATE-CS-1795337280558.webp]]

![[Guidelines to GATE-CS-1747988047228.webp]]

![[Guidelines to GATE-CS-1795358912777.webp]]

![[Guidelines to GATE-CS-1748004320047.webp]]

- Every regular language satisfies Pumping lemma.

![[Guidelines to GATE-CS-1748532669869.webp]]

- Pumping lemma is used to prove non-regularity of languages.

![[Guidelines to GATE-CS-1748590390738.webp]]

- If PL is satisfied, then $L$ can be regular or non-regular.
- If PL is not satisfied, then $L$ is non-regular.

- Look for minimum pumping length greater than the minimum string length in the language.

- Number of states in DFA (n) works as a pumping length.

![[Guidelines to GATE-CS-1748597473581.webp]]

![[Guidelines to GATE-CS-1748762771676.webp]]

- In Myhill Nerode theorem, the equivalence classes are of sets of pairwise equivalent sets.
- If there is an infinite set of pairwise distinguishable strings, then there are infinite number of equivalence classes for that language i.e. non-regular language. 
- If no such infinite set of pairwise distinguishable strings can be formed, then the language is regular.

![[Guidelines to GATE-CS-1749059309317.webp]]
![[Guidelines to GATE-CS-1756729904031.webp]]
![[Guidelines to GATE-CS-1750134249372.webp]]

### Guidelines to CFG, Grammars, PDA

- When deriving a string from production rules, the substituition has to be one variable at a time.

![[Guidelines to GATE-CS-1749112548553.webp]]

- Only right linear grammer can be converted to NFA or vice versa.

![[Guidelines to GATE-CS-1749116732105.webp]]

- Always think recursively, when analysing CFGs.

- While analyzing the language of a CFG, we can just simplify or remove confusing productions and by compensating them.
![[Guidelines to GATE-CS-1757774600441.webp]]

![[Guidelines to GATE-CS-1757699537181.webp]]

![[Guidelines to GATE-CS-1758111850231.webp]]

- Ambiguity is defined for grammars, and not for languages.

![[Guidelines to GATE-CS-1751113721189.webp]]

- In a push down automata, only one input symbol can be read from the input symbol and only the top of the stack can be read(popped) from the infinite stack. But, a string of symbols can be pushed into the stack in reverse.

![[Guidelines to GATE-CS-1749374886431.webp]]

- If the set of final states is given, then the given PDA is PDA with final state acceptance.

![[Guidelines to GATE-CS-1750053015066.webp]]


- Identification of DCFLs

![[Guidelines to GATE-CS-1750076866917.webp]]


- Identification of CFLs

![[Guidelines to GATE-CS-1750149906966.webp]]


![[Guidelines to GATE-CS-1750159169989.webp]]

![[Guidelines to GATE-CS-1750160982286.webp]]


![[Guidelines to GATE-CS-1750167441981.webp]]

### Guidelines to Closure of Languages

![[Guidelines to GATE-CS-1750218151717.webp]]


## Guidelines to Compiler Design

![[Guidelines to GATE-CS-1751037366997.webp]]

![[Guidelines to GATE-CS-1751047466734.webp]]

![[Guidelines to GATE-CS-1751047917863.webp]]

![[Guidelines to GATE-CS-1751114761397.webp]]

![[Guidelines to GATE-CS-1751124593785.webp]]


## Guidelines to Calculus


![[Guidelines to GATE-CS-1753015210177.webp|$H(3- x)$ example]]

## Guidelines to Linear Algebra

- If a set of $m$ vectors are picked from a vector space $\mathbb{R}^n$, where (m > n), then there can be atmost n LI vectors in that set (from 0 to n). There cannot be more than n LI vectors. Any additional vectors more than n vectors will always be linearly dependent on those LI vectors.
- There can be cases, where the picked vectors are all just linearly dependent vectors and there are no or not sufficient LI vectors. 

> [!NOTE] LI vectors cannot produce other LI vectors.
> LI vectors can only generate Linearly depenedent vectors on them.
> If LI vectors generate other LI vectors, it doesn't make any sense.

- If $k$ Linearly independent vectors from vector space $\mathbb{R}^n$, where $k \lt n$, are picked to form a set of $k$ vectors, then these $k$ LI vectors cannot produce more ($\gt k$) linearly **independent** vectors.
- But those $k$ LI vectors can generate more linearly dependent vectors.
- Only $n$ LI vectors have to be picked from $\mathbb{R}^n$ to span (fill) the complete vector space.

- If there are m equations and n unknowns, then the matrix is $A_{m \times n}$ i.e. n vectors from $\mathbb{R}^m$ space.

![[Guidelines to GATE-CS-1796473793390.webp]]


![[Guidelines to GATE-CS-1796474838213.webp]]
![[Guidelines to GATE-CS-1796474849548.webp]]

![[Guidelines to GATE-CS-1796475774069.webp]]

- Nullity = dimension of null space = no of free variables

![[Guidelines to GATE-CS-1796475912149.webp]]

$(A. B)^T = B^T . A^T$
$I^n = I$


Solutions of Ax = 0 and Ax = b differ by a constant vector

![[Gaussian Elimination-1743937714912.webp]]

![[Guidelines to GATE-CS-1796476029932.webp|Two points are different, one talks about nullity and the other talks about rank]]

![[Guidelines to GATE-CS-1796478250239.webp]]

![[Guidelines to GATE-CS-1796804939814.webp]]

- Refer [[Determinants#Axioms of Determinants|Axioms of determinants]] once

![[Guidelines to GATE-CS-1796626980916.webp]]

![[Guidelines to GATE-CS-1796630710857.webp]]

- Take a look at [[Determinants#Inverse of Matrices|inverses]] once.
- $C_{ij}$ does not depend on the element $a_{ij}$.
- Adjoint of a matrix $A$ is the transpose of its co-factor element matrix.

![[Guidelines to GATE-CS-1796632575677.webp]]
![[Guidelines to GATE-CS-1796656559431.webp]]


![[Guidelines to GATE-CS-1796723992180.webp]]

![[Guidelines to GATE-CS-1796806925015.webp]]

![[Guidelines to GATE-CS-1796744588973.webp]]


![[Guidelines to GATE-CS-1796745425106.webp]]

![[Guidelines to GATE-CS-1796744641360.webp]]

![[Guidelines to GATE-CS-1796745357072.webp]]

- Each matrix of order $n \times n$ can have at most $n$ eigen values (either distinct or repeating).

![[Guidelines to GATE-CS-1796745480291.webp]]

- For symmetric matrices, overall, you will get exactly $n$ LI eigen vectors even if eigen values repeat. For repeating eigen values, the number of LI eigen vectors will be same as its arithmetic multiplicity (AM).

![[Guidelines to GATE-CS-1796818640610.webp]]

![[Guidelines to GATE-CS-1796745854625.webp]]

![[Guidelines to GATE-CS-1796747014736.webp]]

- Matrices $A$ and $A - \lambda I$ are different.

- Only in case of $\lambda = 0$, we can say anything about rank interms of eigen values, since $\mid A - \lambda I \mid = 0$ becomes $\mid A \mid = 0$ and we get to know that matrix $A$ itself is singular and rank (A) $\lt n$

![[Guidelines to GATE-CS-1796808392523.webp]]

![[Guidelines to GATE-CS-1796809068293.webp]]

- If $\mid A \mid \not= 0$, then the columns are linearly independent, since there is no eigen value 0, and if $\mid A \mid = 0$, then the columns are linearly dependent, since if 2 columns are same, then the determinant is 0.

- If you know that $\mid A \mid \not= 0$, then you can straight away say that rank (A) = n, but if you know that $\mid A \mid = 0$, then you need to know GM corresponding to $\lambda = 0$ to know know the nullity, and then so on rank.

- The solution for $Ax = 0$ becomes the eigen vector for when the eigen value is $\lambda = 0$.

![[Guidelines to GATE-CS-1796820784201.webp]]

- It doesn't mean, all the eigen values of AB and BA are same, but only the non-zero eigen values. 
- The number of zero eigen values depend on the order of AB and BA.

![[Guidelines to GATE-CS-1796821021986.webp]]

![[Guidelines to GATE-CS-1796821688257.webp]]

![[Guidelines to GATE-CS-1796818702777.webp]]
![[Guidelines to GATE-CS-1796818713687.webp]]

![[Guidelines to GATE-CS-1796823138504.webp]]

- For the matrix $A^k$, the eigen value is $\lambda^k$ and $x$ is the eigen vector.
- Eigen vectors doesn't change in all these cases.

![[Guidelines to GATE-CS-1796823411603.webp]]

- Substitute $\lambda$ in place of $A$, (opposite of CH theorem)

![[Guidelines to GATE-CS-1796823684751.webp]]

![[Guidelines to GATE-CS-1796823662689.webp]]

- A matrix is diagonalizable iff if it has $n$ LI eigen vectors.

- Look at [[LU Decomposition]] once, for easy shortcut summary.
- For LU decomposition of a matrix $A$, it should be reduced to a row echelon form $U$ without interchanging any rows.

![[Guidelines to GATE-CS-1796887164462.webp]]
![[Guidelines to GATE-CS-1796887326949.webp]]

![[Guidelines to GATE-CS-1796887420971.webp]]

![[Guidelines to GATE-CS-1796887614316.webp]]

![[Guidelines to GATE-CS-1796887674610.webp]]

![[Guidelines to GATE-CS-1796887928049.webp]]

The diagonal elements has to be all 0s, because the matrix has to be flipped over the principal diagonal.

![[Guidelines to GATE-CS-1796887904711.webp]]

![[Guidelines to GATE-CS-1796888478486.webp]]

![[Guidelines to GATE-CS-1796888561789.webp]]

![[Guidelines to GATE-CS-1796889159214.webp|Orthogonal vectors]]

![[Guidelines to GATE-CS-1796889180703.webp|Orthonormal vectors]]

![[Guidelines to GATE-CS-1796890963953.webp]]
![[Guidelines to GATE-CS-1796891173779.webp]]
![[Guidelines to GATE-CS-1796894435824.webp]]

![[Guidelines to GATE-CS-1796895232320.webp]]
![[Guidelines to GATE-CS-1796895259800.webp]]



## Guidelines to Aptitude



![[Guidelines to GATE-CS-20250106204408153.webp|remainders when divided by 7]]