---
title: "Non-Profiled Deep Learning Side-Channel Attack on Masked ML-KEM"
date: 2026-12-08
excerpt: "Part 4 of the Ledger Donjon series on side-channel attacks against post-quantum cryptography: a small neural network breaks first-order masked ML-KEM from the raw samples of both shares. No combining function, no clone device."
draft: false
---


In [Part 1](https://www.ledger.com/blog-risk-side-channel-attacks-post-quantum-cryptography), we recovered an ML-KEM secret key from an unprotected pqm4 implementation with a textbook CPA and about 40 EM traces. In [Part 2](https://donjon.ledger.com/blog/non-profiled-deep-learning-sca-ml-kem/), we broke the unprotected CRYSTALS reference implementation with a non-profiled deep learning attack, from about 400 traces. In [Part 3](https://donjon.ledger.com/blog/second-order-side-channel-attack-masked-kyber768/), the implementation fought back with masking, and it took a second-order CPA to bring the secret back from about 200 traces.

This fourth chapter puts the last two together: can the neural network from Part 2 break the masked implementation from Part 3 where each secret coefficient is split into two shares?

The question is less obvious than it sounds. A second-order CPA works because the attacker hands it two ingredients: a function that combines the leakage of the two shares, and a prediction of what that combination should look like. A neural network gets neither. It sees the raw samples of both shares and has to work out the rest by itself.

It does. From 250 traces with a network tuned to mimic the behaviour of a second order attack, and from 500 traces with an off-the-shelf MLP or CNN. Along the way, we found that what you ask the network to learn matters more than which network you use.

## Before you dive in

- The target is mkm4, the first-order masked ML-KEM-768 for the Arm Cortex-M4, attacked with EM traces from our open dataset.
- The network receives 22 raw samples, 11 per share. There is no combining function and no signal processing.
- We rank all 3328 hypotheses for one NTT coefficient of the decapsulation key and recover it up to its sign.
- A two-branch network that multiplies the two shares needs 250 traces, against about 200 for the second-order CPA of Part 3. A small MLP or CNN needs 500.
- The label decides the outcome. Magnitude-based labels borrowed from higher-order CPA work; Hamming-weight labels mostly do not.

## Masking in one line

We covered masking in detail in Part 3, so here is the short version. Each secret coefficient is split into two arithmetic shares, and the shares are processed separately:

```text
s = s0 + s1 (mod q),   q = 3329
```

The mask `s0` is drawn at random for every execution. In the NTT domain, the pair-pointwise multiplication by a public coefficient `a` is computed on each share, and each product is reduced with Montgomery reduction. Montgomery reduction is linear, so the reduced products are still a sharing of the unmasked product:

```text
x  = Mont(a * s)
x0 = Mont(a * s0)
x1 = Mont(a * s1)
x  = x0 + x1 (mod q)
```

Each `x0` or `x1` taken alone is independent of the secret. The secret only appears in their joint distribution, that is, at the second order.

Masked does not mean silent, though. As Part 3 showed, each share still leaks its own value loud and clear. The attacker just has to look at both shares at the same time.

## What the classic attack needs

The classic attack of Part 3 only works if the attacker decides in advance how to combine the leakage of the two shares, and what that combination should look like. Getting either choice wrong is enough to make it fail.

This is where deep learning gets interesting. A neural network can learn non-linear combinations of its inputs, including products. In principle, it can attack a masked implementation from the raw samples of both shares, without being told how to combine them.

## The target and the traces

The target is [mkm4](https://eprint.iacr.org/2022/058), the first-order masked ML-KEM-768 implementation for the Arm Cortex-M4 by Heinz et al. We did not capture anything new for this post, all traces come from the masked mkm4 scenario of our [open EM side-channel dataset for ML-KEM](https://eprint.iacr.org/2026/1851), so anyone can reproduce the results.

As a reminder, the setup is:

- an STM32F407G-DISC1 board, with the STM32F407VG running at 84 MHz and the firmware built at `-O0`;
- a Langer RF-K 7-4 near-field probe and a Tektronix MSO54 oscilloscope sampling at 6.25 GS/s, without averaging;
- a GPIO trigger around the first call of `basemul_asm`, captured once per share, which gives two windows of 10,000 samples per decapsulation.

![Measurement setup: STM32F407G-DISC1 board under a Langer near-field probe](/blog/non-profiled-deep-learning-sca-masked-ml-kem/setup.png)

*The measurement setup.*

We use the fixed scenario of the dataset: 100,000 decapsulations with the same decapsulation key, a fresh mask for every decapsulation, and a public operand uniformly distributed over Z_q.

The attacked intermediate is `fqmul(a1, s1) = Mont(a1 * s1)`. It depends on a single key coefficient `s1`, so a hypothesis takes one of q values. The points of interest are the peaks of the per-share SNR, at sample 292 of the share-0 window and sample 332 of the share-1 window.

![EM trace and per-share SNR on masked ML-KEM](/blog/non-profiled-deep-learning-sca-masked-ml-kem/trace_snr.png)

*Top: an EM trace, share-0 window then share-1 window. Bottom: per-share SNR of the Hamming weight of each share's Montgomery product. Each share leaks on its own; neither says anything about the secret alone.*

We keep 11 samples around each peak and concatenate the two windows into an input of 22 samples, each standardised over the traces. That is the whole preprocessing.

We deliberately do **not** multiply the windows beforehand. Computing the product first would turn the attack into a second-order CPA with a neural network bolted on. The point is to see whether the network finds the combination by itself.

One detail: executions with `a = 0 (mod q)` give the same label for every hypothesis, so we drop them. The attack runs in [scadl](https://github.com/Ledger-Donjon/scadl), our open-source deep learning side-channel framework built on Keras.

## Letting the network do the combining

The attack is the non-profiled deep learning attack of [Timon](https://tches.iacr.org/index.php/TCHES/article/view/7387), the same one we used in Part 2. The trick is still to let the network play the role of the statistic.

1. **Step 1: Labels.** For each hypothesis `g`, compute a label for every trace from the hypothetical intermediate `x_g = Mont(a * g)`. The labels of all hypotheses are precomputed once, as a q × q table indexed by `(g, a)`.
2. **Step 2: Training.** Train a fresh network per hypothesis to predict its labels from the 22 input samples, and record the training accuracy at every epoch. Each hypothesis is trained ten times with different seeds, and the accuracy curves are averaged.
3. **Step 3: Ranking.** The hypothesis whose network learns best is the key candidate.

Only the correct hypothesis produces labels that are tied to the leakage. For every other hypothesis, the labels are noise as far as the traces are concerned, and the network can only memorise them.

The label is a function of `x_g` with k possible values, and the network ends with a softmax over k classes. A single bit of `x_g` gives k = 2. The Hamming weight of the 16-bit register gives k = 17. The continuous prediction functions of higher-order CPA are cut into k classes of equal population. Unless stated otherwise, we use a two-class label built from the covariance model of Part 3. We come back to why it wins below.

### Picking the winner

This is the subtle part of the attack. Training accuracy goes up for **every** hypothesis, because the network memorises whatever labels it is given. The usual score, the maximum accuracy over epochs, is reached in the last epochs, exactly where the wrong hypotheses have caught up. On a first 40-hypothesis run, it ranked the correct coefficient 8th.

So we stopped comparing raw accuracies. At each epoch, we standardise the accuracy of every hypothesis against all the others, using the median and the scaled median absolute deviation. Each hypothesis is then scored by its largest standardised value:

```text
z_g(e)   = (acc_g(e) - median_h acc_h(e)) / scaled_MAD_h acc_h(e)
score(g) = max over epochs e of z_g(e)
```

On the same run, the correct coefficient (1422) moved from 8th to 2nd. Besides the rank, we report the z-score of the correct coefficient against the scores of the wrong hypotheses. In all full runs, 10% of the traces are held out as a validation set that the distinguisher never uses.

### Up to a sign

Negating a hypothesis negates the intermediate:

```text
Mont(a * (q - g)) = -Mont(a * g)
```

The second-order leakage depends, to a close approximation, on the magnitude `|x|` of the unmasked value. As a result, `g` and `q - g` cannot be told apart. The attack recovers the pair `{s1, q - s1}`, here 1422 and 1907, and we call it a success when these two hypotheses are ranked first and second. The second-order CPA of Part 3 has exactly the same ambiguity.

### Forty hypotheses first

Training networks for all 3328 hypotheses takes several hours, so we compared architectures and labels on a subset of 40 hypotheses first. The subset is not drawn uniformly. It contains the correct coefficient, its negation, and the four values `±2·s1` and `±s1/2 mod q`, whose labels are the closest to the correct ones. The other 34 hypotheses are drawn at random with a fixed seed. Including the closest hypotheses makes the comparison harder than a uniform draw.

The reference is the second-order CPA from Part 3, which ranks the correct coefficient first after about 200 traces.

## Three networks, one label

We fix the label to the two-class covariance label and compare three networks over all 3328 hypotheses. All three are tiny on purpose.

**The MLP.** Two hidden layers of 10 and 5 units, 297 parameters in total. In a non-profiled attack, capacity is the enemy. A network that can fit any labelling also fits the labels of the wrong hypotheses, and the gap with the correct one disappears. At 480 traces, the wrong hypotheses reach a final training accuracy of 0.63 with 10 and 5 hidden units, and 0.996 with 200 and 100 units. The gap with the correct coefficient falls from 0.05 to zero.

In other words, a bigger network is a worse distinguisher.

**The CNN.** One convolution layer of four filters of width four, a max-pooling layer and a dense layer of 10 units, 412 parameters in total.

**The two-branch network.** This one is shaped like the attack. A second-order CPA multiplies one sample of each share. Instead of fixed samples, we let each share window go through its own small dense layer of 8 units, bounded by a `tanh`. Each unit is a learnt weighted sum of the 11 samples of its share. The two projections are then multiplied element-wise before the output layer, 210 parameters in total. This layer is known as low-rank bilinear pooling (Kim et al.), and building the masking scheme into the model follows the scheme-aware approach of Masure et al.

![Architectures of the MLP, the CNN and the two-branch network](/blog/non-profiled-deep-learning-sca-masked-ml-kem/architectures.png)

*Architecture of the three networks. Top: the MLP, generic. Second: CNN, which also knows nothing about masking. Bottom: the two-branch network, which gives each share its own small layer and multiplies the two outputs.*

The product is what makes it work. On the 40-hypothesis subset, replacing the `Multiply` by an `Add` drops the correct coefficient from rank 1 to rank 27.

### At 500 traces, all three get there

At 500 traces, the three networks rank the pair `{s1, -s1}` first and second. What differs is the margin.

![Training accuracy per hypothesis with the MLP at 500 traces](/blog/non-profiled-deep-learning-sca-masked-ml-kem/mlp_500_traces.png)

*Non-profiled attack with the MLP at 500 traces. Gray: mean training accuracy of the 3326 wrong hypotheses. Black: the correct coefficient, 1422. Red: its negation, 1907.*

![Training accuracy per hypothesis with the CNN at 500 traces](/blog/non-profiled-deep-learning-sca-masked-ml-kem/cnn_500_traces.png)

*Non-profiled attack with the CNN at 500 traces.*

![Training accuracy per hypothesis with the two-branch network at 500 traces](/blog/non-profiled-deep-learning-sca-masked-ml-kem/two_branch_500_traces.png)

*Non-profiled attack with the two-branch network at 500 traces. The pair leaves the cloud after three epochs.*

With the two-branch network, the two curves of the pair leave the cloud of wrong hypotheses after three epochs. It takes about ten epochs with the MLP and about 25 with the CNN. In score units, the best wrong hypothesis sits 0.4 below the pair with the MLP, 0.6 with the CNN, and 2.9 with the two-branch network.

### With fewer traces, the networks part ways

| Traces | MLP | CNN | Two-branch | Second-order CPA |
| :---- | :---- | :---- | :---- | :---- |
| 250 | 31 | 6 | **2** | **1** |
| 500 | **2** | **2** | **1** | **2** |
| 1000 | **1** | **1** | **1** | **2** |
| 2000 | **1** | **1** | **1** | **2** |

*Rank of the correct coefficient among 3328 hypotheses, two-class covariance label. A rank of 2 means only its negation scored higher, which still counts as a success. The CPA runs on the first traces of the capture, the networks on the first traces of a random permutation of it.*

At 250 traces, the two-branch network ranks the correct coefficient 2nd, the CNN 6th and the MLP 31st. The second-order CPA ranks it first.

The two-branch network is the closest to the CPA, at 250 traces against about [200 (cf Part 3)](https://donjon.ledger.com/blog/second-order-side-channel-attack-masked-kyber768/#recovering-the-key-second-order-cpa). The catch is that it relies on knowing the masking scheme. For the comparison of labels that follows, we therefore use the CNN, which knows nothing about masking.

## The label matters more than the network

In a non-profiled attack, the label plays the role that the prediction function plays in a CPA. So the natural place to look for labels is the higher-order CPA literature.

[Tosun, Oswald and Savaş](https://eprint.iacr.org/2025/1257) express the prediction of a d-th order CPA as an optimal prediction function (OPF), which depends only on the unmasked value `x`:

```text
f_opt^d(x) = E[ prod_j (L(x_j) - E[L]) | x ]
```

For d = 2, we checked that the OPF is exactly the mask-averaged covariance model we built in Part 3. Both are also very close to the plain function `abs(x)`, with a Pearson coefficient of 0.99.

We compared seven labels with the CNN, at 480 traces, on the 40-hypothesis subset:

| Label | Form (Tosun et al.) | Rank of s1 (out of 40) | z-score |
| :---- | :---- | :---- | :---- |
| `abs(x)` | f\*2 opt | 1 | +6.06 |
| OPF (covariance) | f2 opt | 2 | +5.66 |
| `cos(2πx/q)` | f\*4 opt | 1 | +3.25 |
| Hamming weight, 9 classes | balanced | 2 | +2.06 |
| Hamming weight, 2 classes | balanced | 36 | −1.61 |
| Hamming weight, 17 classes | full register | 40 | −2.49 |
| `sin(2πx/q)` | f\*3 opt | 29 | −0.53 |

*Leakage models used as labels with the CNN, at 480 traces, five trainings per hypothesis. The z-score compares the correct coefficient with the wrong hypotheses.*

The split is clean, and when testing the same labels on the MLP, it shows exactly the same one. The labels that depend on the magnitude of `x`, namely `abs(x)`, `cos` and the OPF, rank the correct coefficient first or second. The `sin` label depends on the sign of `x`, and it fails. So do the Hamming-weight labels with two or 17 classes.

This is the core lesson from Part 3, carried over to deep learning: the Hamming weight is not a good prediction for masked ML-KEM, and a plain `abs(x)` is as good as the optimal model.

### Why Hamming weight needs a few balanced classes

The Hamming weight only works as a label when it is grouped into a small number of balanced classes. We measured two opposite effects on the labels of the correct coefficient at 480 traces.

- **Information.** The Hamming weight is only weakly related to the magnitude `abs(x)` that actually leaks. Finer groupings keep more of that relation: the mutual information with `abs(x)` grows from 0.03 bits with two classes to 0.44 bits with nine.
- **Trainability.** The Hamming weight of a 16-bit register is far from uniform. The value 0, for instance, occurs with probability 1/q. With 17 classes, some classes contain no trace at all, and their softmax outputs cannot be trained.

The 17-class label keeps the most information, 0.58 bits, and still ranks the correct coefficient 40th out of 40. Among the groupings we tried, nine classes is the best compromise.

A CPA never runs into this trade-off. There, the Hamming weight is a scalar prediction inside one correlation over all traces. Rare values simply contribute few points, no model is fitted per value, and grouping values can only throw information away. In a classifier, every value is a class that must be learnt from its own traces. Class imbalance is a known pitfall of deep learning side-channel analysis (Picek et al.), and accuracy is a misleading metric in that case.

### Why two classes beat nine

The covariance label works the same way: `cov_k` cuts the values of the covariance model into k classes of equal population.

For k = 2, the threshold is the median of the covariance, 0.09. Given a range of [−10, 8], that is close to its mean of zero. So the two classes match the sign of the centred covariance for 99% of the inputs. And since the covariance correlates at 0.99 with `abs(x)`, they simply separate small from large magnitudes of the unmasked value.

Finer quantisations spread the same traces over more classes. At 480 traces, `cov_9` leaves about 53 traces per class, and each class becomes harder to learn. The result:

- `cov_2` ranks the correct coefficient first or second;
- `cov_9` ranks it 14th with the CNN and 36th with the MLP;
- `cov_4` did not improve on `cov_2` in our preliminary experiments.

Most of the exploitable information sits in the sign of the covariance. With few traces, a coarse label the network can learn beats a fine label it cannot.

## Conclusion

- **Deep learning gets through masking.** A small neural network recovered a secret-key coefficient of masked ML-KEM from 250 to 500 traces, without being told how the masking works.
- **One countermeasure is not enough.** Masking stops simpler attacks like those of Parts 1 and 2, but not this one. Devices that hold secret keys, hardware wallets included, need masking combined with other protections such as shuffling, jitter, etc.
- **No signal processing needed.** The network works straight from 22 raw samples of the two shares. That makes masked implementations quicker to test in security evaluations such as Common Criteria.

## References

1. A. A. Magazin and K. M. Abdellatif, "Open EM side-channel dataset for ML-KEM (Kyber) implementations," [IACR ePrint 2026/1851](https://eprint.iacr.org/2026/1851).
2. D. Heinz, M. J. Kannwischer, G. Land, T. Pöppelmann, P. Schwabe and D. Sprenkels, "First-order masked Kyber on ARM Cortex-M4," [IACR ePrint 2022/058](https://eprint.iacr.org/2022/058).
3. B. Timon, "Non-profiled deep learning-based side-channel attacks with sensitivity analysis," [IACR TCHES 2019(2)](https://tches.iacr.org/index.php/TCHES/article/view/7387).
4. E. Prouff, M. Rivain and R. Bevan, "Statistical analysis of second order differential power analysis," [IEEE Trans. Computers 58(6), 2009](https://dblp.org/rec/journals/iacr/ProuffRB10.html).
5. T. Tosun, E. Oswald and E. Savaş, "Non-profiled higher-order side-channel attacks against lattice-based post-quantum cryptography," [IACR ePrint 2025/1257](https://eprint.iacr.org/2025/1257).
6. J.-H. Kim, K.-W. On, W. Lim, J. Kim, J.-W. Ha and B.-T. Zhang, "Hadamard product for low-rank bilinear pooling," ICLR 2017.
7. L. Masure, V. Cristiani, M. Lecomte and F.-X. Standaert, "Don't learn what you already know: scheme-aware modeling for profiling side-channel analysis against masking," IACR TCHES 2023(1).
8. S. Picek, A. Heuser, A. Jovic, S. Bhasin and F. Regazzoni, "The curse of class imbalance and conflicting metrics with machine learning for side-channel evaluations," IACR TCHES 2019(1).
9. Ledger Donjon, [scadl: a tool for side-channel attacks using deep learning](https://github.com/Ledger-Donjon/scadl).

*Alain Magazin & Karim M. Abdellatif, Ph.D. - Ledger Donjon*
