#Reserved Message IDs


Usage:
 * For free ranges of IDs, leave a blank row by putting ".."
 * Clearly mark conflicts (with "**Conflict**")


 Message ID | Use 
:-----------|:-----------
1-9        |Triangulation (Localization)
..|
12-15      |Private PLTT Target Tracking
16         |Reserved by UART communication (DLE char)
17-19      |Private PLTT Target Tracking
20-30      |Cluster Highways
31-38      |Group Key Establishment
39         |Cluster Radio
40-41      |End-To-End Communication Module
42         |Neighborhood Discovery] (Echo Protocol)
43-45      |Modular Clustering
46-48      |MaxMinD Clustering
49-50      |BGU Clustering
51         |CoAP
..|
54-59      |PLTT Target Tracking
60-64      |Remote Uart Protocol
65         |Remote Debug
..|
70-71      |SWAP Service
..|
90         |Cluster Radio Control Messages
..|
98-99      |Triangulation (Localization)
100-101    |**STABLE:** Tree Routing
..|
110-111    |**STABLE:** DSDV Routing
..|
120-122    |**STABLE:** DSR Routing
..|
112        |Flooding
..|
140-142    |AODV Routing
143-144    |Individual Link Metrics
145-146    |AODV Routing 
145-146    |One Hop Link Metrics **Conflict**
147        |Ants Duty Cycling
..|
150-152    |LTS Time Sync (**Conflict** with RBS)
150-151    |RBS Time Sync (**Conflict** with LTS)
..|
190-194    |Tora Routing
200-201    |LMST Topology Control (**Conflict** with FLSS, CBTC)
200-201    |FLSS Topology Control (**Conflict** with LMST, CBTC)
202-203    |Kneigh Topology Control (**Conflict** with CBTC)
200-203    |CBTC Topology Control (**Conflict** with LMST, FLSS, Kneigh)
204-205    |XTC Topology Control
..|
209-210    |Controlled Topology Tree Routing
..|
222        |Static Routing
..|
230-234    |TPSN Routing
