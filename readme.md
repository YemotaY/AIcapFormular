
# AI Compute Capacity: A Mathematical Model of Heterogeneous Computing Resources

**Math Formula Series — 001**

*A mathematical framework for estimating AI training and inference capacity across datacentres, servers, personal computers, and mobile devices.*

---

## Abstract

The development of increasingly capable artificial intelligence systems depends on access to computational resources, energy, and memory.

Traditionally, AI compute estimates focus on dedicated datacentres and accelerator clusters. However, a broader computing ecosystem also includes servers, personal computers, and mobile devices.

This model introduces a framework for estimating the aggregate AI computing capacity of heterogeneous hardware resources. It combines hardware performance, energy constraints, infrastructure efficiency, temporal compute growth, neural network scaling laws, and memory-constrained inference.

The objective is to connect available physical computing resources with three measurable outcomes:

1. Total achievable AI training compute.
2. Predicted model quality.
3. Potential inference throughput.

---

## 1. Computing Resource Pools

We divide the available computing infrastructure into four categories:

$$
\mathcal{I} =
\{\text{datacenter, server, PC, mobile}\}
$$

| Pool | Examples | Primary constraints |
|---|---|---|
| Datacenter | GPU clusters, AI accelerators | Power, cooling, PUE |
| Server | CPU and GPU servers | Utilization, availability |
| PC | Consumer desktops and workstations | Hardware, electricity, uptime |
| Mobile | Smartphones and tablets | Battery, thermal limits, memory |

## 2. Usable Computing Capacity

Computing capacity is constrained by both hardware performance and available energy.

### Hardware constraint

$$
C_i^{hardware}(t) = n_i(t)p_i(t)u_i(t)
$$

Where:

- $n_i$: Number of devices.
- $p_i$: Peak computational performance per device (FLOP/s).
- $u_i$: Hardware utilization factor.

### Energy constraint

$$
C_i^{energy}(t) =
\frac{W_i(t)\epsilon_i(t)}{P_i(t)}
$$

Where:

- $W_i$: Available electrical power (W).
- $\epsilon_i$: Energy efficiency (FLOP/J).
- $P_i$: Infrastructure overhead factor, such as PUE.

### Combined capacity

The usable computing capacity is limited by the smaller of the two:

$$
\boxed{
C_i(t)=
\min\left(
n_i(t)p_i(t)u_i(t),
\frac{W_i(t)\epsilon_i(t)}{P_i(t)}
\right)
}
$$

The total available capacity is:

$$
C_{total}(t)=\sum_{i\in\mathcal{I}}C_i(t)
$$

This represents aggregate capacity before distributed coordination overhead.

## 3. Temporal Growth of Computing Capacity

A simplified exponential growth assumption is:

$$
a(t)=2^{\frac{t-t_0}{\tau}}
$$

Where:

- $t_0$: Reference time.
- $\tau$: Computing capacity doubling time.
- $a(t)$: Relative computing capacity growth.

Assuming uniform growth:

$$
C_i(t)=C_i(t_0)a(t)
$$

The doubling time must be estimated from empirical hardware performance or energy-efficiency data.

## 4. Total Available Training Compute

Not all available computing capacity can be allocated to AI training.

Define $\eta_i(t)$ as the effective training allocation factor:

$$
0\leq\eta_i(t)\leq1
$$

The instantaneous training capacity becomes:

$$
C_{train}(t)=
\sum_{i\in\mathcal{I}}\eta_i(t)C_i(t)
$$

Total accumulated training compute over time $T$:

$$
\boxed{
F(T)=
\int_0^T
\sum_{i\in\mathcal{I}}
\eta_i(t)C_i(t)\,dt
}
$$

Where $F$ is measured in FLOPs.

Assuming constant allocation and exponential capacity growth:

$$
\boxed{
F(T)=
\sum_{i\in\mathcal{I}}
\eta_i C_i(t_0)
\frac{\tau}{\ln 2}
\left(2^{T/\tau}-1\right)
}
$$

## 5. Compute-Optimal Model Size: Chinchilla Scaling

The approximate computational requirements of dense Transformer training are:

$$
F\approx6ND
$$

Where:

- $F$: Training compute in FLOPs.
- $N$: Number of model parameters.
- $D$: Number of training tokens.

Following the compute-optimal Chinchilla approximation:

$$
D\approx20N
$$

Substitution gives:

$$
F\approx6N(20N)
$$

$$
F\approx120N^2
$$

Therefore, the compute-optimal parameter count is:

$$
\boxed{
N^*\approx\sqrt{\frac{F}{120}}
}
$$

And the corresponding training dataset size:

$$
\boxed{
D^*\approx20\sqrt{\frac{F}{120}}
}
$$

## 6. Predicted AI Model Quality

Following the empirical Chinchilla loss formulation:

$$
\boxed{
L(N,D)=
1.69+
\frac{406.4}{N^{0.34}}+
\frac{410.7}{D^{0.28}}
}
$$

Where:

- $L$: Predicted cross-entropy loss in nats per token.
- $N$: Model parameter count.
- $D$: Number of training tokens.

Lower loss indicates better predictive performance.

Combining this with the compute-optimal model size:

$$
L(F)=
1.69+
\frac{406.4}{(F/120)^{0.17}}+
\frac{410.7}{(20\sqrt{F/120})^{0.28}}
$$

**Note:** The empirical coefficients originate from the Chinchilla scaling study and should not be treated as universal constants across all architectures and datasets.

## 7. Inference Throughput

For dense autoregressive Transformer inference, the approximate computational cost per generated token is:

$$
F_{token}\approx2N
$$

The theoretical inference throughput of a resource pool is:

$$
R_i=\frac{C_i^{inference}}{2N}
$$

### Memory constraint

Let:

- $M_i$: Available device memory.
- $b$: Bytes per model parameter.
- $M_{overhead,i}$: Additional inference memory requirements.

The model fits if:

$$
M_i\geq bN+M_{overhead,i}
$$

Define a memory feasibility indicator:

$$
m_i=
\begin{cases}
1,&M_i\geq bN+M_{overhead,i}\\
0,&\text{otherwise}
\end{cases}
$$

With inference allocation $f_i$ and hardware efficiency $v_i$:

$$
\boxed{
R_{total}=
\sum_{i\in\mathcal{I}}
m_i\frac{f_iv_iC_i}{2N}
}
$$

Where $R_{total}$ is measured in tokens per second.

This is a compute-based upper-bound estimate, not guaranteed real-world throughput.

## 8. Joint Training and Inference Allocation

Training and inference compete for the same hardware resources.

Therefore:

$$
f_i^{train}+f_i^{infer}+f_i^{other}\leq1
$$

The corresponding computing capacities are:

$$
C_i^{train}=f_i^{train}C_i
$$

$$
C_i^{infer}=f_i^{infer}C_i
$$

The training compute equation becomes:

$$
F(T)=
\int_0^T
\sum_i f_i^{train}(t)C_i(t)\,dt
$$

The inference throughput becomes:

$$
R_{total}(t)=
\sum_i
m_i
\frac{f_i^{infer}(t)v_i(t)C_i(t)}{2N}
$$

---

## 9. Core Equations — Quick Reference

| Metric | Equation |
|---|---|
| Hardware capacity | $C_i^{hardware}=n_ip_iu_i$ |
| Energy capacity | $C_i^{energy}=W_i\epsilon_i/P_i$ |
| Usable capacity | $C_i=\min(C_i^{hardware},C_i^{energy})$ |
| Growth | $a(t)=2^{(t-t_0)/\tau}$ |
| Training compute | $F(T)=\int_0^T\sum_i\eta_iC_i(t)\,dt$ |
| Training cost | $F\approx6ND$ |
| Optimal parameters | $N^*\approx\sqrt{F/120}$ |
| Optimal tokens | $D^*\approx20N^*$ |
| Model loss | $L=1.69+406.4/N^{0.34}+410.7/D^{0.28}$ |
| Inference throughput | $R_{total}=\sum_i m_if_iv_iC_i/(2N)$ |

---

## 10. Assumptions and Limitations

The model relies on several simplifying assumptions:

- Hardware performance is expressed using comparable numerical precision and computational operations.
- Hardware utilization and energy efficiency are estimated empirically.
- Resource allocation and availability can vary over time.
- Exponential computing capacity growth is an approximation.
- Chinchilla scaling relationships are applicable to the considered training regime.
- Inference throughput is initially estimated using computational requirements, with memory and hardware efficiency adjustments.
- Distributed synchronization, communication, and coordination overhead may reduce realized computing capacity.

Aggregating heterogeneous hardware does not guarantee that its theoretical FLOPs can be used as one perfectly synchronized computing system.

These factors should be calibrated through empirical measurements in practical implementations.

---

## 11. Conclusion

This framework connects the physical computing resources of a heterogeneous hardware ecosystem with AI training and inference capabilities.

Rather than treating AI computing capacity as exclusively dependent on dedicated datacentres, the model considers the potential contribution of servers, personal computers, and mobile devices.

By combining hardware limitations, energy constraints, compute scaling laws, model quality estimation, and inference memory requirements, it provides a mathematical foundation for evaluating distributed AI computing capacity.

The central research question is:

**How much AI training and inference capacity could be made available by aggregating heterogeneous computing resources across the global hardware ecosystem?**

---

## References

1. Kaplan, J. et al. (2020). *Scaling Laws for Neural Language Models.*  
   https://arxiv.org/abs/2001.08361

2. Hoffmann, J. et al. (2022). *Training Compute-Optimal Large Language Models.* NeurIPS 2022.  
   https://arxiv.org/abs/2203.15556

3. Hennessy, J. L., & Patterson, D. A. (2019). *A New Golden Age for Computer Architecture.* Communications of the ACM.

4. Shi, W. et al. (2016). *Edge Computing: Vision and Challenges.* IEEE Internet of Things Journal.

5. ISO/IEC 30134-2. *Information technology — Data centres — Key performance indicators — Part 2: Power usage effectiveness (PUE).*

---

**Math Formula Series — 001**

*AI Compute Capacity: A Mathematical Model of Heterogeneous Computing Resources.*

More mathematical models and technical explorations to follow.
