AI Compute Capacity: A Mathematical Model of Heterogeneous Computing Resources

Math Formula Series — 001

A mathematical framework for estimating AI training and inference capacity across datacentres, servers, personal computers, and mobile devices.

Abstract

The development of increasingly capable artificial intelligence systems depends on access to computational resources, energy, and memory.

Traditionally, AI compute estimates focus on dedicated datacentres and accelerator clusters. However, a broader computing ecosystem also includes servers, personal computers, and mobile devices.

This model introduces a framework for estimating the aggregate AI computing capacity of heterogeneous hardware resources. It combines hardware performance, energy constraints, infrastructure efficiency, temporal compute growth, neural network scaling laws, and memory-constrained inference.

The objective is to connect available physical computing resources with three measurable outcomes:

Total achievable AI training compute.
Predicted model quality.
Potential inference throughput.

The framework uses established computational relationships and Chinchilla scaling laws, while introducing a heterogeneous resource aggregation model.

1. Computing Resource Pools

We divide the available computing infrastructure into four categories:

I={datacenter, server, PC, mobile}

Each category represents a pool of potentially available computing resources.

Pool	Examples	Primary constraints
Datacenter	GPU clusters, AI accelerators	Power, cooling, PUE
Server	CPU and GPU servers	Utilization, availability
PC	Consumer desktops and workstations	Hardware, electricity, uptime
Mobile	Smartphones and tablets	Battery, thermal limits, memory

The objective is to estimate how much computational capacity each pool can contribute.

2. Usable Computing Capacity

Computing capacity is constrained by both hardware performance and available energy.

Hardware constraint
Cihardware(t)=ni(t)pi(t)ui(t)

Where:

ni: Number of devices.
pi: Peak computational performance per device (FLOP/s).
ui: Hardware utilization factor.
Energy constraint
Cienergy(t)=Wi(t)ϵi(t)Pi(t)

Where:

Wi: Available electrical power (W).
ϵi: Energy efficiency (FLOP/J).
Pi: Infrastructure overhead factor, such as PUE.
Combined capacity

The usable computing capacity is limited by the smaller of the two:

Ci(t)=min⁡(ni(t)pi(t)ui(t),Wi(t)ϵi(t)Pi(t))

The total available capacity is:

Ctotal(t)=∑i∈ICi(t)

This represents the theoretical aggregate capacity before accounting for training allocation and distributed coordination overhead.

3. Temporal Growth of Computing Capacity

Computing hardware improves over time through architectural improvements, manufacturing advances, and energy-efficiency gains.

A simplified exponential growth assumption is:

a(t)=2t−t0τ

Where:

t0: Reference time.
τ: Computing capacity doubling time.
a(t): Relative computing capacity growth.

Assuming uniform growth:

Ci(t)=Ci(t0)a(t)

The doubling time must be estimated from empirical hardware performance or energy-efficiency data.

4. Total Available Training Compute

Not all available computing capacity can be allocated to AI training.

Define ηi(t) as the effective training allocation factor:

0≤ηi(t)≤1

The instantaneous training capacity becomes:

Ctrain(t)=∑i∈Iηi(t)Ci(t)

Total accumulated training compute over time T:

F(T)=∫0T∑i∈Iηi(t)Ci(t) dt

Where F is measured in FLOPs.

Assuming constant allocation and exponential capacity growth:

F(T)=∑i∈IηiCi(t0)τln⁡2(2T/τ−1)

This represents the total computational work potentially available for training during the specified period.

5. Compute-Optimal Model Size: Chinchilla Scaling

To connect computing capacity with AI model development, we use the approximate computational requirements of dense Transformer training.

The training compute relationship is:

F≈6ND

Where:

F: Training compute in FLOPs.
N: Number of model parameters.
D: Number of training tokens.

Following the compute-optimal Chinchilla approximation:

D≈20N

Substitution gives:

F≈6N(20N)
F≈120N2

Therefore, the compute-optimal parameter count is:

N∗≈F120

And the corresponding training dataset size:

D∗≈20F120

This provides an approximate relationship between available training compute, model size, and training dataset size.

6. Predicted AI Model Quality

Following the empirical Chinchilla loss formulation, predicted cross-entropy loss is:

L(N,D)=1.69+406.4N0.34+410.7D0.28

Where:

L: Predicted cross-entropy loss in nats per token.
N: Model parameter count.
D: Number of training tokens.

Lower loss indicates better predictive performance.

Combining this with the compute-optimal model size:

L(F)=1.69+406.4(F/120)0.17+410.7(20F/120)0.28

This establishes a theoretical connection between available computing resources and predicted model quality.

Important: The empirical coefficients originate from the Chinchilla scaling study and should not be treated as universal constants across all architectures and datasets.

7. Inference Throughput

Training a model is only one part of the computational problem. Once trained, the model must also generate tokens.

For dense autoregressive Transformer inference, the approximate computational cost per generated token is:

Ftoken≈2N

The theoretical inference throughput of a resource pool is:

Ri=Ciinference2N

However, not every device can necessarily hold the model in memory.

Memory constraint

Let:

Mi: Available device memory.
b: Bytes per model parameter.
Moverhead,i: Additional inference memory requirements.

The model fits if:

Mi≥bN+Moverhead,i

Define a memory feasibility indicator:

mi={1,	Mi≥bN+Moverhead,i
0,	otherwise

With inference allocation fi and hardware efficiency vi:

Rtotal=∑i∈ImifiviCi2N

Where Rtotal is measured in tokens per second.

This is a compute-based upper-bound estimate, not guaranteed real-world throughput.

8. Joint Training and Inference Allocation

Training and inference compete for the same hardware resources.

Therefore:

fitrain+fiinfer+fiother≤1

The corresponding computing capacities are:

Citrain=fitrainCi
Ciinfer=fiinferCi

This ensures that computing capacity is not counted twice.

The training compute equation becomes:

F(T)=∫0T∑ifitrain(t)Ci(t) dt

The inference throughput becomes:

Rtotal(t)=∑imifiinfer(t)vi(t)Ci(t)2N
9. Core Equations — Quick Reference
Metric	Equation
Hardware capacity	Cihardware=nipiui
Energy capacity	Cienergy=Wiϵi/Pi
Usable capacity	Ci=min⁡(Cihardware,Cienergy)
Growth	a(t)=2(t−t0)/τ
Training compute	F(T)=∫0T∑iηiCi(t) dt
Training cost	F≈6ND
Optimal parameters	N∗≈F/120
Optimal tokens	D∗≈20N∗
Model loss	L=1.69+406.4/N0.34+410.7/D0.28
Inference throughput	Rtotal=∑imifiviCi/(2N)
10. Assumptions and Limitations

The model relies on several simplifying assumptions:

Hardware performance is expressed using comparable numerical precision and computational operations.
Hardware utilization and energy efficiency are estimated empirically.
Resource allocation and availability can vary over time.
Exponential computing capacity growth is an approximation.
Chinchilla scaling relationships are applicable to the considered training regime.
Inference throughput is initially estimated using computational requirements, with memory and hardware efficiency adjustments.
Distributed synchronization, communication, and coordination overhead may reduce realized computing capacity.

In particular, aggregating heterogeneous hardware does not guarantee that its theoretical FLOPs can be used as one perfectly synchronized computing system.

These factors should be calibrated through empirical measurements in practical implementations.

11. Conclusion

This framework proposes a way to connect the physical computing resources of an entire heterogeneous hardware ecosystem with AI training and inference capabilities.

Rather than treating AI computing capacity as exclusively dependent on dedicated datacentres, the model considers the potential contribution of servers, personal computers, and mobile devices.

By combining hardware limitations, energy constraints, compute scaling laws, model quality estimation, and inference memory requirements, it provides a mathematical foundation for evaluating distributed AI computing capacity.

The central research question is:

How much AI training and inference capacity could be made available by aggregating heterogeneous computing resources across the global hardware ecosystem?

References
Kaplan, J. et al. (2020). Scaling Laws for Neural Language Models. arXiv:2001.08361. https://arxiv.org/abs/2001.08361
Hoffmann, J. et al. (2022). Training Compute-Optimal Large Language Models. NeurIPS 2022. https://arxiv.org/abs/2203.15556
Hennessy, J. L., & Patterson, D. A. (2019). A New Golden Age for Computer Architecture. Communications of the ACM.
Shi, W. et al. (2016). Edge Computing: Vision and Challenges. IEEE Internet of Things Journal.
ISO/IEC 30134-2. Information technology — Data centres — Key performance indicators — Part 2: Power usage effectiveness (PUE).

Math Formula Series — 001

AI Compute Capacity: A Mathematical Model of Heterogeneous Computing Resources

More mathematical models and technical explorations to follow.
