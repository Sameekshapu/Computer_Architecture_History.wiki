**Welcome to the Computer_Architecture_History wiki!**
**MEASURING PERFORMANCE**

*Performance Observation*
* ENIAC was to be 1000 times faster than the Harvard Mark-I
* IBM Stretch (7030) was to be 100 times faster than the fastest computer then in existence.
* The original measure of performance was the time required to perform an individual operation, such as addition.

What is Average instruction execution time?

Time for each instruction * weight in the mix
 
* Since instruction sets were similar,this was a more precise comparison than add times. 
* From average instruction execution time, then, it was only a small step to MIPS.
* MIPS had the virtue of being easy to understand; hence, it grew in popularity.

**THE QUEST FOR AN AVERAGE PROGRAM**

As processors were becoming more sophisticated and relied on memory hierarchies and pipelining, a single execution time for each instruction no longer existed; neither execution time nor MIPS, therefore, could be calculated from the instruction mix and the manual.

Lets look into the Benchmarks 


**MEASURING PERFORMANCE**

Performance Observation
* ENIAC was to be 1000 times faster than the Harvard Mark-I
* IBM Stretch (7030) was to be 100 time faster than the fastest computer then in existence.
* The original measure of performance was the time required to perform an individual operation, such as addition.


What is Average instruction execution time?

Time for each instruction * weight in the mix
 

* Since instruction sets were similar, this was a more precise comparison than add times.
* From average instruction execution time, then, it was only a small step to MIPS. 
* MIPS had the virtue of being easy to understand; hence, it grew in
  popularity.

**THE QUEST FOR AN AVERAGE PROGRAM**

As processors were becoming more sophisticated and relied on memory hierarchies and pipelining, a single execution time 
for each instruction no longer existed; neither execution time nor MIPS, therefore, could be calculated from the instruction mix and the manual.

Lets look into the Benchmarks 

![CA drawio](https://github.com/Sameekshapu/Computer_Architecture_History/assets/109358747/9a2df81b-ad75-4712-98e3-dc59dffd76b8)

Figure : some of the Benchmarks and its uses

GOOD TO KNOW ABOUT KERNELS

Kernel  : Kernels are small, time-
intensive pieces from real programs that are extracted and then

used as benchmarks.

Best examples 
Livermore Loops and Linpack.

* Livermore Loops consist of a series of 21 small loop fragments.
* Linpack consists of a portion of a linear algebra subroutine package.

Why Kernels ? 
* Kernels isolates the performance of individual features of a computer and to explain the reasons for differences in
  the performance of real programs.
* Because scientific applications often use small pieces of code that execute for a long time,
  characterizing performance with kernels is most popular in this application class.


**PERFORMANCE EVALUATION**

What is SPEC?
* SPEC is a group formed for the performance evaluation in 1988, by the representative companies such as Apollo/ Hewlett-
  Packard, DEC, MIPS, and Sun.

**HISTORY OF SPEC**

*SPEC89* : Contained six floating-point benchmarks but only four integer benchmarks. 
Calculating a single summary measurement using the geometric mean of execution times normalized to a VAX-11/780 meant that this measure
favored computers with strong floating-point performance.

*SPEC92* : dropped matrix300, and provided separate means (SPEC INT and SPECFP) for integer and floating-point programs. In addition, the SPECbase measure, which disallows program-specific optimization flags, was added to provide users with a performance measurement that would more  closely match what they might experience on their own programs.


*SPEC95* :Added some new integer and floating-point benchmarks, as well as removing some benchmarks that suffered from flaws or had running times that had become too small given the factor of 20 or more performance improvement since the first SPEC release.changed the base computer for normalization to a Sun SPARCStation 10/40, since operating versions of the original base computer were becoming difficult to find!

*SPEC2006* : Most recent SPEC, all floating-point programs in SPEC2006 are new, and for integer programs just two are from SPEC2000, one from SPEC95, none from SPEC92, and one from SPEC89. The sole survivor from SPEC89 is the gcc compiler.

In 2008, SPEC provided benchmark sets for graphics, high-performance scientific computing, object-oriented computing, file systems, Web servers and clients, Java,engineering CAD applications, and power.

**A HALF-CENTUARY PROGRESS**

It’s good to know the dramatic changes that have occurred in just over 50 years  👍




After adjusting for inflation, price/performance has improved by almost 100 billion in 55 years,
or about 58% per year. Another way to say it is we’ve seen a factor of 10,000 improvement in cost and a factor of 10,000,000
improvement in performance.

**THE GROWTH OF EMBEDDED COMPUTING**

*The Fact*

* The best-selling processor in the world remains an 8-bit micro controller used in cars, some home appliances, and other simple applications.
* For many years, the dominant use of embedded processors was for industrial control applications, and although this use continued to grow,     the processors tended to be very cheap and the performance relatively low.
* To evaluate performance, the embedded community was inspired by SPEC to create the Embedded Microprocessor Benchmark Consortium (EEMBC). 
* Started in 1997, it consists of a collection of kernels organized into suites that address different portions of the embedded industry. They  announced the second generation of these benchmarks in 2007.



