# GX-TGVAE
Current Status: Methodology and Architecture Design Completed. Implementation (PyTorch) is in progress.

GraphXForm-based Transformer Graph VAE for Chemically Valid Molecular Design


A novel deep generative model for molecular design that combines the strengths of TGVAE's encoder and GraphXForm's decoder, enabling diverse and chemically valid molecular generation through latent space manipulation.

## 🌟 Overview

GX-TGVAE addresses the fundamental trade-off between **novelty** and **chemical validity** in molecular generative models. By integrating:
- **TGVAE's Transformer-GAT hybrid encoder** for rich graph representation learning
- **GraphXForm's sequential decoder** with action masking for valence-constrained generation

This architecture enables smooth latent space interpolation while maintaining strict valence feasibility through hard constraints.

## ✨ Key Features

- **🔬 Valence-Constrained Generation**: Action masking ensures generated molecules satisfy valence rules by construction (invalid actions have exactly zero probability)
- **🧬 Latent Space Exploration**: VAE framework enables diverse molecular generation through latent variable sampling and interpolation
- **🚀 Efficient Representation**: Sparse matrix format (instead of dense adjacency matrices) for scalable processing
- **🎯 Flexible Architecture**: Two decoder variants:
  - Virtual Atom injection method
  - Cross-attention mechanism
- **📊 Theoretical Grounding**: Canonical ordering + autoregressive decomposition avoids graph isomorphism problems

## 🏗️ Architecture

```
Input Molecule → Encoder (Transformer + GAT) → Latent Space (z)
                                                      ↓
                                    Decoder (GraphXForm + Action Masking)
                                                      ↓
                                              Generated Molecule
```

### Encoder
- **Hybrid Transformer-GAT layers** capture both local and global molecular features
- **Sparse matrix representation** for computational efficiency
- Projects to continuous latent space with reparameterization trick

### Decoder
- **Sequential graph construction** from empty graph (∅)
- **Action space**: ADDATOM_FIRST, ADDATOM, ADDBOND, DONTCHANGE
- **Action masking** enforces valence constraints at every generation step
- Two injection methods for latent variable z:
  - Concatenation + MLP into virtual atom
  - Cross-attention mechanism

### Loss Function
```
L_total = L_recon + β · D_KL(q(z|G) || p(z))
```
- **Reconstruction loss**: Cross-entropy over action sequences
- **KL divergence**: Regularizes latent space to standard Gaussian
- **β parameter**: Controls trade-off (β-VAE framework)
