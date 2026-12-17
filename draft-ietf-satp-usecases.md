---

stand_alone: yes
pi:
  rfcedstyle: yes
  toc: yes
  tocindent: yes
  tocdepth: 4
  sortrefs: yes
  symrefs: yes
  strict: yes
  comments: yes
  inline: yes
  text-list-symbols: o-*+
  compact: yes
  subcompact: no

title: Secure Asset Transfer (SAT) Use Cases
abbrev: SAT Use Cases
docname: draft-ietf-satp-usecases-latest
category: info

ipr: trust200902
area: "Applications and Real-Time"
workgroup: "Secure Asset Transfer Protocol"

stream: IETF
keyword: Internet-Draft
consensus: true

venue:
  group: "Secure Asset Transfer Protocol"
  type: "Working Group"
  mail: "sat@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/sat/"
  github: "ietf-satp/draft-ietf-satp-usecases"
  latest: "https://ietf-satp.github.io/draft-ietf-satp-usecases/draft-ietf-satp-usecases.html"

author:
  -
    ins: V. Ramakrishna
    name: Venkatraman Ramakrishna
    organization: IBM Research
    email: vramakr2@in.ibm.com
  -
    ins: T. Hardjono
    name: Thomas Hardjono
    organization: MIT
    email: hardjono@mit.edu
  -
    ins: C. Liu
    name: Chunchi (Peter) Liu
    organization: Huawei
    email: liuchunchi@huawei.com

informative:
  Abebe19:
    author:
    - ins: E. Abebe
    - ins: D. Behl
    - ins: C. Govindarajan
    - ins: Y. Hu
    - ins: D. Karunamoorthy
    - ins: P. Novotny
    - ins: V. Pandit
    - ins: V. Ramakrishna
    - ins: C. Vecchiola
    date: December 2019
    target: https://arxiv.org/abs/1911.01064
    title: Enabling Enterprise Blockchain Interoperability with Trusted Data Transfer (Middleware 2019 - Industry Track)
  Aug23:
    author:
    - ins: A. Augusto
    - ins: R. Belchior
    - ins: I. Kocsis
    - ins: L. Gönczy
    - ins: A. Vasconcelos
    - ins: M. Correia
    date: 2023
    target: https://www.techrxiv.org/doi/full/10.36227/techrxiv.21809430.v2
    title: 'CBDC bridging between Hyperledger Fabric and permissioned EVM-based blockchains, 2023 IEEE International Conference on Blockchain and Cryptocurrency (ICBC), Dubai, United Arab Emirates, 2023'
  BISCBDC:
    author:
    - ins: Bank of Canada
    - ins: European Central Bank
    - ins: Bank of Japan
    - ins: Sveriges Riksbank
    - ins: Swiss National Bank
    - ins: Bank of England
    - ins: Board of Governors of the Federal Reserve
    - ins: Bank for International Settlements
    date: October 2020
    target: https://www.bis.org/publ/othp33.htm
    title: 'Central bank digital currencies: foundational principles and core features. Bank for International Settlements, BIS Report'
  BISCBP:
    author:
    - ins: Bank for International Settlements
    - ins: Committee on Payments and Market Infrastructures
    - ins: Innovation Hub
    - ins: International Monetary Fund
    - ins: World Bank Group
    date: July 2021
    target: https://www.bis.org/publ/othp38.htm
    title: Central bank digital currencies for cross-border payments. Bank for International Settlements, Report to the G20
  BISDeFi:
    author:
    - ins: R. Auer
    - ins: B. Haslhofer
    - ins: S. Kitzler
    - ins: P. Saggese
    - ins: F. Victor
    target: https://www.bis.org/publ/work1066.htm
    title: The Technology of Decentralized Finance (DeFi). Bank for International Settlements, BIS Working Paper No. 1066
  BISMCBDC:
    author:
    - ins: R. Auer
    - ins: P. Haene
    - ins: H. Holden
    date: March 2021
    target: https://www.bis.org/publ/bppdf/bispap115.htm
    title: Multi-CBDC arrangements and the future of cross-border payments. Bank for International Settlements, BIS Paper No. 115
  BISRCBDC:
    author:
    - ins: R. Auer
    - ins: R. Boehme
    date: March 2020
    target: https://www.bis.org/publ/qtrpdf/r_qt2003j.htm
    title: The technology of retail central bank digital currency. Bank for International Settlements, BIS Quarterly Review
  Bitcoin:
    author:
    target: https://bitcoin.org/
    title: 'Bitcoin - Open source P2P money'
  BKYC:
    author:
    - ins: K. Bhaskaran
    - ins: P. Ilfrich
    - ins: D. Liffman
    - ins: C. Vecchiola
    - ins: P. Jayachandran
    - ins: A. Kumar
    - ins: F. Lim
    - ins: K. Nandakumar
    - ins: Z. Qin
    - ins: V. Ramakrishna
    - ins: E. GS Teo
    - ins: C. H. Suen
    date: April 17, 2018
    target: https://ieeexplore.ieee.org/document/8360358
    title: Double-Blind Consent-Driven Data Sharing on Blockchain. First IEEE Workshop on Blockchain Technologies and Applications (BTA) 2018, Co-located with 2018 IEEE International Conference on Cloud Engineering (IC2E)
  BVGC20:
    author:
    - ins: R. Belchior
    - ins: A. Vasconcelos
    - ins: S. Guerreiro
    - ins: M. Correia
    date: May 2020
    target: https://arxiv.org/abs/2005.14282v2
    title: 'A Survey on Blockchain Interoperability: Past, Present, and Future Trends'
  CatenaX:
    author:
    - ins: Catena-X
    date: 2025
    target: https://catena-x.net/
    title: Catena-X is the first globally trusted and collaborative data ecosystem for the automotive industry
  CBOE:
    author:
    - ins: Gordon Scott
    date: May 26, 2026
    target: https://www.investopedia.com/terms/c/cboe.asp
    title: "Understanding the CBOE: The World's Foremost Options Exchange (Investopedia)"
  CNDatInf:
    author:
    - ins: Xinhua
    date: November 2024
    target: https://english.www.gov.cn/news/202411/23/content_WS67417342c6d0868f4e8ed59e.html
    title: Data infrastructure blueprint unveiled
  CNMeas:
    author:
    - ins: Xinhua
    date: December 2022
    target: https://english.www.gov.cn/policies/latestreleases/202212/19/content_WS63a17f7dc6d0a757729e49bd.html
    title: China unveils measures to build basic systems for data
  DSP:
    author:
    - ins: International Data Spaces Association
    date: 2025
    target: https://internationaldataspaces.org/offers/dataspace-protocol/
    title: 'Advancing interoperability: the Dataspace Protocol'
  EclDS:
    author:
    - ins: Eclipse Foundation
    date: 2025
    target: https://projects.eclipse.org/working-group/eclipse-dataspace
    title: Eclipse Dataspace Working Group
  ERC721:
    author:
    - ins: Ethereum.org
    date: November 19, 2023
    target: https://ethereum.org/en/developers/docs/standards/tokens/erc-721/
    title: ERC-721 Non-Fungible Token Standard.
  Ethereum:
    author:
    target: https://ethereum.org/
    title: Ethereum
  GaiaX:
    author:
    - ins: Gaia-X, European Association for Data and Cloud AISBL
    date: 2025
    target: https://gaia-x.eu/wp-content/uploads/2025/01/Gaia-X-Brochure_Overview-2025.pdf
    title: Together towards a federated and secure data infrastructure
  HLB:
    author:
    target: https://www.lfdecentralizedtrust.org/projects/besu
    title: Hyperledger Besu
  HLC:
    author:
    - ins: P. Somogyvari
    - ins: J. S. Sasan
    - ins: I. Sato
    - ins: T. Takeuchi
    - ins: V. Ramakrishna
    - ins: S. Nishad
    - ins: K. Narayanam
    - ins: D. Vinayagamurthy
    date: November 2022
    target: https://www.lfdecentralizedtrust.org/blog/2022/11/07/introducing-hyperledger-cacti-a-multi-faceted-pluggable-interoperability-framework
    title: Introducing Hyperledger Cacti, a multi-faceted pluggable interoperability framework. Linux Foundation Decentralized Trust Blog
  HLF:
    author:
    - ins: E. Androulaki
    - ins: A. Barger
    - ins: V. Bortnikov
    - ins: C. Cachin
    - ins: K. Christidis
    - ins: A. De Caro
    - ins: D. Enyeart
    - ins: C. Ferris
    - ins: G. Laventman
    - ins: Y. Manevich
    - ins: S. Muralidharan
    - ins: C. Murthy
    - ins: B. Nguyen
    - ins: M. Sethi
    - ins: G. Singh
    - ins: K. Smith
    - ins: A. Sorniotti
    - ins: C. Stathakopoulou
    - ins: M. Vukolic
    - ins: S. Weed Cocco
    - ins: J. Yellick
    date: April 2018
    target: https://dl.acm.org/doi/pdf/10.1145/3190508.3190538
    title: 'Hyperledger Fabric: A Distributed Operating System for Permissioned Blockchains (EuroSys 2018)'
  HTLC21:
    author:
    date:
    target: https://en.bitcoin.it/wiki/Hash_Time_Locked_Contracts
    title: Hash Time Locked Contracts, Bitcoin Wiki
  IDSA:
    author:
    - ins: International Data Spaces Association
    date: 2025
    target: https://internationaldataspaces.org/why/international-standards/
    title: 'International Standards: Worldwide access, European principles'
  IFT:
    author:
    - ins: LF Decentralized Trust
    date: 2019
    target: https://www.lfdecentralizedtrust.org/case-studies/walmart-case-study
    title: 'Case Study: How Walmart brought unprecedented transparency to the food supply chain with Hyperledger Fabric'
  MP:
    author:
    - ins: P. Ignatova
    date: December 12, 2019
    target: https://www.tradefinanceglobal.com/posts/marco-polo-network-successfully-completes-largest-blockchain-open-account-trade-finance-trial-on-r3s-corda-platform/
    title: Marco Polo Network successfully completes largest Blockchain Open Account Trade Finance Trial on R3's Corda platform, Trade Finance Global
  MPEnd:
    author:
    - ins: Eleanor Wragg
    date: February 23, 2023
    target: https://www.gtreview.com/news/top-stories/marco-polo-brings-in-liquidators-as-funds-run-dry/
    title: Marco Polo brings in liquidators as funds run dry
  Netflix:
    author:
    target: https://www.netflix.com
    title: Netflix
  NFT:
    author:
    - ins: Rakesh Sharma
    date: December 31, 2025
    target: https://www.investopedia.com/non-fungible-tokens-nft-5115211
    title: 'Non-Fungible Token (NFT): What It Means and How It Works (Investopedia)'
  OCC:
    author:
    - ins: Adam Hayes
    date: October 6, 2022
    target: https://www.investopedia.com/terms/o/occ.asp
    title: 'Options Clearing Corporation (OCC): Meaning, Overview, History (Investopedia)'
  PUbin:
    author:
    - ins: Bank of America Merrill Lynch
    - ins: BCS Information Systems
    - ins: Credit Suisse
    - ins: DBS Bank
    - ins: HSBC
    - ins: J.P. Morgan
    - ins: Mitsubishi UFJ Financial Group
    - ins: OCBC Bank
    - ins: R3
    - ins: Singapore Exchange
    - ins: UOB Bank
    date: 2017
    target: https://www.mas.gov.sg/-/media/mas/projectubin/project-ubin--sgd-on-distributed-ledger.pdf
    title: 'The future is here: Project Ubin: SGD on Distributed Ledger. Deloitte and Monetary Authority of Singapore (MAS), Report'
  R3C:
    author:
    - ins: M. Hearn
    - ins: R. G. Brown
    date: August 2019
    target: https://docs.r3.com/en/pdf/corda-technical-whitepaper.pdf
    title: 'Corda: A Distributed Ledger'
  RFC2250: RFC2250
  RFC2435: RFC2435
  RFC6683: RFC6683
  SKYC:
    author:
    - ins: M. Curry
    date: August 7, 2018
    target: https://www.linkedin.com/pulse/blockchain-kyc-game-changing-regtech-innovation-michael-curry/
    title: 'Blockchain for KYC: Game-changing RegTech innovation'
  STN:
    author:
    - ins: Stellar Development Foundation
    date: 2022
    target: https://www.stellar.org/
    title: 'Stellar – Blockchain Network for DeFi, Payments & Asset Tokenization'
  StOpt:
    author:
    - ins: James Chen
    date: July 20, 2026
    target: https://www.investopedia.com/terms/s/stockoption.asp
    title: 'Understanding Stock Options: Trading Basics and Practical Examples (Investopedia)'
  TL:
    author:
    - ins: Maersk
    date: 2022
    target: https://www.maersk.com/~/media_sc9/maersk/local-information/files/west-central-asia/india/tradelens-solution-brief.pdf
    title: 'TradeLens - Solution Brief: Edition Two'
  TLNews:
    author:
    - ins: Maersk
    date: November 29, 2022
    target: https://www.maersk.com/news/articles/2022/11/29/maersk-and-ibm-to-discontinue-tradelens
    title: 'A.P. Moller - Maersk and IBM to discontinue TradeLens, a blockchain-enabled global trade platform'
  WBGCBP:
    author:
    date: November 2021
    target: https://documents1.worldbank.org/curated/en/369001638871862939/pdf/Central-Bank-Digital-Currencies-for-Cross-border-Payments-A-Review-of-Current-Experiments-and-Ideas.pdf
    title: 'Central Bank Digital Currencies for Cross-Border Payments: A Review of Current Experiments and Ideas. World Bank Group, Other Financial Sector Study'
  W3C:
    author:
    target: https://www.w3.org/
    title: 'World Wide Web Consortium (W3C)'
  Web3:
    author:
    - ins: Wikipedia
    date: 2026
    target: https://en.wikipedia.org/wiki/Web3
    title: Web3
  WET:
    author:
    - ins: IBM
    date: 2019
    target: https://www.ibm.com/case-studies/wetrade-blockchain-fintech-trade-finance
    title: 'we.trade – Helping companies trade seamlessly'
  WTNews:
    author:
    - ins: Matthew Gooding
    date: June 6, 2022
    target: https://www.techmonitor.ai/technology/emerging-technology/ibm-backed-blockchain-platform-we-trade-shutting-down
    title: "IBM-backed blockchain platform we.trade 'shutting down'"

normative:
  ISO:
    author:
    - ins: ISO
    date: January 2024
    target: https://www.iso.org/standard/82208.html
    title: Blockchain and distributed ledger technologies-Vocabulary (ISO:22739:2024)
  NIST:
    author:
    - ins: D. Yaga
    - ins: P. Mell
    - ins: N. Roby
    - ins: K. Scarfone
    date: October 2018
    target: https://doi.org/10.6028/NIST.IR.8202
    title: NIST Blockchain Technology Overview (NISTR-8202)
  RFC1034: RFC1034
  RFC1035: RFC1035
  RFC5730: RFC5730
  SATA:
    author:
    - ins: T. Hardjono
    - ins: M. Hargreaves
    - ins: N. Smith
    - ins: V. Ramakrishna
    date: October 2026
    target: https://datatracker.ietf.org/doc/draft-ietf-satp-architecture/
    title: Secure Asset Transfer (SAT) Interoperability Architecture, IETF, draft-ietf-satp-architecture-10
  SATP:
    author:
    - ins: M. Hargreaves
    - ins: T. Hardjono
    - ins: R. Belchior
    - ins: V. Ramakrishna
    - ins: A. Chiriac
    - ins: M. Gfeller
    date: December 2026
    target: https://datatracker.ietf.org/doc/draft-ietf-satp-core/
    title: Secure Asset Transfer Protocol (SATP) Core, IETF, draft-ietf-satp-core-18

--- abstract

This document describes prominent scenarios where enterprise systems and networks maintaining digital assets require the ability to securely transfer assets or data to each other.

--- middle

# Introduction

{: #introduction-doc}

Business networks, built on both centralized and decentralized models, have emerged to manage cross-organization assets and workflows. The scope of such workflows and the assets they govern, as well as the set of participating organizations within a network, have been quite limited, partly for security, privacy, and scalability reasons, and partly because organizations have been reticent to moving large portions of their pre existing workflows to such networks. This is especially observable in the areas of trade, finance, supply chain logistics, and property management. Yet the workflows managed by these networks are naturally interlinked in the real world, and therefore cannot afford to remain isolated from each other technologically, which would diminish the value of their assets. At the same time, a network, once built, has institutional staying power, and it is therefore impractical to assume that they will expand or merge. Interoperability is therefore an imperative in this fragmented business network ecosystem. This comes in different flavors, namely the ability to move an asset from one network to another, interlinking workflows to share asset state with proof of authenticity from one network to another, and swapping assets in different networks as part of a business transaction, as listed in the SAT Architecture Specification {{SATA}}. The purpose of this document is to describe prominent examples of these modes that have been encountered by enterprises and business consortiums and identified as challenges to be overcome. In particular, this document describes scenarios where the Secure Asset Transfer Protocol (SATP) {{SATP}} can be directly applied to solve the problem of moving digital assets across networks, for which no other canonical protocol exists in the literature.

# Terminology

{: #terminology-doc}

The following are some terminology used in the current document, with some borrowed from {{NIST}} and {{ISO}}, and new terms introduced only when needed:

- Asset network (system): The network or system where a digital asset is utilized.

- Distributed ledger technology (DLT): Software to maintain a shared and/or replicated ledger (or system-of-record) of digital assets across multiple nodes through distributed consensus, and an SDK and technical stack to develop applications over the ledger. Asset networks can be built on DLTs.

- Secure Asset Transfer Protocol (SATP): The protocol used to transfer (move) a digital asset from one network to another using gateways.

- Origin network: The current network where the digital asset is located.

- Destination network: The network to which a digital asset is to be transferred.

- Data sharing: The process, using the Asset Transfer Protocol, by which one or more units of verifiably authentic data are communicated from an Origin network to a Destination network, either voluntarily or upon request.

- Asset Transfer: A fail-safe process of moving an asset from one network to another, with the destruction of the asset in the Origin network and its recreation in the Destination network occurring as a single atomic action.

- Asset Exchange: A fail-safe process of exchanging (or swapping) assets held by a pair of owners, each asset being maintained in a different network, with the two in-network transfers occurring as a single atomic action.

# International Trade and Supply Chains

{: #trade-sc}

## Trade Finance and Logistics

{: #trade-sc-overview}

Several real-world examples of consortium networks have been created to manage different aspects of international trade. Some networks manage trade finance workflows by connecting exporters, importers, and financial institutions (primarily banks) {{WET}} {{WTNews}} {{MP}} {{MPEnd}}. Other networks manage shipping and documentation logistics involved in trade, by connecting exporters and shipping carriers {{TL}} {{TLNews}}. These networks are typically built as asset networks on prominent open source DLTs {{HLF}} {{R3C}}. As an example, consider a system of two networks as illustrated in Figure 1: (a) a trade finance network managing letters of credit business lifecycles from application to fulfilment, and (b) a trade logistics network managing shipping consignment creation and dispatch documents like bills of lading.

~~~
  +------------+
  | Exporter's |  +----------+             +---------------------+
  |    Bank    |  | Exporter |             |       Exporter      |
  +------------+  +----------+             +---------------------+
        | |            |                      | |              |
   3    | |    5       |    4          1      | |      2       |   4
Approve | | Request    | Upload      Book     | |   Create     | Accept
  L/C   | | Payment    |   B/L    Consignment | | Consignment  |  B/L
        | |            |                      | |              |
        V V            V                      V V              V
+-------------------------------+    +-------------------------------+
|     Trade Finance Network     |    |    Trade Logistics Network    |
+-------------------------------+    +-------------------------------+
        ^              ^                          ^     ^
   2    |              |    1              5      |     |    3
Propose |              | Request       Dispatch   |     | Upload
  L/C   |              |   L/C        Consignment |     |   B/L
        |              |                          |     |
  +------------+  +----------+                +-------------+
  | Importer's |  | Importer |                |   Carrier   |
  |    Bank    |  +----------+                +-------------+
  +------------+
               (a)                                  (b)
~~~
{: #trade-bill-figure}

An exporter who belongs to both systems must produce a valid bill of lading in the trade finance network to enforce a payment from the buyer to fulfil the terms of the letter of credit. But this bill, which serves as evidence of a shipping consignment's dispatch via a carrier, lies in the other, i.e., trade logistics, network.  The two networks must therefore be interoperable in such a way that the logistics network can share a bill with the finance network along with independently verifiable proof of authenticity. Otherwise, the trade finance network's workflow must trust that the exporter is acting in good faith and supplying genuine bills of lading, which adds insecurity. This interoperation, which involves sharing of network data, can be extrapolated to other scenarios involving the two networks. The trade logistics network can require an exporter to produce a valid letter of credit from the trade finance network before permitting a consignment record creation. Both these cross-network data sharing {{Abebe19}} {{HLC}} instances are illustrated in Figure 2. Implementation of these scenarios will require a variation of the Secure Asset Transfer Protocol {{SATP}} for the data sharing interoperability mode described in the SATP architecture specification {{SATA}}. A data sharing protocol specification is left to future work, though it will be designed in accordance with the SATP architecture and use SATP gateways for message communication.

~~~
           +----------+    1 Agree on      +----------+
           | Exporter |<------------------>| Importer |
           +----------+   Purchase Order   +----------+

  +------------+
  | Exporter's |        +------------------------------------------+
  |    Bank    |        |                 Exporter                 |
  +------------+        +------------------------------------------+
        | |                                 | |              |
   4    | |    12                    5      | |      7       |   9
Approve | | Request                Book     | |   Create     | Accept
  L/C   | | Payment             Consignment | | Consignment  |  B/L
        | |                                 | |              |
        | |            __________________   | |              |
        | |           |                  |  | |              |
        | |           |   11 Share B/L   |  | |              |
        V V           V                  |  V V              V
+-------------------------------+    +-------------------------------+
|     Trade Finance Network     |    |    Trade Logistics Network    |
+-------------------------------+    +-------------------------------+
        ^              ^    |               ^      ^     ^
        |              |    |  6 Share L/C  |      |     |
        |              |    |_______________|      |     |
        |              |                           |     |
   3    |              |    2               10     |     |    8
Propose |              | Request        Dispatch   |     | Upload
  L/C   |              |   L/C         Consignment |     |   B/L
        |              |                           |     |
  +------------+  +----------+                 +-------------+
  | Importer's |  | Importer |                 |   Carrier   |
  |    Bank    |  +----------+                 +-------------+
  +------------+
~~~
{: #trade-letter-bill-figure}

Asset transfers among trade networks: In the preceding example, letters of credit and bills of lading represent portions of state of the larger export-import workflow. But these documents are also digital assets in their own rights.

A bill of lading can serve as title to the consignment of goods being shipped, and hence can be traded as a security or used as collateral against debt obligations in the financial market. Hence, Step 11 in Figure 2 may well be embodied by the transfer rather than the sharing of state of a bill so that it ceases to remain on the Trade Logistics Network ledger and instead belongs to the Seller's Bank on the Trade Finance Network's ledger. This can be implemented using the SATP core protocol {{SATP}}.

A letter of credit may also assume the properties of a digital asset in certain situations. Consider the case of an importer who wishes to move their business to a different trade finance network and maintain their records on that network's ledger. The banks and the exporter can be assumed to participate in the second trade finance network as well, which exists to serve a different clientele. The importer needs to be able to move its letter of credit state to the other network and resume the trade workflow after migration. This requires the ability to transfer the letter in the form of a digital asset from one trade finance network to another, which can be fulfilled using SATP.

## Tracking Food Shipments

{: #trade-sc-tracking}

The use case linking a trade finance network with a trade logistics network can be augmented by adding a food tracking network to the mix. Such a network, also built as an asset network on a DLT, connects producers, suppliers, manufactures, and retailers, who participate in food supply chains {{IFT}}. Purchase orders, like those negotiated between producers and retailers, and which are illustrated as negotiated between exporter and importers in Figure 2, are recorded in this network's ledger. For quality control, its business workflow will track at periodic intervals the state (e.g., temperature and humidity) of containers carrying, for example, produce from farm to source port and from destination port to warehouse. The trade logistics network handles documentation and dispatch but does not track the location or condition of a consignment outside of a carrier's purview. Clearly, these networks play complementary roles in a supply chain. The logistics network should be able to get the state and history of a container before dispatch from the food tracking network, as should the latter from the former after the carrier has delivered a consignment. End-to-end supply chain visibility and effectiveness relies on the interoperability of these two networks, or to be precise, their ability to share verifiably authentic data with each other {{Abebe19}} {{BVGC20}} using a future variation of SATP for data sharing. Further, such interoperation also enables the trade finance network to allow the creation of a letter of credit only after verifying the existence of a valid purchase order in the food tracking network. Figure 3 illustrates the links between these networks.

~~~
                  +-------------------------------+
              ____|     Food Tracking Network     |__________
             |    +-------------------------------+          |
     Share   |                              ^                |  Share
    Purchase |          ________________    |  Share         | Shipment
     Order   |         |                |   | Shipment       |  State
             |         |   Share B/L    |   |  State         |
             V         V                |   |                V
+-------------------------------+     +-------------------------------+
|     Trade Finance Network     |     |    Trade Logistics Network    |
+-------------------------------+     +-------------------------------+
                            |               ^
                            |   Share L/C   |
                            |_______________|
~~~
{: #food-tracking-figure}

## Supply Chain Management

{: #trade-sc-management}

To complete the picture, a payment network can be added to the mix. This payment network maintains currency accounts for clients in different countries and enables cross-border payments {{STN}}. After goods have been dispatched, and optionally after verification of the delivery and proper condition of a shipment, payment is due from an importer to an exporter. The trade finance network can record a payment obligation on its ledger but it will rely on the payment network to process and confirm the actual transfer of funds. The former shares data about the obligation to the latter, which shares data about a successful (or otherwise) payment in return, both using a future variation of SATP for data sharing, as illustrated in Figure 4.

~~~
                  +-------------------------------+
              ____|     Food Tracking Network     |__________
             |    +-------------------------------+          |
     Share   |                              ^                |  Share
    Purchase |          ________________    |  Share         | Shipment
     Order   |         |                |   | Shipment       |  State
             |         |   Share B/L    |   |  State         |
             V         V                |   |                V
+-------------------------------+     +-------------------------------+
|     Trade Finance Network     |     |    Trade Logistics Network    |
+-------------------------------+     +-------------------------------+
            | ^               |               ^
    Share   | |   Share       |   Share L/C   |
   Payment  | |  Payment      |_______________|
 Obligation | | Fulfilment
            | |
            V |
  +---------------------+
  |   Payment Network   |
  +---------------------+
~~~
{: #supply-chain-figure}

Addendum: yet another network, one that manages regulatory compliance, can be added to the mix. (E.g., proof-of-concept systems have been built to bring banks and corporations on a single distributed ledger and smart contract platform to share KYC information in privacy-preserving ways {{BKYC}} {{SKYC}}.) Now issuances of letters of credit in the trade finance system will be dependent on valid KYC records being maintained as assets in the regulatory compliance system. KYC record attributes can be shared by the regulatory compliance network with other networks using a future variation of SATP for data sharing.

# Currency and Finance

{: #finance-currency}

The emerging paradigm of Decentralized Finance (DeFi) {{BISDeFi}} and the emerging application of Central Bank Digital Currency (CBDC) {{BISCBDC}} have opened up a spectrum of scenarios that require management of financial digital assets across multiple systems, typically built on distributed ledgers.

DeFi is a "new financial paradigm that leverages distributed ledger technologies to offer services such as lending, investing, or exchanging cryptoassets without relying on a traditional centralized intermediary" {{BISDeFi}}. Following the Web3 philosophy {{Web3}}, scoped for the world of finance, DeFi offers architecture and protocols built on smart contracts deployed on blockchain or other distributed ledger technology. It thereby obviates the need for centralized management and orchestration of financial processes (e.g., currency transfers, exchanges, securities settlements) by trusted authorities who can gain undue leverage.

CBDC is a form of tokenized cryptocurrency that various central banks around the world are experimenting with as the digital equivalent of traditional central bank-issued money used by banks and other financial institutions as well as end users for commercial transactions and settlements. Central banks possess exclusive authority to mint and issue money in physical cash form and in the form of electronic reserves. They also support commercial bank money used in retail transactions by banks and other users in their private capacities. Central banks have traditionally used their control over these different forms of money to enforce monetary policy in a way that promotes financial stability and provides broad access to safe and efficient payments {{BISCBDC}}. CBDCs would form a new, or alternative, type of central bank money, typically (but not always) built on blockchain or other distributed ledger technology. They have recently garnered significant interest in government circles by promising increased access and inclusion, better resilience, and increased scale and efficiency of currency transfers, compared to traditional forms of central bank-issued or central bank-backed currency.

CBDCs can broadly be classified into "wholesale" and "retail". Wholesale CBDC, which facilitates inter-bank and cross-border settlements, is currency that is available only to banks and other financial institutions. Retail CBDC is available to the public and can be used as a digital form of cash, enabling fast transparent payments for goods and services at high scale and volume; in effect, it can be used as a substitute for legacy payment mechanisms.

Different system architectures exist to manage CBDC for banks and end users, from issuance to transfers to redemptions. A 2-tier model as illustrated in Figure 5 has recently gained popularity, where wholesale CBDC networks manage interactions between central and commercial banks, and retail CBDC networks manage interactions between commercial banks and end users. If the role of the central bank is treated as the defining characteristic of a system architecture, this model can be referred to as "indirect", because commercial banks mediate claims between the central bank and end users and also facilitate payments. Other architectures also exist, including "direct CBDC", where the central bank issues CBDC directly to end users and facilitates payments, and "hybrid CBDC", which provides users the facility to make direct claims on the central bank while allowing intermediaries to facilitate payments {{BISRCBDC}}.

## Currency Transfers

{: #finance-currency-transfers}

The 2-tier "indirect CBDC" model illustrated in Figure 5 presents unique interoperability challenges that require protocols for asset transfers and which SATP is well-suited to handle. In the higher tier lie wholesale CBDC networks, bringing together central or reserve banks and various commercial banks. Following the DeFi logic, these networks are typically built on distributed ledger and smart contract technologies. Commercial banks hold reserve currency deposits with the reserve bank, which has the special power to mint currency and issue CBDC and also enforce regulatory compliance. In the lower tier lie retail CBDC networks for commercial banks and their customers, built on similar technologies, enabling seamless, efficient, and transparent payments using CBDCs. A retail CBDC network may involve a single commercial bank or multiple commercial banks, depending on the market caps of those banks and their purposes for joining such a network. It may optionally have central banks as participants for oversight and audit purposes.

~~~
                 +----------------------------------------+
                 |                                        |
                 |         Wholesale CBDC Network         |
                 |                                        |
                 |           +----------------+           |
                 |           |  Central Bank  |           |
                 |           +----------------+           |
                 |                                        |
                 |  +------------+  +------------+        |
                 |  | Commercial |  | Commercial |        |
                 |  |  Bank A's  |  |  Bank B's  | ...... |
                 |  |   Account  |  |   Account  |        |
                 |  +------------+  +------------+        |
                 |                                        |
                 +----------------------------------------+
                       ^                      ^
                       |                      |
                       |                      |
                       V                      V
  +----------------------------+  +----------------------------+
  |                            |  |                            |
  |    Retail CBDC Network     |  |    Retail CBDC Network     |
  |                            |  |                            |
  | +------------+ +---------+ |  | +------------+ +---------+ |
  | | Commercial | | Central | |  | | Commercial | | Central | |
  | |  Bank A's  | |  Bank   | |  | |  Bank B's  | |  Bank   | |
  | |   Account  | +---------+ |  | |   Account  | +---------+ |
  | +------------+             |  | +------------+             |
  |                            |  |                            | ......
  | +----------------+         |  | +------------+             |
  | | Client Account | ....... |  | | Commercial |             |
  | +----------------+         |  | |  Bank C's  |             |
  |                            |  | |   Account  |             |
  +----------------------------+  | +------------+             |
                                  |                            |
                                  | +----------------+         |
                                  | | Client Account | ....... |
                                  | +----------------+         |
                                  |                            |
                                  +----------------------------+
~~~
{: #cbdc-transfer-figure}

In scenarios described subsequently, a given commercial bank maintains digital currency accounts in a wholesale CBDC network as well as one or more retail CBDC networks. To inject liquidity into a retail CBDC network, this bank will need to transfer currency from its reserve account in the wholesale CBDC network. Or it may need to approve (or at least audit) the transfer of currency from one retail CBDC network to another bank in another retail CBDC network. In the world of decentralized finance, or DeFi for short, currency cannot afford to remain siloed in any single CBDC network. Hence, these networks must be interoperable in order to facilitate secure transfers of currency among themselves, as illustrated in Figure 5.

Two specific instances of currency transfer across networks can be observed in this example: one from a wholesale CBDC network to a retail CBDC network, and another from one retail CBDC network to another. Since currency in tokenized form is a digital asset, these scenarios require the direct application of a secure protocol for asset transfer. SATP {{SATP}} fits the bill, is agnostic of the types of distributed ledger technologies on which the respective networks are built, and simply requires the networks to use SATP gateways. This is not just a theoretical proposition; a candidate design for a bridge between Hyperledger Fabric {{HLF}} and Hyperledger Besu {{HLB}} networks using SATP and the Hyperledger Cacti interoperability platform {{HLC}} has been proposed by distributed ledger researchers {{Aug23}}.

## Multi-CBDC Economy

{: #finance-currency-multi-cbdc}

Several governments, banks and financial communities have explored the use of a shared ledger containing multiple CBDCs as way to potentially obtain an economy of scale in the development and maintenance of their own respective CBDCs. Such a Multi-CBDC approach has the potential benefit to improve cross-border payments and protect monetary sovereignty, without necessarily becoming a monetary union {{BISMCBDC}}.

However, even within a Multi-CBDC configuration, there must be a mechanism to interconnect each respective national (sovereign) bank network with the shared Multi-CBDC network. Gateways appear to be an attractive means to permit the transfer of a CBDC from one national network/ledger into the shared Multi-CBDC ledger, and vice versa.  One major requirement is the assurance that consistency is maintained between the CBDC counts on the national network with that on the Multi-CBDC network (i.e. no counterfeiting; no double-spend).

With or without a Multi-CBDC ledger, the existence of different national networks managing different wholesale CBDC assets will necessitate inter-network transfers for cross-border payments and settlements {{BISCBP}} {{WBGCBP}} {{PUbin}}. Whether directly between two wholesale CBDC networks or between a wholesale CBDC network and the Multi-CBDC network, transfer of currency assets is a problem for which SATP appears to be a suitable solution.

## Delivery vs Payment (DvP) of Securities

{: #finance-currency-dvp}

In Decentralized Finance, or DeFi for short, investors and financial institutions will form networks to manage the creation and purchase of securities. As a simple example, consider a network to which the Treasury, which issues bonds, and commercial banks, which purchase and trade bonds, belong. Also consider a payment network of the kind seen in Section 3.3 (or a retail CBDC network of the kind seen in Section 4.1), which allows CBDC transfers between commercial banks' accounts. In the securities network, banks may wish to transfer bonds to each other but only in exchange for compensation. But such compensation can be made only on a payment network where the two maintain currency accounts (e.g., in CBDC). Therefore, the securities and payment networks must be able to interoperate in such a way that two banks can carry out a delivery-vs-payment transaction spanning these two independent networks. Such a transaction must be atomic, i.e., either both bond and CBDC tokens get transferred in their respective networks or neither gets transferred. Figure 6 illustrates this exchange. Implementation of this atomic transaction will require a variation of the Secure Asset Transfer Protocol {{SATP}} for the asset exchange interoperability mode described in the SATP architecture specification {{SATA}}. An asset exchange protocol specification is left to future work, though it will be designed in accordance with the SATP architecture and use SATP gateways for message communication.

~~~
  +-------------------------------------------------------------------+
  |                           Bond Network                            |
  |                                                                   |
  |   +----------+      Issue        +---------------------------+    |
  |   | Treasury |------------------>|    Commercial Bank A's    |    |
  |   +----------+       Bond        |         Portfolio         |    |
  |                                  +---------------------------+    |
  |                                                |                  |
  |                                                |  Transfer        |
  |                                                |    Bond          |
  |                                                V                  |
  |                                  +---------------------------+    |
  |                                  |    Commercial Bank B's    |    |
  |                                  |         Portfolio         |    |
  |                                  +---------------------------+    |
  +-------------------------------------------------------------------+
                                    ^
                                    |
                                    |
                                    V
  +-------------------------------------------------------------------+
  |               Payment Network / Retail CBDC Network               |
  |                                                                   |
  |   +-----------+                  +---------------------------+    |
  |   |  Central  |                  |    Commercial Bank A's    |    |
  |   |    Bank   |                  |           Account         |    |
  |   +-----------+                  +---------------------------+    |
  |                                                ^                  |
  |                                                |  Transfer        |
  |                                                |  Currency        |
  |                                                |                  |
  |                                  +---------------------------+    |
  |                                  |    Commercial Bank B's    |    |
  |                                  |          Account          |    |
  |                                  +---------------------------+    |
  +-------------------------------------------------------------------+
~~~
{: #securities-dvp-figure}

In a variation of this example, the two commercial banks may hold CBDC accounts in two different Payment Networks. In that case, fulfilment of the DvP would require transfer of CBDC from one network to another. An asset transfer using SATP between gateways representing those two networks would handle that problem.

## Stock Options Contract Fulfilment

{: #finance-currency-stock-options}

Stock options are financial instruments that allow holders to buy or sell stock at predetermined prices until specific expiration dates {{StOpt}}. Exercising an option, i.e., buying or selling a stock by paying a "strike price", involves a more complex cross-network financial transaction than the securities DvP use case. Option contracts can be managed and enforced in a specific business network (which can be labeled a "stock network") to which entities like a clearing organization (CO), stock exchanges {{CBOE}}, and brokerage firms, belong. In this example, the CO is the issuer and guarantor for all options and futures contracts traded on a country's exchanges {{OCC}}. It provides secured back-end clearing services, while exchanges provide front-end trading markets. Transfer and settlement of payments, just like in the DvP scenario, will typically occur in a dedicated payment network in which buyers and sellers of stock have currency accounts. Options contract fulfilment requires the stock and payment networks to work in concert, and hence need SATP to coordinate transactions across them.

Figure 7 illustrates a simplified flow for the exercising of a "call" option, where a buyer acquires stock from a seller by paying it a strike price. First, the buyer informs its brokerage, which then notifies its exchange about the buyer's intent to exercise the option. The exchange in turn notifies the CO in the Stock Network. (All these notifications typically occur via a smart contract). Steps 1-2 illustrate these notifications. The CO then verifies the contract's validity and the buyer's right to exercise the option. If this is successful, the CO triggers a payment request to the buyer through a contract-to-contract communication from the Stock Network to the Payment Network (step 3). (Alternatively, the buyer may trigger a payment request in the Payment Network, which then requests the Stock Network for proof of the contract's validity from the CO before approving the payment.) The buyer then pays the strike price to the seller (step 4). The payment receipt is now sent to the Stock Network for the CO's verification (or alternatively, the buyer can request the CO to fetch and verify the receipt from the Payment Network) and fulfilment of the contract (step 5). The CO, via the exchange, requests the brokerage to transfer stock from the seller's to the buyer's account (steps 6-7).

This cross-network transactions require SATP using gateways in one of two possible ways. In one, information of a contract's validity (step 3) or a payment receipt (step 5) with authenticity proof can be communicated between networks using a future variation of SATP for data sharing. In the other, strike price payment (step 4) and contract fulfilment (step 6-7) can be orchestrated atomically across the networks using a future variation of SATP for asset exchange, perhaps coupled with a coordinated set of commitments in the respective networks {{HTLC21}}.

~~~
+---------------------------------------------------------------------+
| Stock Network                                                       |
|                                                                     |
| +-------------+          +--------------+          +--------------+ |
| |  Brokerage  |          |   Exchange   | 2        |      CO      | |
| |             |          |              | Request  |              | |
| | +---------+ | 1        | +----------+ | to       | +----------+ | |
| | | Buyer   | | Exercise | |          | | Clear    | |          | | |
| | | Equity  |-|----------|>|          |-|----------|>|          | | |
| | | Account | |          | | Options  | |          | | Options  | | |
| | +---------+ |          | | Contract | |          | | Contract | | |
| |             |          | | (Copy)   | |          | |          | | |
| | +---------+ |          | |          | |          | |          | | |
| | | Seller  |<|----------|-|          |<|----------|-|          | | |
| | | Equity  | | 7        | +----------+ | 6        | +----------+ | |
| | | Account | | Fulfil & |              | Fulfil & |              | |
| | +---------+ | Transfer |              | Transfer |              | |
| |             | Stock    |              | Stock    |              | |
| +-------------+          +--------------+          +--------------+ |
|                                                                     |
+---------------------------------------------------------------------+
                       |                 ^
      3 Request to Pay |                 |
        Strike Price   |                 |  5 Send Payment Receipt
                       |                 |
                       V                 |
+---------------------------------------------------------------------+
| Payment Network                                                     |
|                                                                     |
|     +--------------+                           +--------------+     |
|     |   Buyer      |    4 Pay Strike Price     |   Seller     |     |
|     |   Payment    |-------------------------->|   Payment    |     |
|     |   Account    |                           |   Account    |     |
|     +--------------+                           +--------------+     |
|                                                                     |
+---------------------------------------------------------------------+
~~~
{: #stock-options-contract-figure}

# Decentralized Commerce: Payments for Goods and Services

{: #decentralized-commerce}

In the emerging Web3 world, undergirded by blockchain and DLT, goods and services are increasingly available on decentralized networks, either as purely digital objects or proxies of physical objects. The networks typically manage these assets in the form of non-fungible tokens (NFTs) {{NFT}} using smart contracts and decentralized applications (DApps for short). DeFi in a Web3 ecosystem can create thriving online marketplaces where goods and services can be bought and sold across network boundaries if those networks are interoperable (i.e., assets and data can be moved or managed seamlessly across networks). SATP and its future variations for asset exchange and data sharing can enable and secure such a decentralized form of commerce.

## Transferal of Digital Art and Payments across National Borders

{: #decentralized-commerce-digital-art}

There is currently growing interest within many artist communities of developing and selling digital-only artwork, in which the artwork consists of a file in a well-known (e.g., JPEG {{RFC2435}}, MPEG {{RFC2250}}) format that is created by an artist. The artists seek to sell copies of the digital-only artwork on the global marketplace, allowing anyone in the world to purchase a copy and consume (e.g., display offline) the artwork at the buyer's discretion. Currently, the most popular technological vehicle to achieve this goal is through the tokenization of the copies of the artwork coupled with digital encryption/signature technologies to transfer control (and thereby legal ownership) of the digital-only artwork to the buyer.

Although there are a number of technical and legal challenges (e.g., copyright enforcement) to completing such a sale, one key issue pertains to the sale and payment for digital-only artwork across national borders. Many nations enforce taxation upon the sale of any asset, including that of artwork generally both domestically and internationally. Thus, when the control/ownership of a tokenized digital-only artwork is transferred to a new owner in a foreign nation and payment is received, taxation must be obtained at the point-of-sale (which could be an online platform) and proof of delivery must be traceable to ensure that no taxation-avoidance occurs. Tokenized assets, representing digital artwork or digital currency, can be maintained in networks with distributed or shared ledgers. If such networks can be represented by gateways with legally designated authority, a future variation of SATP for asset exchange can enable the enforcement of governmental regulations and ensure accountability.

## Payment for Streaming Services

{: #decentralized-commerce-streaming}

Several services exist to stream content over the World Wide Web {{W3C}} to users' (or customers') nodes {{Netflix}} {{RFC6683}}. Such services can tap into the cryptocurrency and DeFi user markets by offering content on distributed ledger networks using smart contracts. Instead of monthly subscriptions, they can offer pay-as-you-go streaming of arbitrarily low amounts to large numbers of users on such networks. Content transfer can be backed by NFTs, which users can redeem on any video or audio playback application. Because here already exist several payment networks for unregulated (e.g., Bitcoin {{Bitcoin}}) and regulated (e.g., CBDC) currencies, the content networks are likely to remain independent and not involve any monetary transactions on their own ledgers, as that would create safety and regulatory issues. Content transfer in a content network can be backed by a corresponding payment in a payment network if there is a facility to transfer payment receipts from the latter to the former. This can be fulfilled through a future variant of SATP for data sharing, whereby knowledge of payment along with authenticity proof can be communicated across networks. Alternatively, an atomic swap of the content and the payment can occur across both networks using a future variant of SATP for asset exchange.

In a related example, if users wish to obtain content that is not available currently with the streaming service provider, that provider may seek and purchase that content from another distributer that is offering it on a different content network. The copyright to that content can be backed by NFTs and the secure transfer of those NFTs from one network to another can be fulfilled using SATP.

While these examples show what is possible in the future, ongoing initiatives in Europe and China are aimed at facilitating data and asset transfers in the present. Since 2022, China has issued a series of policies and guidelines to promote the development of a nationwide data market that supports data elements' assetization, capitalization, and circulation {{CNMeas}}. A multi-layered national data infrastructure is slated be built by the end of 2029 to support transaction, transmission, and utilization, of data; major telecom operators are building large-scale networks to enable data transmission {{CNDatInf}}. Design and implementation of this infrastructure will be guided by the newly established National Data Standardization Technical Committee (TC609), which will coordinate with existing data circulation standards organizations like ISO/IEC JTC 1/SC 32 and ISO/IEC JTC 1/SC 42, and reuse existing standards.

In Europe, several projects like Gaia-X {{GaiaX}} and Catena-X {{CatenaX}} aim to create secure, decentralized, and interoperable data infrastructures. Catena-X specifically targets data exchanges in automotive industry operations while Gaia-X is a more generic, EU-wide data infrastructure. The International Data Spaces Association (IDSA) produces several ISO standards like ISO/IEC AWI 20151 and ISO/IEC 23751:2022 for exchanges across data spaces {{IDSA}}. The IDSA also partners with the Eclipse Foundation to implement open-source solutions {{EclDS}} and jointly develop the Dataspace Protocol (DSP), using which data usage policies, usage contracts, and schemas can be negotiated (in the so-called "control plane") between two data-exchange gateway peers {{DSP}}. The actual post-negotiation data transfer (in the so-called "data plane") is out of scope of DSP, and here a future variant of SATP for data sharing can fill the gap.

# Trustworthy DNS Resource Record Migrations using an Augmented EPP

{: #dns-epp-migration}

Several examples have been presented in this document where SATP is indispensable for enabling cross-network asset and data transfer and transaction settlement. But SATP can also be used to augment an existing protocol by making it more secure, trustworthy, and efficient rather than creating an altogether new feature that preexisting technology was unable to provide. Conventional Internet architecture offers scope for such augmentation. Though highly decentralized, the Internet consists of nodes (or actors) that play critical roles in various protocols. Such protocols would benefit if the actions of these actors can be recorded and tracked on blockchain or other decentralized ledger networks. (It must be noted that the performance implications of these augmentations ought to be studied before firm recommendations are made.)

In the canonical DNS architecture {{RFC1034}} {{RFC1035}}, multiple registries and registrars may co-exist, managing DNS records for domain administrators (registrants). The Extensible Provisioning Protocol (EPP) allows registrars to communicate with registries for DNS resource record updates {{RFC5730}}. Consider an example where R acts as a TLD (top-level domain) registry for the ".example" namespace, and entities S1 and S2 are registrars that can issue SLDs (second-level domains) to users. In one scenario, user Alice, who administers an SLD (say alice.example) issued by S1, wishes to transfer that SLD to S2. She can submit a request to S2 for this purpose, following which the respective registrars (S1 and S2) can communicate with the registry (R) using EPP to transfer the SLD from S1 to S2. S2 will then reissue the domain to Alice. In another scenario, Alice can transfer administration of her S1-issued domain to user Bob, a registrant who relies on S2 for registrations.

Though EPP facilitates these resource updates and transfers, and reputed registrars offer users these features in a usable manner, such scenarios face safety issues as they require trust and proper coordination among the participants. These issues can be mitigated by distributed ledger networks, smart contracts, and NFTs, which collectively provide a platform for safe and transparent DNS resource transfers with easy detection of non-compliance.

In such a scheme, domains (or domain names) can be monetized as NFTs or digital assets, e.g., in the form of ERC-721 {{ERC721}} tokens, a popular NFT standard in the Ethereum ecosystem {{Ethereum}}. The creation of a domain is represented by minting of an NFT and the deletion of a domain by the burning of the NFT using smart contracts whose transactions are tracked on a distributed ledger maintained by a network of entities. Registrants Alice and Bob also participate in the smart contracts and hold wallet identities, allowing them to trade assets by submitting transactions to the ledger. Registrants, registrars, and registries can engage in commercial transactions using contracts governing tokenized (and monetized) domains for the purposes of issuing and transferring domains (among users and registrars). This setup provides more safety when registrars are not reputed, and also allows new registrar services to emerge and build reputations. It also enables users like Alice and Bob to transfer domains to each other safely and seamlessly.

SATP can play a crucial role in securely enabling this scheme where registrars belong to, and issue, NFT-backed domains in different ledgers maintained by different networks. In this scenario, an EPP domain-transfer operation could require a token transfer between ledgers as a prerequisite for fulfilment. Domain owners will possess, and domain registrars will be augmented with, SATP client capabilities. After obtaining its domain transfer authorization code, a domain owner could initiate an SATP transfer of an NFT representing the domain by calling the sending network's gateway with the appropriate transfer context. The receiving registrar sends a `<transfer op="request">` message to the registry at some point in the EPP, resulting in the registry eventually sending an EPP Response 1301 containing a `<domain:trnData>` to the sending registrar. The sending registrar, after acknowledging the 1301, waits (or polls) for confirmation of the asset transfer from the gateway before sending a `<transfer op="approve">` message to the registry. The timeout value used by the registry for auto-approval of the domain transfer will need to be adjusted to account for the latency of a SATP asset transfer. As a secondary level of security, the respective networks' gateways' SATP logs can be examined in case of non-compliance by the registrars, especially the sender. We note that these protocol steps are suggestive, and a complete specification of EPP-SATP integration, which could take a different shape, is beyond the scope of this document. A complete specification is not possible at this time also because the client-to-gateway interface (labelled as API1 in the SATP-Core specification {{SATP}}), which domain owners and sending registrars need, is unspecified and left to future work.

A different form of EPP-SATP integration may require EPP messages to be exchanged before the Stage 0 of a SATP instance {{SATP}}, and these messages will then be used to generate transaction contexts that gateways need to transfer assets (in this case, tokenized domains) usingf SATP. Many other applications of SATP for asset transfers may similarly augment or bolster pre-existing business workflows, which (like EPP here) will produce transactions contexts for SATP instances. In the domain registration context, the additional assurance promised by SATP may prompt reputed registrars in future to require their counterparties to comply with SATP-based transfers across ledgers as a prerequisite to engaging in domain transfers with them.

# Interoperation Protocol Considerations

{: #interop-protocol-considerations}

The use cases provided as examples serve to illustrate instances of general phenomena that the Secure Asset Transfer Protocol {{SATP}}, with a limited number of future variations within the ambit of the SATP architecture, is designed to handle. The data sharing examples in Section 3 can be extrapolated to any kinds of data that need to be shared between networks running arbitrary workflows. The asset transfer example in Section 4.1 and the asset exchange example in Section 4.3 similarly can be extrapolated to any kinds of digital assets lying within any kind of network. Considerations for the interoperability protocol, or SATP, can therefore be limited to standard distributed systems issues like integrity, fault tolerance, and liveness, while completely disregarding the nature of the assets, networks, and workflows, which can all remain opaque to the protocol.

Every use case in this document contains a specification or suggestion of how it can be implemented using the SAT Architecture {{SATA}} and, in some instances, the SAT Protocol {{SATP}}. The trust model for these implementations is described in the Architecture specification {{SATA}}, specifically the "Network data" and "Gateways are trusted" assumptions in the "Assumptions Regarding Gateway Operators" section. These trust assumptions can be relaxed in certain settings, such as when two private, access-controlled, networks need to share confidential asset-related data with each other via gateways. In such scenarios, both the authenticity of the shared data and its protection from exfiltration to third parties (i.e., outside the two participating networks) are core requirements. Therefore, the gateways, with opportunities to launch man-in-the-middle attacks, may not be trusted for integrity or for confidenitality, which must be safeguarded end-to-end between the respective networks.

# Security Considerations

{: #satp-sec-considerations}

This specification inherits the security considerations of {{SATA}} and {{SATP}}. It describes exemplifying use cases for the interoperability of asset networks and identifies suitable applications of SATP {{SATP}} to overcome challenges in these use cases. When any of these use cases is implemented using SATP, the security considerations described in the SATP architecture {{SATA}} and SATP core protocol {{SATP}} specifications will apply. Since this specification does not describe any system components, there are no additional security considerations to list here.

# IANA Considerations

{: #satp-iana-considerations}

This document has no IANA actions.

# Acknowledgments

{: #satp-usecases-acknowledgments}

The authors would like to thank André Augusto of INESC-ID and Técnico Lisboa (Portugal) and Zainan Victor Zhou of Namefi by D3Serve Labs for inspiring use cases in the areas of CBDC and DNS record maintenance respectively, which augmented the pre-existing use cases to show more applications for interoperability modes listed in the SATP Architecture document. The authors would also like to thank Andy Newton (ART Area Director), Dan Voyer (Operations Directorate reviewer), Joel Halpern (Gen-ART reviewer), Ted Lemon (DNS Directorate reviewer), and Hyojin Song (Seoul National University, South Korea, and shepherd for this document) for reviewing this document and helping us improve its quality by correcting errors and making suggestions for changes.


--- back
