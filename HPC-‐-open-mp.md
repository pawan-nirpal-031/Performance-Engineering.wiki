Welcome to the Performance-Engineering wiki!
  // default num of threads for this program if no num_threads() specified for
  // any parallel reigon, num_threads() can be specified for a parallel reigon
  // and different parallel reigons can have different numbers of threads
  // working on it.
  // atomic is silightly faster than critical section based thread sync, as most
    // architectures have it in ISA itself, if no target specific atomic inst is
    // available in ISA, then compiler will fall back to generating code based on
    // critical section. The reason this code in not within for loop is due to the
    // fact that atomics or cs based thread sync introduces serial execution to the
    // code, and it will have a performance penalty for each loop iteration, in some
    // cases we might not use omp as well, that being said we can use a thread local
    // variable and finally after looping is done in data space by multiple threads,
    // it can be consolidated, assuming the opreation is associative, like sums and
    // products.


omp parallel for :
syntax :
    #pragma omp parallel for {
        for(<work>;<work>;<work>){
            <stmts>
        }
    }

things to take care of (Programmer responsiblity):
    1) omp parallel for should not be used with data dependencies or when lhs
and rhs of any computation might alais, it could introduce data hazard. for ex :
c[i] = a[i] + c[i-1], this has loop carried dependence. Hence omp parallel for
can not be used.

    2) Threads should not write to shared data space without using thread sync,
like atomic or critical section.

    3) in parallel for construct no allocation of jobs required manually, omp
does it by default.

    4) Threads will join at the end of for loop. Spwan at the beginning.

Data sharing : Reduction (only (commutative and associative) opreations allowed for reduction where order does not matter)
example : summation of arrays is a common operation. 
Syntax : 
    #pragma omp parallel for reduction (+: <var>)
    for(<work>;<work>;<work>){
        <var> += <data_space>
    }
    
    
    so what is the use of this? is it the same as omp parallel for? Yes and No. 
    This reduction opreation with parallel for loops auto reduction, using the reduction <var> 
    say summing of 1000 elements of an array into reduction variable sum with 10 threads, it does allocation of 100 elements per thread and a thread local variable holds the summation result and instead of collecting the final output in variable sum linearly, it collets in the tree format. And adds the subtree computations using omp parallel constructs, As follows. Which is faster and more efficent for larger data space sizes. 

    s0  s1  s2  s3  s4  s5  s6  s7  s8  s9
      s01     s23     s45     s67     s89 
          s0123           s4567     s89 
                s01234567       s89
                       s0123456789