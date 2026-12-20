# Implementation and characterization of neural models with spike-frequency adaptation for interrogating the time scale of oscillatory sequences

**Year:** June 2025

> This repository contains the LaTeX source for my master's thesis investigating how spike-frequency adaptation and network parameters influence the time scale of neural activity propagation.

## Table of contents

- [Summary](#summary)
- [Main research question](#main-research-question)
- [Core model](#core-model)
- [Network architecture](#network-architecture)
- [Results](#results)
  - [Single-neuron characterization](#single-neuron-characterization)
  - [Sequential activity](#sequential-activity)
- [Discussion](#discussion)
- [Interpretations and limitations](#interpretations-and-limitations)
- [Repository contents](#repository-contents)

## Summary

Neurons can organize their activity into oscillatory sequences: patterns in which groups of cells become active successively rather than simultaneously. In the medial entorhinal cortex (MEC), oscillations have been observed over many different time scales, including ultraslow oscillations lasting tens of seconds or minutes. These slow patterns may help coordinate faster oscillations and may provide a substrate for forming activity patterns associated with behavioural or memory-related time scales.

The thesis explores whether spike-frequency adaptation (SFA)—a gradual increase in the interval between a neuron's spikes during prolonged stimulation—can help determine the time scale of such sequences.

## Main research question

**How do spike-frequency adaptation and other model parameters influence the time scale of sequential activity in a neural network?**

More specifically, the project asked:

- How do LIF and Hodgkin-Huxley (HH) neuron models respond to input current and generate SFA?
- Which adaptation parameters change a single neuron's firing rate?
- Can a ring-shaped network of HH neurons generate propagating sequential activity?
- How do input current, excitatory and inhibitory synaptic conductances, and adaptation conductance affect sequence duration?

## Core model

The thesis characterizes both a leaky integrate-and-fire (LIF) model and a conductance-based HH model. The full HH-type network model is the central model used for the network simulations.

For neuron population $x$, with $\theta$ identifying a neuron within that population, the membrane equation is

```math
C_m \frac{du^x(\theta,t)}{dt}
= I^x(\theta,t)
- I_{\mathrm{Na}}
- I_{\mathrm K}
- I_{\mathrm L}
- I_{\mathrm A}
- I_{\mathrm{NaP}}
- I_z .
```

The currents include:

- Sodium, potassium, and leak currents
- An A-current $I_A$, which reduces neuronal gain
- A persistent sodium current $I_{\mathrm{NaP}}$
- A slow potassium current $I_z$, which produces adaptation
- Synaptic input from excitatory and inhibitory neurons

The slow potassium adaptation current is

```math
I_z = g_z z(u-u_K),
```

with activation dynamics

```math
\frac{dz}{dt}
= \frac{z_{\infty}(u)-z}{\tau_z},
\qquad
z_{\infty}(u)
= \frac{1}{1+\exp[-0.7(u+70)]},
```

where $g_z$ is the adaptation conductance and $\tau_z=60$ ms. Increasing $g_z$ strengthens adaptation and suppresses activity over time.

For communication between populations,

```math
I^x(\theta,t)
= I^{xy}(\theta,t)
+ I^{xx}(\theta,t)
+ I^{x0}(\theta,t),
```

where $I^{xy}$ is input from population $y$, $I^{xx}$ is recurrent input within population $x$, and $I^{x0}$ is external input.

## Network architecture

The network contains excitatory and inhibitory populations with:

- Excitatory neurons connected unidirectionally in a ring: neuron 1 activates neuron 2, through neuron 6, which activates neuron 1 again.
- Each inhibitory neuron receiving input from three nearby excitatory neurons.
- All inhibitory neurons inhibiting all inhibitory neurons.
- All inhibitory neurons inhibiting all excitatory neurons.
- External input applied only to the first excitatory neuron for the initial 50 ms.

The thesis used the network connectivity and several parameters from Sompolinsky's conductance-based model as a starting point.

## Results

### Single-neuron characterization

- The LIF model produced action potentials when input crossed a threshold and showed a monotonically increasing firing rate as input current increased.
- Adding noise enabled near-threshold input to generate spikes and increased firing-rate variability.
- An adaptation current added to the LIF model produced SFA: the inter-spike interval (ISI) increased between successive spikes.
- Adaptation gain and adaptation time constant had the strongest influence on LIF firing rate. Higher gain and longer time constants generally maintained stronger suppression and reduced firing.
- Adaptation coupling also reduced firing rate for lower adaptation gains.
- The HH model produced a type-2 input-output relationship: it began firing at a threshold above which its firing rate increased with input.
- The inhibitory HH neuron had a higher threshold and lower firing rate than the excitatory neuron for the same input.
- Adding the slow potassium current $I_z$ to the excitatory HH neuron increased the ISI over the spike train, demonstrating SFA. The inhibitory neuron did not implement this adaptation current.

### Sequential activity

The ring-shaped HH network produced clear propagating sequences, visible as bursts of activity moving from neuron to neuron on raster plots.

- External input current did not have a clear influence on sequence duration. Once activity entered the network, propagation was governed mainly by the synaptic network.
- Excitatory conductance showed a slight tendency to shorten sequence duration: sequences propagated somewhat faster as excitatory conductance increased.
- Inhibitory conductance did not show a clear mean effect across the tested range, although high inhibitory conductance could suppress propagation entirely.
- Adaptation conductance $g_z$ was the strongest and clearest network-level effect: increasing adaptation conductance increased sequence duration in the excitatory population.
- Later sequences in a simulation were generally longer than earlier sequences, consistent with adaptation accumulating during sustained activity.

## Discussion

The results support the hypothesis that SFA can influence the time scale of propagating neural activity. At the single-neuron level, adaptation parameters reduce firing rate and increase ISI. At the network level, stronger adaptation conductance slows or prolongs propagated sequences, acting as a negative-feedback mechanism that reduces activity over time.

The weak influence of external input is consistent with the model's connectivity: input is only briefly applied to the first excitatory neuron. Propagation then depends on synaptic coupling and the resulting population dynamics rather than continued external drive.

The excitatory population appears to dominate the propagation time scale more strongly than the inhibitory population. Inhibition stabilizes the network and can prevent activity from propagating when sufficiently strong, but the tested inhibitory conductance range did not produce a consistent trend in mean sequence duration.

## Interpretations and limitations

The modeled sequences occur on a faster time scale than the ultraslow (< 0.1 Hz) MEC oscillations discussed in the thesis. The network is also small, with six neurons in each population, and uses all-or-nothing synaptic connections.

Accordingly, the thesis does not claim to reproduce ultraslow oscillations directly. Instead, it demonstrates a mechanism that can move activity toward slower time scales and identifies parameters that deserve further study.

Future extensions could include:

- Larger networks and substantially longer simulations
- Graded, spatially structured synaptic weights
- Bidirectional excitatory connectivity
- Additional or slower adaptation currents
- A systematic search across input-current and conductance parameter ranges

## Repository contents

- `main.tex` — complete thesis document
- `Chapters/` — thesis chapters in LaTeX
- `figures/` — figures generated for the thesis
- `bibliography.bib` — bibliography
- [Modelling-adaptation-Ultraslow-oscillations](https://github.com/edgartandberg/Modelling-adaptation-Ultraslow-oscillations) — MATLAB code for simulating the LIF and HH models and reproducing the network results
