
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

## Assumptions and Limitations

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

## Conclusion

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
