To ask:
- Why does the documentation say it used only managed memory, when the code actually uses both managed and non-managed?
- From profile: what are the small cuda kernels with lots of small data transfers called between the big kernel calls? Are those the ones that we want to optimise or just the big kernel?
- What to do with the tests that don't run: modify build to not build them with the wrong options, merge it to upstream....?
- What are the correct config + execution options for benchmarking (MPI partitioning, number of threads... `--grid` and `--mpi`)
- tursa is GPU only - we're burning GPU time to look at CPUs!
- What's the feeling about introducing some linting over the code (clang-format)?  