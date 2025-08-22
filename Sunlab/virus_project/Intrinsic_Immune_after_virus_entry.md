```mermaid
flowchart TD
  PAMP["PAMP Pathogen-Associated Molecular Pattern 病原相关分子模式"]

  subgraph PM[质膜 Plasma membrane]
    TLR2["TLR2 Toll-like receptor 2 Toll样受体2"]
    TLR4["TLR4 Toll-like receptor 4 Toll样受体4"]
  end

  subgraph ENDO[内体 溶酶体 Endosome Lysosome]
    TLR3["TLR3 Toll-like receptor 3 Toll样受体3"]
    TLR7["TLR7 Toll-like receptor 7 Toll样受体7"]
    TLR8["TLR8 Toll-like receptor 8 Toll样受体8"]
    TLR9["TLR9 Toll-like receptor 9 Toll样受体9"]
  end

  subgraph CYTO[胞质 Cytosol]
    MyD88["MyD88 myeloid differentiation primary response 88 髓样分化初始反应蛋白88"]
    TRIF["TRIF TIR-domain-containing adapter-inducing IFN-β 含TIR结构域诱导干扰素β适配蛋白"]
    TBK1["TBK1 IKKε TANK-binding kinase 1 IκB kinase ε"]
    IKK["IKK complex IκB kinase complex IκB激酶复合体"]
    IRF["IRF3 IRF7 Interferon Regulatory Factor 3 7 干扰素调节因子3 7"]
    NFKB["NF-κB Nuclear Factor kappa-B 核因子κB"]
  end

  subgraph EXT[细胞外 分泌 Extracellular]
    IFN["IFN-α IFN-β IFN-λ Interferon α β λ 干扰素α β λ"]
  end

  subgraph JAKSTAT[受体放大 JAK STAT]
    IFNAR["IFNAR1 IFNAR2 Interferon α β receptor 干扰素α β受体"]
    IFNLR["IFNLR1 IL-10R2 Interferon λ receptor 1 Interleukin 10 receptor 2 干扰素λ受体1 白细胞介素10受体2"]
    JS["JAK STAT Janus kinase Signal Transducer and Activator of Transcription Janus激酶 信号转导与转录激活因子"]
    ISG["ISG Interferon-Stimulated Genes 干扰素刺激基因 上调"]
  end

  PAMP -->|recognize 结合| TLR2
  PAMP --> TLR4
  PAMP --> TLR3
  PAMP --> TLR7
  PAMP --> TLR8
  PAMP --> TLR9

  TLR2 --> MyD88
  TLR4 --> MyD88
  TLR4 -. 内吞后 .-> TRIF
  TLR3 --> TRIF
  TLR7 --> MyD88
  TLR8 --> MyD88
  TLR9 --> MyD88

  MyD88 --> IKK
  MyD88 -->|TLR7 TLR9 主要| IRF
  TRIF --> TBK1
  TRIF --> IKK
  TBK1 --> IRF
  IKK --> NFKB

  IRF --> IFN
  NFKB --> IFN
  NFKB --> Cytokines["炎症因子 TNF IL-6 CXCL10 等"]

  IFN --> IFNAR
  IFN --> IFNLR
  IFNAR --> JS
  IFNLR --> JS
  JS --> ISG
```



```mermaid
flowchart TD
  PAMP["PAMP Pathogen Associated Molecular Patterns"]

  subgraph Plasma membrane
    TLR2["TLR2 Toll like receptor 2"]
    TLR4["TLR4 Toll like receptor 4"]
  end

  subgraph Endosome Lysosome
    TLR3["TLR3 Toll like receptor 3"]
    TLR7["TLR7 Toll like receptor 7"]
    TLR8["TLR8 Toll like receptor 8"]
    TLR9["TLR9 Toll like receptor 9"]
  end

  subgraph Cytosol
    RIGI["RIG I Retinoic acid Inducible Gene I"]
    MDA5["MDA5 Melanoma Differentiation Associated protein 5"]
    LGP2["LGP2 Laboratory of Genetics and Physiology 2"]
    cGAS["cGAS cyclic GMP AMP synthase"]
    cGAMP["cGAMP second messenger"]
    MAVS["MAVS Mitochondrial Antiviral Signaling protein"]
    MyD88["MyD88 myeloid differentiation primary response 88"]
    TRIF["TRIF TIR domain containing adapter inducing IFN beta"]
    STING["STING Stimulator of Interferon Genes"]
    TBK1["TBK1 and IKK epsilon"]
    IKK["IKK complex IKK alpha IKK beta NEMO"]
    IRF["IRF3 and IRF7"]
    NFKB["NF kappaB"]
  end

  subgraph Secreted
    IFN["IFN alpha beta lambda"]
    Cytokines["TNF IL 6 CXCL10 and others"]
  end

  subgraph JAK STAT amplification
    IFNAR["IFNAR1 IFNAR2"]
    IFNLR["IFNLR1 IL 10R2"]
    JAKSTAT["JAK STAT pathway"]
    ISG["ISG Interferon Stimulated Genes"]
  end

  subgraph Effectors
    PKR["PKR eIF2 alpha phosphorylation"]
    OAS["OAS RNase L"]
    ISG20["ISG20 exonuclease"]
    ZAP["ZAP zinc finger antiviral protein"]
    IFITM["IFITM fusion restriction"]
    BST2["BST2 tetherin budding block"]
    MX["MxA Mx1 capsid restriction"]
    TRIM["TRIM E3 ubiquitin ligases"]
    VIPERIN["Viperin RSAD2 lipid raft disruption"]
    AUTOPH["Selective autophagy xenophagy"]
  end

  subgraph Cell fate
    APOPT["Apoptosis caspase 9 caspase 3"]
    NECRO["Necroptosis RIPK3 MLKL"]
    PYRO["Pyroptosis NLRP3 AIM2 ASC caspase 1 GSDMD"]
  end

  subgraph Feedback
    SOCS["SOCS1 SOCS3"]
    USP18["USP18"]
    A20["A20 TNFAIP3"]
    ADAR1["ADAR1"]
  end

  subgraph Viral antagonists
    NS1["NS1 influenza A"]
    VW["V and W paramyxovirus"]
    E3K3["E3L K3L vaccinia"]
  end

  %% Recognition
  PAMP --> TLR2
  PAMP --> TLR4
  PAMP --> TLR3
  PAMP --> TLR7
  PAMP --> TLR8
  PAMP --> TLR9
  PAMP --> RIGI
  PAMP --> MDA5
  PAMP --> cGAS

  %% Adapters and kinases
  RIGI --> MAVS
  MDA5 --> MAVS
  TLR2 --> MyD88
  TLR4 --> MyD88
  TLR4 -. endocytosis .-> TRIF
  TLR3 --> TRIF
  TLR7 --> MyD88
  TLR8 --> MyD88
  TLR9 --> MyD88
  cGAS --> cGAMP --> STING
  MAVS --> TBK1
  TRIF --> TBK1
  STING --> TBK1
  MyD88 --> IKK
  TBK1 --> IRF
  IKK --> NFKB

  %% Outputs
  IRF --> IFN
  NFKB --> IFN
  NFKB --> Cytokines

  %% Amplification
  IFN --> IFNAR
  IFN --> IFNLR
  IFNAR --> JAKSTAT
  IFNLR --> JAKSTAT
  JAKSTAT --> ISG

  %% Effectors
  ISG --> PKR
  ISG --> OAS
  ISG --> ISG20
  ISG --> ZAP
  ISG --> IFITM
  ISG --> BST2
  ISG --> MX
  ISG --> TRIM
  ISG --> VIPERIN
  ISG --> AUTOPH

  %% Cell fate
  ISG --> APOPT
  ISG --> NECRO
  ISG --> PYRO

  %% Feedback
  ISG -. negative feedback .-> SOCS
  IFNAR -. negative feedback .-> USP18
  NFKB -. negative feedback .-> A20
  PAMP -. editing and tolerance .-> ADAR1

  %% Viral antagonism
  NS1 -. inhibits .-> RIGI
  NS1 -. inhibits .-> IRF
  VW  -. inhibits .-> MDA5
  VW  -. inhibits .-> JAKSTAT
  E3K3 -. inhibits .-> PKR
```


```mermaid
flowchart LR
  PAMP["PAMP Pathogen Associated Molecular Patterns"]

  subgraph Plasma membrane
    TLR2["TLR2 Toll like receptor 2"]
    TLR4["TLR4 Toll like receptor 4"]
  end

  subgraph Endosome Lysosome
    TLR3["TLR3 Toll like receptor 3"]
    TLR7["TLR7 Toll like receptor 7"]
    TLR8["TLR8 Toll like receptor 8"]
    TLR9["TLR9 Toll like receptor 9"]
  end

  subgraph Cytosol
    RIGI["RIG I Retinoic acid Inducible Gene I"]
    MDA5["MDA5 Melanoma Differentiation Associated protein 5"]
    LGP2["LGP2 Laboratory of Genetics and Physiology 2"]
    cGAS["cGAS cyclic GMP AMP synthase"]
    cGAMP["cGAMP second messenger"]
    MAVS["MAVS Mitochondrial Antiviral Signaling protein"]
    MyD88["MyD88 myeloid differentiation primary response 88"]
    TRIF["TRIF TIR domain containing adapter inducing IFN beta"]
    STING["STING Stimulator of Interferon Genes"]
    TBK1["TBK1 and IKK epsilon"]
    IKK["IKK complex IKK alpha IKK beta NEMO"]
    IRF["IRF3 and IRF7"]
    NFKB["NF kappaB"]
  end

  subgraph Secreted
    IFN["IFN alpha beta lambda"]
    Cytokines["TNF IL 6 CXCL10 and others"]
  end

  subgraph JAK STAT amplification
    IFNAR["IFNAR1 IFNAR2"]
    IFNLR["IFNLR1 IL 10R2"]
    JAKSTAT["JAK STAT pathway"]
    ISG["ISG Interferon Stimulated Genes"]
  end

  subgraph Effectors
    PKR["PKR eIF2 alpha phosphorylation"]
    OAS["OAS RNase L"]
    ISG20["ISG20 exonuclease"]
    ZAP["ZAP zinc finger antiviral protein"]
    IFITM["IFITM fusion restriction"]
    BST2["BST2 tetherin budding block"]
    MX["MxA Mx1 capsid restriction"]
    TRIM["TRIM E3 ubiquitin ligases"]
    VIPERIN["Viperin RSAD2 lipid raft disruption"]
    AUTOPH["Selective autophagy xenophagy"]
  end

  subgraph Cell fate
    APOPT["Apoptosis caspase 9 caspase 3"]
    NECRO["Necroptosis RIPK3 MLKL"]
    PYRO["Pyroptosis NLRP3 AIM2 ASC caspase 1 GSDMD"]
  end

  subgraph Feedback
    SOCS["SOCS1 SOCS3"]
    USP18["USP18"]
    A20["A20 TNFAIP3"]
    ADAR1["ADAR1"]
  end

  subgraph Viral antagonists
    NS1["NS1 influenza A"]
    VW["V and W paramyxovirus"]
    E3K3["E3L K3L vaccinia"]
  end

  %% Recognition
  PAMP --> TLR2
  PAMP --> TLR4
  PAMP --> TLR3
  PAMP --> TLR7
  PAMP --> TLR8
  PAMP --> TLR9
  PAMP --> RIGI
  PAMP --> MDA5
  PAMP --> cGAS

  %% Adapters and kinases
  RIGI --> MAVS
  MDA5 --> MAVS
  TLR2 --> MyD88
  TLR4 --> MyD88
  TLR4 -. endocytosis .-> TRIF
  TLR3 --> TRIF
  TLR7 --> MyD88
  TLR8 --> MyD88
  TLR9 --> MyD88
  cGAS --> cGAMP --> STING
  MAVS --> TBK1
  TRIF --> TBK1
  STING --> TBK1
  MyD88 --> IKK
  TBK1 --> IRF
  IKK --> NFKB

  %% Outputs
  IRF --> IFN
  NFKB --> IFN
  NFKB --> Cytokines

  %% Amplification
  IFN --> IFNAR
  IFN --> IFNLR
  IFNAR --> JAKSTAT
  IFNLR --> JAKSTAT
  JAKSTAT --> ISG

  %% Effectors
  ISG --> PKR
  ISG --> OAS
  ISG --> ISG20
  ISG --> ZAP
  ISG --> IFITM
  ISG --> BST2
  ISG --> MX
  ISG --> TRIM
  ISG --> VIPERIN
  ISG --> AUTOPH

  %% Cell fate
  ISG --> APOPT
  ISG --> NECRO
  ISG --> PYRO

  %% Feedback
  ISG -. negative feedback .-> SOCS
  IFNAR -. negative feedback .-> USP18
  NFKB -. negative feedback .-> A20
  PAMP -. editing and tolerance .-> ADAR1

  %% Viral antagonism
  NS1 -. inhibits .-> RIGI
  NS1 -. inhibits .-> IRF
  VW  -. inhibits .-> MDA5
  VW  -. inhibits .-> JAKSTAT
  E3K3 -. inhibits .-> PKR
```


```mermaid
flowchart LR
  VLP["VLP no genome"]

  subgraph Plasma membrane
    TLR2["TLR2"]
    TLR4["TLR4"]
    CLR["CLR"]
  end

  subgraph Endosome Lysosome
    TLR3["TLR3"]
    TLR7["TLR7"]
    TLR8["TLR8"]
    TLR9["TLR9"]
  end

  subgraph Cytosol
    RIGI["RIG-I"]
    MDA5["MDA5"]
    LGP2["LGP2"]
    cGAS["cGAS"]
    MAVS["MAVS"]
    STING["STING"]
    MyD88["MyD88"]
    TRIF["TRIF"]
    TBK1["TBK1 IKKε"]
    IKK["IKKα IKKβ NEMO"]
    IRF["IRF3 IRF7"]
    NFKB["NF-κB"]
  end

  subgraph Secreted
    IFN["IFN-I IFN-III"]
    Cytokines["TNF IL-6 CXCL10"]
  end

  subgraph JAK STAT
    IFNAR["IFNAR"]
    JAKSTAT["JAK STAT"]
    ISG["ISG"]
  end

  subgraph Effectors
    IFITM["IFITM"]
    BST2["BST2"]
  end

  %% recognition by surface receptors
  VLP --> TLR2
  VLP --> TLR4
  VLP --> CLR

  %% adapters
  TLR2 --> MyD88
  TLR4 --> MyD88
  TLR4 -. endocytosis .-> TRIF

  %% kinases and TFs
  MyD88 --> IKK
  TRIF --> TBK1
  IKK --> NFKB
  TBK1 --> IRF

  %% outputs
  NFKB --> Cytokines
  IRF -. weak IFN .-> IFN

  %% amplification
  IFN -. weak .-> IFNAR
  IFNAR -. weak .-> JAKSTAT
  JAKSTAT -. weak .-> ISG
  ISG -. weak .-> IFITM
  ISG -. weak .-> BST2

  %% disabled nucleic-acid sensors
  VLP -. no RNA DNA .-> TLR3
  VLP -. no RNA DNA .-> TLR7
  VLP -. no RNA DNA .-> TLR8
  VLP -. no DNA CpG .-> TLR9
  VLP -. no RNA .-> RIGI
  VLP -. no RNA .-> MDA5
  VLP -. no DNA .-> cGAS
  RIGI -. off .-> MAVS
  cGAS -. off .-> STING

  %% styling
  classDef off fill:#f5f5f5,stroke:#cccccc,color:#999,stroke-dasharray:3 3;
  classDef weak fill:#fffbea,stroke:#f0c36d,color:#b58900,stroke-dasharray:5 3;

  class TLR3,TLR7,TLR8,TLR9,RIGI,MDA5,LGP2,cGAS,MAVS,STING off
  class IFN,IFNAR,JAKSTAT,ISG,IFITM,BST2 weak
```
