Welcome to the mkfit-hackathon wiki!

To disable optimization in nvcc: ``` -O0 -Xcicc -O0 -Xptxas -O0```

nvprof commands:
```
nvprof   ./multorture
nvprof  --print-gpu-trace ./multorture
time nvprof --metrics flop_count_sp,flop_sp_efficiency,shared_store_transactions,shared_load_transactions,local_load_transactions,local_store_transactions,gld_transactions,gst_transactions,gld_throughput,gst_throughput,gld_requested_throughput,gld_efficiency,gst_requested_throughput,gst_efficiency,l2_read_transactions,l2_write_transactions,l2_utilization,l1_cache_global_hit_rate,l1_shared_utilization,l2_l1_read_hit_rate ./multorture
nvprof --events warps_launched,local_load --metrics ipc,ipc_instance,inst_executed,inst_fp_32,inst_integer,inst_per_warp ./multorture

```

### May 23, morning
Sample code

```c++
__global__ void raw_reg_c_mult_loop_kn(const float* const a, const float* const b, 
    float* c, const int N)
{

  int nN = 1000;
  for (int oLoop = 0; oLoop< nN; ++oLoop){
    for (int n = threadIdx.x + blockIdx.x * blockDim.x;
         n < N;
         n += blockDim.x * gridDim.x) {
      
      float a_ar[36];
      float b_ar[36];
      for (int i = 0; i < 36; ++i){
        const int idx = n + N*i;
        a_ar[i] = a[idx];
        b_ar[i] = b[idx];
      }
      for (int i = 0; i < 6; ++i) {
        for (int j = 0; j < 6; ++j) {
          float c_tmp = 0.f;
          for (int k = 0; k < 6; ++k) {
            c_tmp += a_ar[i + 6*k] * b_ar[k + 6*j];
          }
          c[n + N*(i + 6*j)] = c_tmp;
        }
      }
    }
  }//oLoop< nN; ++oLoop){
}


```

Some extracted numbers with numerology
```
N 7168 (64)
.. 1032192 bytes in 1 matrix
1.8142ms         1  1.8142ms  1.8142ms  1.8142ms  raw_reg_c_mult_loop_kn(float const *, float const *, float*, int)
428.68ms  1.8094ms            (112 1 1)        (64 1 1)        96        0B        0B
         -           -           -           -  Tesla P100-SXM2         1         7  
            flop_count_sp   Floating Point Operations(Single Precision)  3,096,576,000
.. 1.7 TFLOPS; vs 9.5 specs (same percentage -> OK)
        flop_sp_efficiency                  FLOP Efficiency(Peak Single)      17.72%
 shared_store_transactions                     Shared Store Transactions           0
  shared_load_transactions                      Shared Load Transactions           0
   local_load_transactions                       Local Load Transactions           0
  local_store_transactions                      Local Store Transactions           0
          gld_transactions                      Global Load Transactions   129024000
.. 129024000 = 1000* 7168* 18 -> 18 loads per 72 floats => 16 usable bytes per load
          gst_transactions                     Global Store Transactions    32256000
.. 32256000 = 1000* 7168* 4.5 -> 4.5 stores per 36 floats => 32 usable bytes per store 
            gld_throughput                        Global Load Throughput  2307.3GB/s
.. vs 720.9 GB/s HBM bandwidth ==> looks like caches are actually in use
.. 4.19 GB per call; 32 bytes per load transaction
            gst_throughput                       Global Store Throughput  576.82GB/s
.. 1.05 GB per call; 32 bytes per store transaction
      l2_read_transactions                          L2 Read Transactions    63539508
.. l2_read/gld = 0.49
     l2_write_transactions                         L2 Write Transactions    32256013
            l2_utilization                          L2 Cache Utilization    High (7)
                       ipc                              Executed IPC    1.348572
             inst_executed                     Instructions Executed   174,497,792
                inst_fp_32                   FP Instructions(Single)  1,548,288,000
              inst_integer                      Integer Instructions  1,928,213,504
              inst_per_warp                     Instructions per warp  7.7901e+05
             warps_launched         224         224         224         224
```

### May 23, afternoon
Notes related to the numerology above
- https://docs.nvidia.com/cuda/pascal-tuning-guide/index.html#l1-cache __On Pascal the data access unit is 32B regardless of whether global loads are cached in L1.__

## Eigen Results

- Use of Eigen in CUDA code is (still) incomplete
  - CUDA 9 requires a development version of Eigen
  - The most straightforward 6x6 matrix multiplication `c[i] = a[i]*b[i]` would not compile
- Eigen implementation is ~30% slower than our slowest, most naive triply-nested loop, orders of magnitude slower than our best versions
- Optimizations that produced our fastest versions had no effect on Eigen

Sample code:

```c++
__global__ void eigen_reg_c_mult_kn(const Matrix66* a, const Matrix66* b, Matrix66* c, const int N)
{
  for (int n = threadIdx.x + blockIdx.x * blockDim.x;
       n < N;
       n += blockDim.x * gridDim.x) {

    Matrix66 c_reg;
    c_reg = a[n] * b[n];
    c[n] = c_reg;
  }
}
```

```
==3185== Profiling result:
            Type  Time(%)      Time     Calls       Avg       Min       Max  Name
 GPU activities:   19.29%  113.52ms      1000  113.52us  110.82us  119.97us  eigen_reg_c_mult_kn(Eigen::Matrix<float, int=6, int=6, int=0, int=6, int=6> const *, Eigen::Matrix<float, int=6, int=6, int=0, int=6, int=6> const *, Eigen::Matrix<float, int=6, int=6, int=0, int=6, int=6>*, int)
                   19.21%  113.04ms      1000  113.04us  110.47us  116.71us  eigen_reg_mult_kn(Eigen::Matrix<float, int=6, int=6, int=0, int=6, int=6> const *, Eigen::Matrix<float, int=6, int=6, int=0, int=6, int=6> const *, Eigen::Matrix<float, int=6, int=6, int=0, int=6, int=6>*, int)
                   14.47%  85.178ms      1000  85.177us  84.481us  89.056us  void naive_mult_kn<GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>>(float, int=6, int=6, int)
                   14.45%  85.036ms      1000  85.035us  84.513us  87.777us  raw_naive_mult_kn(float const *, float const *, float*, int)
                    7.43%  43.759ms      1000  43.759us  43.200us  48.801us  raw_reg_c_mult_kn(float const *, float const *, float*, int)
                    7.28%  42.854ms      1000  42.853us  42.337us  48.033us  void reg_c_mult_kn<GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>>(float, int=6, int=6, int)
                    6.42%  37.769ms      1000  37.769us  37.185us  39.585us  void shared_mult_kn<GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>>(float, int=6, int=6, int)
                    4.85%  28.567ms      1000  28.567us  28.416us  35.777us  raw_shared_mult_kn(float const *, float const *, float*, int)
                    2.44%  14.365ms      1000  14.365us  13.952us  21.728us  void reg_mult_kn<GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>, GPlex<Matriplex::Matriplex<float, int=6, int=6, int=8>>>(float, int=6, int=6, int)
                    1.45%  8.5258ms      1000  8.5250us  8.3520us  14.912us  raw_reg_mult_kn(float const *, float const *, float*, int)
```
