GPU support in MPICH is under active development.  In the current `mpich/master`, we have support for NVIDIA CUDA and AMD HSA GPUs through UCX.  The following features are on our roadmap:

***

## Yaksa (no dependencies)

_Lead: Pavan Balaji ; Due: 4/30/2020_

Yaksa handles intra-process data transfers for GPU-to-CPU, CPU-to-GPU and GPU-to-GPU (including peer-to-peer) data transfer.  Yaksa master currently supports NVIDIA CUDA, which will be released in [yaksa-1.0b1](https://github.com/pmodels/yaksa/milestone/1) (due 4/30/2020).

**Remaining pieces**

_[yaksa-1.0b2](https://github.com/pmodels/yaksa/milestone/2) (due 5/31/2020)_

* Support for Intel GPUs
* Support for AMD GPUs

_yaksa-1.0rc1 (due: 6/30/2020)_

* Migrate to C++ code base for cleaner abstractions
* Improvements to multithreading support

___

## MPL wrappers for GPU IPC (no dependencies)

_Lead: Yanfei Guo ; Due: 4/30/2020_

GPU IPC wrappers are being implemented in the MPL layer and would add functionality for opening, closing and mapping IPC handles into a process address space.

Support for NVIDIA GPUs is being tracked in [PR 4269](https://github.com/pmodels/mpich/pull/4269)

**Remaining pieces** (due: TBD)
* Support for AMD GPUs
* Support for Intel GPUs

___

## GPU IPC support (depends on "Yaksa" and "MPL wrappers for GPU IPC")

_Lead: Giuseppe Congiu ; Due: 5/8/2020_

This feature would add the IPC handle exchange between different processes on shared memory.  It would include the passing the IPC handle between the sender and receiver processes and performing data copy using yaksa.

Status is tracked in [PR 4303](https://github.com/pmodels/mpich/pull/4303)

___

## Generic pipelining infrastructure (no dependencies)

_Lead: Yanfei Guo ; Due: 5/15/2020_

This feature deals with extending the MPICH iQueue infrastructure to be used for more than P2P communication.  Primarily, it would entail GPU registration for the iQueue buffers, so it can be used for GPU communication pipelining, but the infrastructure would be generic enough to be used by the shared memory collectives framework too.

No PR is created yet

___

## GPU internode fallback

This feature has three subfeatures:

### GPU internode utility functions (depends on "Yaksa and "Generic pipelining infrastructure")

_Lead: Chongxiao Cao (Shawn), Intel ; Due: TBD_

This feature would add utility functions that copy GPU data into temporary buffers for cases where the network does not support GPU Direct RDMA like features.

Status is tracked in [PR 4455](https://github.com/pmodels/mpich/pull/4455)

### GPU internode fallback for OFI (depends on "GPU internode utility functions")

_Lead: Chongxiao Cao (Shawn), Intel ; Due: TBD_

This feature would enable internode fallback within the OFI netmod

Status is tracked in [PR 4303](https://github.com/pmodels/mpich/pull/4303)

### GPU internode fallback for Active Messages (depends on "GPU internode utility functions")

_Lead: Giuseppe Congiu ; Due: TBD_

This feature would enable internode fallback within the active message layer for CH4.

There is no PR for this feature yet.

___

Additional features that do not yet have an associated plan:

* Collective communication operations (staging of temporary buffers)
* Collective reduction operations
* One-sided communication
* One-sided atomic operations