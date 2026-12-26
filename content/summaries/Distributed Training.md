---
title: Distributed Training
tags:
date: "{{date}}"
---
These are some notes taken based on observation, more of ChatGPT dive rather-than deep dive.

### Basic Notes

Parallel and Distributed Training involves the following subtopics
1. Data Parallelism (DDP, DP)
2. Model Parallelism 
3. Pipeline Parallelism
4. Hybrid Parallelism
5. Gradient/Optimizer syncronization

DDP = multiple copies of same model, each sees a shard of data, gradients synced using all-reduce which internally uses ring all-reduce or tree all-reduce.

Single-GPU/Multi-GPU (non-distributed), one process, multiple GPUs
Distributed Data Parallel, multiple process and multiple GPUs
Model Parallel, split model across multiple GPUs, useful for huge models
Tensor/Pipeline parallel, split matrix multiplication, layers
Hybrid parallel, uses combination of Data + Model + Tensor/Pipeline parallelism.

### Ring All-reduce
It has two phases, share-reduce phase and only share phase.

Imagine we have array of gradients of length n and m be number of process, then n/m size information is shared across each, here n/m is 4.

All the operations, must be associative and commutative for this to work.
![[Pasted image 20251003164658.png|300]] | ![[Pasted image 20251003164803.png|300]]![[Pasted image 20251003164811.png|300]]|![[Pasted image 20251003164832.png|300]]
The last image shows only share, [credits](https://medium.com/data-science/visual-intuition-on-ring-allreduce-for-distributed-deep-learning-d1f34b4911da).


### Code

In distributed data parallel setup, you have n nodes, each node having same or different number of GPUs. If different number of GPUs are present in nodes, then you need to pass local rank and use local rank to get device number. 

The total number of copies of model is total number of GPUs present.
```python

import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data import DataLoader
from torch.utils.data.distributed import DistributedSampler

def main(args):
	assert torch.cuda.is_available()
	
	dist.init_process_group("nccl") # nccl is communication backend for gpu
	assert args.global_batch_size % dist.get_world_size() == 0, f"Batch size must be divisible by world size."
	rank = dist.get_rank()
	device = rank % torch.cuda.device_count()
	seed = args.global_seed*dist.get_world_size()+rank
	torch.manual_seed(seed)
	torch.cuda.set_device(device)
	print(f"Starting rank={rank}, seed={seed}, world_size={dist.get_world_size()}.")
	
	model = DDP(model.to(device), device_ids=[rank])
	
	dataset = load_dataset("ILSVRC/imagenet-1k", split="train", streaming=True)
	
    sampler = DistributedSampler(
	    dataset,
        num_replicas=dist.get_world_size(),
        rank=rank,
        shuffle=True,
        seed=args.global_seed
    )
    
    loader = DataLoader(
        dataset,
        batch_size=int(args.global_batch_size // dist.get_world_size()),
        shuffle=False,
        sampler=sampler,
        num_workers=args.num_workers,
        pin_memory=True,
        drop_last=True
    )
```

There will be slight changes when using streaming of dataset, the above code would require some modifications.

The DistributedSampler is used to not use same data-shard across different the process, and we are shuffling. But issue is DistributedSampler needs indexing, but streaming doesn't support it. You need to use dataset.shard and write your own sharding.


### Logger in DDP

You will only do experimental setup which involves creating folder and logging from one device, because the same will likely happen on all devices and logs will be redundant.


```python

def create_logger(logging_dir):
    """
    Create a logger that writes to a log file and stdout.
    """
    if dist.get_rank() == 0:  # real logger
        logging.basicConfig(
            level=logging.INFO,
            format='[\033[34m%(asctime)s\033[0m] %(message)s',
            datefmt='%Y-%m-%d %H:%M:%S',
            handlers=[logging.StreamHandler(), logging.FileHandler(f"{logging_dir}/log.txt")]
        )
        logger = logging.getLogger(__name__)
    else:  # dummy logger (does nothing)
        logger = logging.getLogger(__name__)
        logger.addHandler(logging.NullHandler())
    return logger
def main(args):

    # Setup an experiment folder:
    if rank == 0:
        os.makedirs(args.results_dir, exist_ok=True)  # Make results folder (holds all experiment subfolders)
        experiment_index = len(glob(f"{args.results_dir}/*"))
        model_string_name = args.model.replace("/", "-")  # e.g., DiT-XL/2 --> DiT-XL-2 (for naming folders)
        experiment_dir = f"{args.results_dir}/{experiment_index:03d}-{model_string_name}"  # Create an experiment folder
        checkpoint_dir = f"{experiment_dir}/checkpoints"  # Stores saved model checkpoints
        os.makedirs(checkpoint_dir, exist_ok=True)
        logger = create_logger(experiment_dir)
        logger.info(f"Experiment directory created at {experiment_dir}")
    else:
        logger = create_logger(None)
```

