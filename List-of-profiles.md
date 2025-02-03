More details, including some semi-failed muProf profiles, in [issue #4](https://github.com/UCL-ARC/Grid/issues/4)
# nsys
- `/home/dp208/dp208/dc-gree5/RAC16/ed_test/grid_test_202410/Grid/build/tests/sp2n/test01.nsys-rep`
- 16x16x16x32 grid, 8 GPU threads, nvtx: `/home/dp208/dp208/shared/RAC16/mg_test/gd_tursa-gnucuda_seq-008_sp2n-16.16.16.32-1.1.1.1_nsys_test02/build/tests/sp2n/mg_test_gd_tursa-gnucuda_seq-008_sp2n-16.16.16.32-1.1.1.1_nsys_test02.qdrep`


# vtune

## Original `develop` branch
- 8x8x8x8 grid, 1 thread: `/home/dp208/dp208/shared/RAC16/pgda002/gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_def01/build/tests/sp2n/pgda002_gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_ivcha04`
- 8x8x8x8 grid, 8 threads: `/home/dp208/dp208/shared/RAC16/pgda002/gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_def01/build/tests/sp2n/pgda002_gd_tursa-gnu_seq-008_sp2n-8.8.8.8-1.1.1.1_ivcha04`
- 16x16x16x16 grid, 1 thread: `/home/dp208/dp208/shared/RAC16/pgda002/gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_def01/build/tests/sp2n/pgda002_gd_tursa-gnu_seq-001_sp2n-16.16.16.16-1.1.1.1_ivchb04`
- 16x16x16x16 grid, 8 threads: `/home/dp208/dp208/shared/RAC16/pgda002/gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_def01/build/tests/sp2n/pgda002_gd_tursa-gnu_seq-008_sp2n-16.16.16.16-1.1.1.1_ivchb04`

## `develop` - `gague_actions_deriv` branch comparisons:
- Sp(2n):
  - `develop` branch: `/home/dp208/dp208/shared/RAC16/pgda002/gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_def01/build/tests/sp2n/pgda002_gd_tursa-gnu_seq-001_sp2n-16.16.16.16-1.1.1.1_ivchb04` (as above)
  - `gague_actions_deriv` branch: `/home/dp208/dp208/shared/RAC16/pgda005/gd_tursa-gnu_seq-001_sp2n-8.8.8.8-1.1.1.1_def01/build/tests/sp2n/pgda005_gd_tursa-gnu_seq-001_sp2n-16.16.16.16-1.1.1.1_ivchb01`
- SU(3) - `test/hmc/Test_hmc_WilsonFermionGauge.cc` (see [issue #14](https://github.com/UCL-ARC/Grid/issues/14)):
  - `develop` branch: `/home/dp208/dp208/shared/RAC16/pgda003/gd_tursa-gnu_seq-001_su3-8.8.8.8-1.1.1.1_def01/build/tests/hmc/pgda003_gd_tursa-gnu_seq-001_su3-16.16.16.16-1.1.1.1_ivchb01`
  - `gague_actions_deriv` branch: `/home/dp208/dp208/shared/RAC16/pgda004/gd_tursa-gnu_seq-001_su3-8.8.8.8-1.1.1.1_def01/build/tests/hmc/pgda004_gd_tursa-gnu_seq-001_su3-16.16.16.16-1.1.1.1_ivchb01`