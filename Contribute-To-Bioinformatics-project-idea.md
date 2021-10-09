# Thoughts / 5 Sept 2021
Being unable to continue the work on Angelina Reader (LVU no longer teaches at PhysMech), I'm searching for a new topic to explore.

What I want:
- Mathematics. The topic should include a decent amount of algebra, statistics, and possibly ML
- Programming. There should be algorithms, maybe distributed programming, GPUs
- Relevance. The results need to be applied somewhere.

# Ideas / 5 Sept 2021

1. Speed up an existing algorithm / a group of algorithms (in R+BioConductor / Python+BioPython) by finding bottlenecks & trying to remove/mitigate.
1. Choose a language that is gaining popularity among bioinformaticians and implement some algorithms/tools there

# Links

## Speeding up

1. [Rewriting R code in C++ / Advanced R](https://adv-r.hadley.nz/rcpp.html). We may turn R functions into *inline C++* as well as `sourceCpp` (+ special comments in R). <be>
<details>
    <summary>Quotes</summary>

> NB: If you run this code, you’ll notice that meanC() is much faster than the built-in `mean()`. This is because it trades numerical accuracy for speed.

ℹ️ So my research may include considering where I need a more or less accurate estimate (not only in R).
> `var()`. Read about the approaches you can take on Wikipedia. Whenever implementing a numerical algorithm, it’s always good to check what is already known about the problem.

Well said!
> You can put R functions in an object of type `Function`
</details>

2. Found on GitHub [searching](https://github.com/search?q=rcpp) for `rcpp` (TODO: if I return to this topic, investigate further)
<details>
    <summary>The list of links with comments</summary>
    <br>

   1. [mlpack](https://cloud.r-project.org/web/packages/mlpack/index.html) (and the [repository](https://github.com/mlpack/mlpack/tree/master/src/mlpack/bindings/R)) - made on Google Summer of Code 2020, latest commit Aug 2. This is not a separate project, but *bindings for R* within the base C++ project.
   1. [rcpp Sequential Monte Carlo](https://github.com/rcppsmc/rcppsmc) (515 CRAN downloads / month, latest commit Sept 3)
   1. [RcppArmadillo](https://github.com/RcppCore/RcppArmadillo) -- a support for C++ Matlab(TM)-like linear algebra library "Armadillo" (590K downloads/month, latest commit August 2021)
   1. [RcppEigen](https://github.com/RcppCore/RcppEigen) -- a support for C++ `Eigen` (398K downloads/month)
   1. [Rcpp](https://github.com/RcppCore/Rcpp) - the source for Rcpp (+ [issues](https://github.com/RcppCore/Rcpp/issues), [example of contribution](https://github.com/RcppCore/Rcpp/pull/1139)); [Rcpp11](https://github.com/Rcpp11/Rcpp11) - a support for C++11
   1. [RcppParallel](https://github.com/RcppCore/RcppParallel) -- `parallelFor`, `parallelReduce`
   1. [Rcpp Gallery](https://gallery.rcpp.org/) - articles & examples on Rcpp
   1. [RcppRoll](https://github.com/kevinushey/RcppRoll) -- popular functions (mean, median...) written in C++ (latest commit: June 2021). ℹ️ what if just switching to these may reduce some bottlenecks? This doesn't even require rewriting code in C++

</details>

3. [Performance / Advanced R](http://adv-r.had.co.nz/Performance.html): Profiling/microbenchmarking; why R is slow; implementation: "The design of the R language limits its maximum theoretical performance, but GNU-R is currently nowhere near that maximum"; "...parts of R that are currently slow but could, with some effort, be made faster"; new implementations of R ("there are some exciting new implementations of R").
> One of the most important approaches that pqR, Renjin, FastR, and Riposte are exploring is the idea of deferred evaluation. As Justin Talbot, the author of Riposte, points out: “for long vectors, R’s execution is completely memory bound. It spends almost all of its time reading and writing vector intermediates to memory”.
4. Googling for "Speeding up Python with Cython": [Speeding Up Python with Cython](https://code.tutsplus.com/tutorials/speeding-python-with-cython--cms-29557). ℹ️ what if I do this with `semopy`? Also, keep in mind: there is an implementation of the Cholesky decomposition for GPU
5. Other languages:

<details>
    <summary>The list of links with comments</summary>
    <br>

- [Why scientists are turning to Rust? Nature](https://www.nature.com/articles/d41586-020-03382-2) (December 2, 2020)
> “This is huge data,” he says. “So that needs to be as fast as possible.” But that power comes at a cost: the Rust learning curve is steep.

> Rust’s model uses rules to assign each piece of memory to a single owner and enforce who can access it. Code that violates those rules never gets the chance to crash — it won’t compile.

> Unlike the many compilers and ancillary utilities that programmers use to build C code, Rustaceans can use a single tool, called Cargo, to compile Rust code, run tests, auto-generate documentation, upload a package to a repository and more. It also downloads and installs third-party packages automatically.

> There are Rust plug-ins for popular development environments, such as Microsoft’s Visual Studio Code and JetBrains’ IntelliJ

> Rust edged out C to take the top spot.

- [Julia: come for the syntax, stay for the speed](https://www.nature.com/articles/d41586-019-02310-3) (Nature, 30 July 2019)
</details>

6. Summary of Python profiling tools: [part1](http://pramodkumbhar.com/2019/05/summary-of-python-profiling-tools-part-i/) (pramodkumbhar, 2019)

Unread links:

<details>
<summary>Languages and Bioinformatics</summary>

1. [Bioinformatics and languages - what you need to know!](https://bioinformaticsreview.com/20190714/bioinformatics-and-programming-languages-what-do-you-need-to-know/) (2019)
1. [The tower of bioinformatics babel](https://www.iqt.org/the-tower-of-bioinformatics-babel/) (March 29 2021)
1. [Seq: a high-performance language for bioinformatics](https://dl.acm.org/doi/10.1145/3360551) (ACM digital library / Oct 2019)
1. [Seq - A language for bioinformatics](https://news.ycombinator.com/item?id=22107510) (Hacker News / Jan 1 2020)
1. [A comparison of common languages for bioinformatics](https://www.researchgate.net/publication/5600272_A_comparison_of_common_programming_languages_used_in_bioinformatics/figures?lo=1) (ResearchGate / Feb 2008)

</details>

<details>
<summary>Speeding up R; high performance computing</summary>

- [High performance computing with applications in R](https://statmath.wu.ac.at/~schwendinger/HPC/HPC.pdf) (PDF slides)
- [Introduction to High-Performance Computing with R](https://dirk.eddelbuettel.com/papers/useR2010hpcTutorial.pdf) (PDF slides / 2010)
- [Empowering R with high performance computing resources for Big Data analytics](https://www.researchgate.net/publication/303543659_Empowering_R_with_High_Performance_Computing_Resources_for_Big_Data_Analytics) (ResearchGate, July 2016)
- [CRAN task: High-performance and parallel computing with R](https://cran.r-project.org/web/views/HighPerformanceComputing.html) (CRAN / May 27 2021)
- [Python in HPC](https://www.futurelearn.com/courses/python-in-hpc) (the on-line course). Also: [tasks (GitHub)](https://github.com/csc-training/hpc-python)
- [Java in the High Performance Computing arena: Research, practice and experience](https://www.sciencedirect.com/science/article/pii/S0167642311001420) (Elsevier / 2013)
- [Mixing C and Java in the High Performance Computing](https://www.mitre.org/publications/technical-papers/mixing-c-and-java-for-high-performance-computing) (the MITRE corporation / Sept 2013)
- [High-Performance Computing](https://www.researchgate.net/publication/312515199_High-Performance_Computing) (ResearchGate / Dec 2017)
- [Modern C++ for HPC](https://www.exascaleproject.org/wp-content/uploads/2017/05/C-For-HPC-2019-06-121.pdf) (PDF slides / 2019)

</details>

## Semopy

[Open Issues](https://gitlab.com/georgy.m/semopy/-/issues?scope=all&state=opened)

[Downloads Statistics](https://pypistats.org/packages/semopy)

[SemoBay](https://github.com/iganna/semobay)

Googling [Semopy](https://www.google.com/search?q=semopy&sxsrf=AOaemvLrk40dQq1QCIwVGe0HCShOY-KU_A:1630835883033&ei=q5Q0YdG1AdqDxc8Po8e0wAs&start=50&sa=N&ved=2ahUKEwiRt_qLyefyAhXaQfEDHaMjDbg4KBDy0wN6BAgBEEQ&biw=1600&bih=790)
<details>
<summary>Links. Unread</summary>

- [Georgy Meshcheryakov](https://scholar.google.com/citations?user=dUsQhHYAAAAJ&hl=en) (Google Scholar profile)
- [Structural Equation modelling with Semopy](https://medium.com/@nimmimohandas1985/structural-equation-modelling-with-semopy-e6759f3f614b) (Medium / Sep 3, 2020)
> Actually Semopy now has an option to visualize the results! :) -How can I find it? ...Is there a way to run repeated measures/multilevel model using semopy? (in comments)
- [Analysis and visualisation of SEM using Python SEMOPY](https://cr-c.medium.com/analysis-and-visualisation-of-sem-using-python-semopy-structural-equation-modeling-bd6c3f463e33) (Medium / Dec 3, 2020) (no comments)
- [How can I get standardized factor loadings with the semopy package in python?](https://stackoverflow.com/questions/64246063/how-can-i-get-standardized-factor-loadings-with-the-semopy-package-in-python) (StackOverflow / Nov 2020, answered, but not accepted)
- [semopy - old repository](https://bitbucket.org/herrberg/semopy/src/master/) (BitBucket)
- [Thread](https://twitter.com/rogierk/status/1172227590398140417) (Twitter, 2019, 10 retweets, + comments)
> However, I suspect it will be hard (in the near future at least) to replace the community contributing to lavaan and semtools, on packages as well as in support (eg the google group https://groups.google.com/forum/#!msg/lavaan/LDTrUmHGgDw/iBlyx3ZyAgAJ)
- [Semopy Visualization](https://github.com/LobbyBoy-Dray/semopy-visualization/blob/master/visualization.py) (GitHub / Oct 8 2019)
- [Difference between manifest and observed variables](https://stats.stackexchange.com/questions/484900/difference-between-manifest-and-observed-variables) (StackExchange / Aug 28 2020)
> I agree that this is confusing (from comments)
- [Is there any package for SEM using Python?](https://www.quora.com/Is-there-any-package-for-structural-equation-modeling-SEM-using-Python) (Quora / Aug 1, 2019)
> There is a new package called semopy. It compares favorably with lavaan and is full-featured, but it is designed to be used in Python, so it is much more efficient.
- [semopy - Python Package Health Score](https://snyk.io/advisor/python/semopy) ⚠️ `TODO` Show to Gerorii
- Patents (in Russian): [2740798](https://new.fips.ru/registers-doc-view/fips_servlet?DB=RUPAT&DocNumber=2740798&TypeFile=html) (STU), [2729364](https://new.fips.ru/registers-doc-view/fips_servlet?DB=RUPAT&DocNumber=2729364&TypeFile=html) (Soy Complex); [summary of the project](https://fcpir.ru/upload/iblock/7aa/stageSummary_corebofs000080000lu49b9qv5ar3vj8.pdf)
- []()
- []()

</details>

<details>
<summary>SEM</summary>

- [Principles and Practice of Structural Equation Modelling](http://repositorii.urindo.ac.id/repository2/files/original/b82f02562dfda5b0847b54046b85128bd7a5836a.pdf) (book, 2016, 554 pp)
- Found on VK:
   - [Video in Russian](https://vk.com/video-17111943_160099862)
   - [Генетика алкогольной зависимости + SEM](https://pcr.news/novosti/genetika-alkogolnoy-zavisimosti-i-antisotsialnogo-povedeniya/)
- Found on YouTube:
   - [What is SEM and what can we use it for? (2016, 200+ k views)](https://youtu.be/eKkESdyMG9w)
     > SEM is not a single technique, it is an integration of measurement theory from psychology, ..., path analysis from epidemiology, simultaneous modelling from econometrics. <...> It is not fixed in stone at this point of time.
   - [SEM (in 5 minutes + applications)](https://youtu.be/0p7fKJE4Hz0) - very inspiring
- [GW-SEM documentation](https://jpritikin.github.io/gwsem/StandardGWAS.html) (+ toy examples of data!!!)
- []()
- []()
- []()

</details>

`TODO` a separate page for SEM
