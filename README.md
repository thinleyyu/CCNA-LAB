<h1>LEO Satellite Networks with 5G/6G </h1>

 ### Optimizing Handover Protocols and Modulation Techniques for Seamless Integration of LEO Satellites with 5G/6G Networks

<h2>Abstract</h2>
This study investigates seamless handover protocols between Low Earth Orbit satellites and 5G/6G terrestrial networks, with a focus on improving data connectivity in underserved areas. As LEO satellites operate at lower altitudes, they can provide lower latency and higher data rates, making them suitable for complementing terrestrial infrastructure. However, challenges arise in ensuring smooth transitions, particularly during high-speed mobility and frequent handovers. To address these issues, this research develops and tests adaptive handover protocols that adjust in real-time based on Signal-to-Noise Ratio (SNR) and other network conditions. Using MATLAB simulations, the study examines the effectiveness of modulation switching between Quadrature Amplitude Modulation (QAM) and Orthogonal Frequency-Division Multiplexing (OFDM) to maintain stable data throughput and reduce latency. The adaptive approach is tested across varying network loads and mobility scenarios, and initial findings show a 15% reduction in latency with adaptive protocols, enhancing user experience compared to traditional methods. The research offers new insights for optimizing handovers in hybrid networks and aims to support reliable, high-speed connectivity in remote and underserved areas. Future work may involve further real-world testing to evaluate the adaptive protocols in dynamic environments, contributing to more robust designs for global communication networks.
<br />


<h2>1. Introduction
</h2>
This research paper focuses on the integration of (LEO) satellites with terrestrial networks to address connectivity challenges in underserved and remote regions. The study explores how LEO satellites, with their ability to provide wide coverage, low latency, and high data rates, can supplement terrestrial networks to deliver consistent, reliable connectivity. This topic is particularly relevant as demand for global high-speed internet continues to grow, and traditional infrastructure alone cannot meet this need, especially in remote areas  [1], [2]. LEO satellites are increasingly seen as a solution to extend 5G/6G networks, yet challenges remain in achieving smooth transitions or "handovers" between these satellite networks and terrestrial base stations, which are critical to maintain uninterrupted service for mobile users.
LEO satellites orbit at altitudes between 500 and 2,000 kilometres, allowing for reduced latency compared to traditional geostationary satellites that orbit much higher. Because of their lower orbit, LEO satellites can better support data-intensive applications and high-mobility users. The use of LEO satellites to complement 5G and 6G terrestrial networks has gained significant attention for its potential to bridge digital divides and enhance global communication [3]. However, despite the promise of LEO satellites, existing networks face practical issues when switching between satellites and ground stations. Challenges include increased latency, disruptions in data flow, and a decrease in network reliability, particularly during handover events where users transition from satellite to terrestrial networks and vice versa [4] [5]. This research explores these issues, focusing on the development of efficient protocols that ensure seamless connectivity during these transitions.

While several studies address the benefits and limitations of using LEO satellites for global communication, gaps in current research limit our understanding of handover protocols that adapt in real-time to fluctuating network conditions.[5] discuss latency concerns, and [6]  emphasize network slicing for resource management. However, both studies lack specific solutions for seamless handover and do not propose adaptive methods for modulation and coding that respond to real-time signal conditions. Similarly, [4] discuss challenges in integrating LEO satellites into 5G networks but fall short of exploring modulation techniques necessary for efficient data transfer. This paper addresses these research gaps by developing an adaptive handover protocol that uses real-time network metrics, like Signal-to-Noise Ratio (SNR), and adjusts modulation schemes between Quadrature Amplitude Modulation and Orthogonal Frequency-Division Multiplexing, to optimize network performance during transitions [7][4]

The primary objective of this study is to design and test an adaptive handover protocol that facilitates seamless transitions between LEO satellites and 5G/6G terrestrial networks. This protocol aims to optimize handover efficiency by dynamically switching modulation schemes based on network conditions, minimizing latency and enhancing data transmission. The main research question driving this study is: How can adaptive handover protocols be optimized to ensure smooth connectivity and efficient data flow in hybrid LEO-5G/6G networks? The scope of this research focuses on high-mobility scenarios and fluctuating network conditions, such as varying SNR levels and mobility speeds, to understand the effectiveness of adaptive handover solutions in maintaining network stability [5] [7].

A simulation-based experimental approach is used in this research, with MATLAB as the primary tool for modelling the network environment. This method is effective for analysing dynamic systems like LEO-5G/6G networks, where handovers occur frequently due to satellite movement. The MATLAB simulation tests various handover protocols and modulation schemes by collecting key performance metrics, including latency, throughput, and SNR, under controlled yet realistic conditions. The simulation mirrors high-mobility scenarios, ensuring that the results are applicable to real-world conditions [8]. This approach provides reliable data for assessing how adaptive protocols perform compared to static handover methods.

The research anticipates that adaptive handover protocols will result in significant improvements in network performance, as measured by reduced latency, consistent SNR levels, and stabilized throughput. Adaptive modulation, achieved by switching between QAM and OFDM depending on real-time conditions, is expected to improve data flow during handovers, addressing one of the primary challenges in integrating LEO and terrestrial networks. Findings from this study will contribute to the field of telecommunications by providing a framework for designing adaptive handover protocols that can enhance user experiences in hybrid satellite-terrestrial networks, particularly for applications requiring continuous, high-speed connectivity [2] [9]. The insights gained can also guide future work on optimizing network performance in regions where reliable terrestrial infrastructure is lacking.

The following sections of this paper will discuss the literature relevant to LEO-5G/6G integration, detailing challenges and recent advancements in handover protocols and modulation techniques. The methodology section will elaborate on the MATLAB simulation environment and data analysis techniques. Results will showcase the key findings, focusing on the protocol's effectiveness in reducing latency and optimizing data transmission. In the discussion, findings are examined in light of existing research, and implications for future work are considered. Finally, the conclusion summarizes the research contributions and suggests potential applications and directions for further study.


<h2>Results and Discussion</h2>

Results
Objectives 
This study aimed to investigate the effectiveness of combining Low Earth Orbit satellites with 5G/6G terrestrial networks, focusing on enhancing data transmission reliability and reducing latency[20]. Key questions addressed include how modulation and coding techniques can optimize network performance under variable environmental conditions. Using simulated environments, this study offers insights into optimal configurations for seamless integration of these networks, addressing gaps in current knowledge around satellite-terrestrial connectivity [21].

Results Based on Methodology 
1.	Base Station Distribution 


 
Figure 2 Distribution of base stations (BS)
Figure 1 illustrates the distribution of base stations (BS) across the network simulation environment. Each base station provides overlapping coverage to ensure stable connectivity, which is crucial for managing handovers between terrestrial networks and LEO satellites. The results demonstrate that careful BS placement within overlapping coverage areas significantly reduces instances of data loss and dropped connections. The optimal distribution and radii of each BS ensure efficient handover, addressing connectivity stability issues that are common in satellite-terrestrial network integration scenarios.




2.	Latency Analysis 

 
Figure 3 Latency over time
Latency, a critical metric for network performance, was analysed and is depicted in Figure 2. The latency initially spiked at approximately 0.035 seconds, but over time, it decreased steadily as the adaptive protocol adjusted to network conditions[21]. This drop in latency suggests that the modulation and coding techniques employed were effective in achieving smoother data transmission. The decreasing trend validates the hypothesis that latency can be reduced by adaptive handover protocols, making the integrated network more responsive and capable of meeting real-time communication demands.






















3.	Signal-to-Noise Ratio (SNR) 

 

Figure 4 Signal-to-Noise Ratio (SNR) over time

Figure 3 shows the Signal-to-Noise Ratio (SNR) over time, a key measure for evaluating data quality and transmission stability. The SNR started at a peak of 78 dB, but later dropped and eventually stabilized at around 55 dB. The initial high SNR confirms that the network setup maintained a strong signal quality initially; however, the decline observed is likely due to interference simulated to mimic real-world conditions. This result indicates that while high SNR is achievable, maintaining it consistently under dynamic conditions remains a challenge, suggesting further opportunities for enhancement in handling signal degradation.



















4.	Throughput Measurement 


 
Figure 5 Throughput over time

Throughput, representing the data transfer rate in Mbps, was assessed to determine the network’s capacity. Figure 4 shows that the initial throughput peaked at 520 Mbps before stabilizing above 380 Mbps. This consistent high throughput across variable conditions demonstrates the protocol's ability to maintain data flow even under disturbances, supporting the hypothesis that adaptive modulation techniques are beneficial for maintaining data transmission efficiency. The high throughput is particularly beneficial for applications requiring uninterrupted data, such as remote healthcare monitoring and emergency response.




















5.	Overall Performance Metrics 

 
Figure 6 Summarizes of main performance indicators

Figure 5 summarizes the main performance indicators—latency, SNR, throughput, and modulation choices (QAM and OFDM)—over the simulation period. These metrics collectively illustrate the network's adaptability to changing conditions. Notably, latency and throughput remained stable even with fluctuating SNR, confirming that the adaptive algorithms were effective in sustaining performance[22]. This integrated view of metrics underscores the potential of LEO satellite and terrestrial network integration to provide robust connectivity for applications requiring stable performance across variable conditions.

6.	Secondary Findings 
Additional findings revealed intermittent signal losses during transitions between terrestrial and satellite networks. While not initially predicted, these results highlight potential limitations in current handover protocols, particularly in high-density environments where simultaneous connections to multiple networks are required. This insight is useful for identifying areas where protocol refinements may be necessary to further enhance connectivity stability.
7	Contradictory Results 
While the hypothesis anticipated a consistent improvement in SNR, the findings in Figure 3 reveal an unexpected decline after the initial peak. This anomaly may stem from interference factors introduced in the latter part of the simulation, suggesting that interference management might be an essential area for future research to achieve more reliable SNR under real-world conditions.





<h2>Conclusions:</h2>
This study aimed to explore the integration of Low Earth Orbit (LEO) satellite networks with 5G/6G terrestrial networks, focusing on reducing latency and improving data stability through adaptive modulation techniques and seamless handover protocols. Our research question cantered on how such integration could enhance data transmission efficiency and network reliability.
The findings demonstrate that adaptive modulation significantly enhances latency and throughput performance, while the proposed handover protocols effectively minimize data loss, providing a robust foundation for reliable satellite-terrestrial network connectivity. These results contribute to advancing the current understanding of LEO-5G/6G integration and highlight potential applications in fields requiring real-time connectivity, such as disaster response and telemedicine.
Nevertheless, the study faced limitations. The simulations were conducted in ideal conditions, lacking real-world factors like atmospheric disturbances that could affect signal quality. Future research should involve real-world testing to validate these findings under various environmental conditions and explore ways to mitigate such challenges.
Further investigation could focus on optimizing interference management, enhancing routing protocols, and leveraging machine learning to improve modulation selection. Additionally, policy adjustments in satellite frequency allocation and spectrum management may be necessary to support the widespread implementation of this technology.
This research underscores the potential of integrating LEO satellite networks with terrestrial 5G/6G systems to close the global digital divide, providing high-speed internet access worldwide. Addressing the existing limitations and pursuing further research can drive future developments in satellite-terrestrial connectivity, benefiting a range of applications and users across diverse fields.

<h2>Acknowledgements :</h2>

I would like to express my deep gratitude to Dr. Anisur Rahman and Mr. Muhammad Furqan for their insightful guidance throughout this research. Their expertise and feedback significantly contributed to the development and improvement of this study.
Special thanks to the IFN 712 department and my cluster members for their collaboration and support, which enabled a broader perspective on the research. I am also grateful to the MATLAB team for providing the essential simulation platform, which was instrumental in conducting this study.
Lastly, I am immensely grateful to my peers for their constructive discussions and invaluable inputs, and to my family for their unwavering support throughout this journey.


<p align="center">
Launch the utility: <br/>
<img src="https://i.imgur.com/62TgaWL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Select the disk:  <br/>
<img src="https://i.imgur.com/tcTyMUE.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Enter the number of passes: <br/>
<img src="https://i.imgur.com/nCIbXbg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Confirm your selection:  <br/>
<img src="https://i.imgur.com/cdFHBiU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Wait for process to complete (may take some time):  <br/>
<img src="https://i.imgur.com/JL945Ga.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sanitization complete:  <br/>
<img src="https://i.imgur.com/K71yaM2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Observe the wiped disk:  <br/>
<img src="https://i.imgur.com/AeZkvFQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
