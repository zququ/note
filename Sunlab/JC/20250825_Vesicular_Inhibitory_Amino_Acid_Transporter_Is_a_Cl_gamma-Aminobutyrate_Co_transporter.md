<style>
blockquote {
color: #FF79C6 !important;
border-left: 4px solid #FF79C6 !important;
}
</style>

![Title](assets/2025-08-22-15-10-56.png)

# Abstract

The vesicular inhibitory amino acid transporter (VIAAT) is a synaptic vesicle protein responsible for the vesicular storage of $\gamma$-aminobutyrate (GABA) and glycine which plays an essential role in GABAergic and glycinergic neurotransmission.

> VIAAT 又称 VGAT SLC32A1，依赖V-ATPase 建立的质子电化学梯度。

- Proteoliposomes containing purified VIAAT actively took up GABA upon formation of membrane potential ($\Delta\psi$) (positive inside) but not $\Delta$pH.

- VIAAT-mediated GABA uptake had an absolute requirement for Cl<sup>-</sup> and actually accompanied Cl<sup>-</sup> movement.

- One GABA molecule and two Cl<sup>-</sup> equivalents were transported during one transport cycle.

- Glu<sup>213</sup> was specificaly mutated to alanine completely lost the ability to take up both GABA and Cl<sup>-</sup>.

```mermaid
flowchart TD
  subgraph Presynaptic_Neuron[突触前神经元]
    Cyt[Cytosol GABA 胞质GABA]
    VATP[V-ATPase 建立 H+ 电化学梯度]
    Hgrad[ΔpH 与 ΔΨi]
    VGAT[VGAT VIAAT SLC32A1 囊泡装填]
    Ves[突触小泡 GABA 已装填]
  end

  subgraph Synaptic_Cleft[突触间隙]
    Cleft[GABA 间隙]
  end

  subgraph Astrocyte[星形胶质细胞]
    GAT3[GAT-3 SLC6A11 Na+/Cl- 共转运\n常用抑制剂 SNAP-5114]
    Acyt[Astrocyte cytosol 胶质胞质]
  end

  subgraph Perivascular_Barrier[软脑膜与血管周围]
    GAT2[GAT-2 SLC6A13]
  end

  subgraph Neuron_Glia_Membrane[神经元与胶质细胞质膜]
    GAT1[GAT-1 SLC6A1 Na+/Cl- 共转运\n选择性抑制剂 Tiagabine]
    BGT1[BGT-1 SLC6A12 甜菜碱与 GABA 转运\n高渗环境可上调]
  end

  VATP --> Hgrad
  Hgrad -.驱动.-> VGAT
  Cyt --> VGAT
  VGAT --> Ves
  Ves -- 外排 exocytosis --> Cleft

  Cleft -->|Na+/Cl- 共转运| GAT1
  Cleft -->|Na+/Cl- 共转运| GAT3
  Cleft --> GAT2
  Cleft --> BGT1

  GAT1 --> Cyt
  GAT3 --> Acyt
  GAT2 --> Acyt
  BGT1 --> Acyt

  Cyt -.膜去极化或细胞内 Na+ 上升可反向转运.-> Cleft
  Acyt -.条件性反向转运.-> Cleft
```






