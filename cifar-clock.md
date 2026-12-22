# What does the CIFAR-10 clock include?

The [Airbench paper](https://arxiv.org/html/2404.00498v1) describes the interval from first training-data access through test predictions. Both scripts below prepare images before the first timed interval. Both include whitening, training and the final evaluation with test-time augmentation (TTA).

| Source | Loader setup | Timed regions by line | Untimed evaluation |
| --- | --- | --- | --- |
| [Airbench Muon](https://github.com/KellerJordan/cifar10-airbench/blob/4c1b6d1e3889b037efadcfd5c0ea65b246592362/airbench94_muon.py#L347-L428) | 347–348 | 384–387, 395–410 each epoch, 426–428 | 418 each epoch |
| [Hiverge](https://github.com/hiverge/cifar10-speedrun/blob/06c60727547042c847d919c5848e807e8119d582/cifar10_speedrun.py#L593-L728) | 593–594 | 665–723 | 725–726 after timing |

Airbench sums CUDA event intervals and leaves out validation between epochs. Hiverge uses a single interval and runs its extra checks afterward. Both schedule a warm-up and 200 trials. The source tells us what the authors planned to measure. It cannot establish how many trials actually finished.

## Reproduce the boundary check

Parse each pinned file with Python’s ast module and inspect calls in main in source order. Start with the timer off. Toggle it at start_timer and stop_timer. Record the state at each loader, whitening and evaluation call. The [event CSV](cifar-clock.csv) lists static call sites once, including calls inside loops.

For a negative control, swap the final TTA assignment and the immediately following stop in each file. Both altered versions still have balanced timers. Both fail the requirement that the final augmented evaluation run inside the timer.

Report wall time and timed GPU intervals separately. For a speed comparison, also check the final prediction path and the mean accuracy over completed trials. This source audit ran no training and cannot verify the [reported 0.4-second run](https://x.com/dpaleka/status/2135282723086630915).
