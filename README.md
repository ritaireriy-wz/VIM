<!-- ============================== HEADER ============================== --> <p align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&color=0:0B1120,50:12305A,100:0F766E&text=Rita%20Nyakio%20Ireri&fontSize=46&fontColor=E2E8F0&fontAlignY=36&desc=MSc%20Computer%20Science%20for%20Autonomous%20Systems%20%C2%B7%20ELTE%20Budapest&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="header"/> </p> <p align="center"> <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3200&pause=900&color=5EEAD4&center=true&vCenter=true&width=720&lines=Vision-Language-Action+models+for+robot+manipulation;Deep+learning+from+first+principles+in+PyTorch;Signal+%26+image+restoration+in+MATLAB;Human+factors+of+automated+driving" alt="typing"/> </p> <p align="center"> <img src="https://img.shields.io/badge/ELTE-MSc%20Autonomous%20Systems-0B1120?style=for-the-badge&labelColor=12305A" /> <img src="https://img.shields.io/badge/Stipendium-Hungaricum%20Scholar-0B1120?style=for-the-badge&labelColor=0F766E" /> <img src="https://img.shields.io/badge/BSc-First%20Class%20Honours-0B1120?style=for-the-badge&labelColor=334155" /> </p> <br/>
Profile
yaml
based_in:     Budapest, Hungary
studying:     MSc Computer Science for Autonomous Systems — Eötvös Loránd University (ELTE)
researching:  Adaptive action chunking & replanning for Vision-Language-Action policies
building:     Deep networks in PyTorch · DSP pipelines in MATLAB · full-stack apps in Django
background:   BI engineering · RPA · data analytics (Coca-Cola Beverages Africa, Old Mutual, Kenya Power)

I sit between robot learning, deep learning and human factors. My work asks how autonomous systems decide when to act and when to replan, and how people actually behave around them. I came to research from industry, where I built BI pipelines and automation that people used every day. I still want my research to end in something that works.

<br/>
Research Focus
<table> <tr> <td width="33%" valign="top">

Robot Learning<br/> <sub>Vision-language-action models, action chunking, training-free uncertainty signals for replanning on LIBERO.</sub>

</td> <td width="33%" valign="top">

Deep Learning<br/> <sub>MLPs to Transformers built from first principles: backprop, autograd, CNNs, ResNets, RNN/LSTM, attention.</sub>

</td> <td width="33%" valign="top">

Human-Centred Autonomy<br/> <sub>SAE J3016 automation levels, driver responsibility, cognitive bias and error in real traffic.</sub>

</td> </tr> </table> <br/>
Selected Work
<table> <tr> <td width="50%" valign="top">
SmolVLA Robustness Study

<img src="https://img.shields.io/badge/status-in%20progress-0F766E?style=flat-square" /> <img src="https://img.shields.io/badge/type-research%20paper-12305A?style=flat-square" />

How robust is small-scale action generation to language? This is a controlled perturbation study of the SmolVLA model on the LIBERO manipulation benchmark. It compares four training-free replanning signals on a frozen policy against compute-matched fixed-horizon baselines: sample disagreement, denoising variance, cross-attention entropy and self-attention.

<sub>Role: Introduction & literature base (LaTeX / BibTeX) · co-authored with M. Zahid, S. Kakhiani, H. Hajiaga</sub>

VLA LeRobot LIBERO PyTorch LaTeX

</td> <td width="50%" valign="top">
AdaptChunk-VLA

<img src="https://img.shields.io/badge/type-research%20proposal-12305A?style=flat-square" /> <img src="https://img.shields.io/badge/horizon-24%20months-334155?style=flat-square" />

A grant-style research proposal that grows the SmolVLA findings into a programme on adaptive action-chunk lengths: the policy decides how far ahead to commit instead of using a fixed horizon.

The proposal covers a three-partner consortium (UBB Cluj-Napoca, ELTE, and an industry partner invented for the exercise), work packages, milestones M1–M5, an 800k RON budget and about 151 person-months.

<sub>Role: ELTE partner team (P1)</sub>

Research design Grant writing Robotics

</td> </tr> <tr> <td width="50%" valign="top">
Deep Network Development

<img src="https://img.shields.io/badge/stack-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/env-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />

An end-to-end PyTorch MLP on a student-performance dataset. It is first a regressor that predicts the final grade (G3), then reworked into a 3-class classifier, with preprocessing, training loops, validation and evaluation.

Practice notebooks go from backprop and autograd through CNNs, ResNet transfer learning, RNN/LSTM and attention to Transformers.

torch numpy pandas scikit-learn matplotlib

</td> <td width="50%" valign="top">
Audio & Image Restoration

<img src="https://img.shields.io/badge/stack-MATLAB-0076A8?style=flat-square" /> <img src="https://img.shields.io/badge/domain-DSP-334155?style=flat-square" />

Audio: restored a corrupted recording. Band-stop filters remove the mains hum, and pitch shifting with window-wise resampling corrects the structural distortion.

Image: removed periodic stripe noise and corrected a geometric distortion in a damaged image, working in both the frequency and spatial domains.

Signal Processing Toolbox Audio Toolbox Image Processing Toolbox FFT

</td> </tr> <tr> <td width="50%" valign="top">
Driving Automation in the Wild
<img src="https://img.shields.io/badge/framework-SAE%20J3016-12305A?style=flat-square" />

This project classifies deployed systems against the SAE J3016 levels: Tesla FSD (Supervised) in Canada and Ford BlueCruise in the US. A comparative analysis sets Mercedes-Benz DRIVE PILOT (L3) against Ford BlueCruise (L2) in Germany, looking at the operating domain, what the driver must still do, and who is liable.

Automated driving Safety Regulation

</td> <td width="50%" valign="top">
Human Factors in Traffic
<img src="https://img.shields.io/badge/method-field%20observation-0F766E?style=flat-square" />

Three original field studies:

Cognitive bias: inattentional blindness, expectancy and risk compensation.
Error-inducing design: five features of the road environment that make mistakes more likely.
Queue psychology: timed observation of a signalised crossing, measuring waits, red-light violations and impatience.

Human factors Road safety Behavioural research

</td> </tr> </table> <br/>
Engineering & Industry
<table> <tr> <td width="33%" valign="top">

VIM — Rental Management Platform<br/> <sub>A multi-role Django platform (admin, rental manager, tenant) with tenancy subscriptions, agreements and deposit workflows. It is planned to take M-Pesa and card payments. Built in sprints with Docker and CI/CD from day one.</sub>

</td> <td width="33%" valign="top">

Forex Signal Agent<br/> <sub>A learning-stage trading agent that uses an EMA(12/26) crossover with ATR-based position sizing on Alpha Vantage data. It puts backtesting rigour and explainability ahead of raw returns.</sub>

</td> <td width="33%" valign="top">

Enterprise BI & Automation<br/> <sub>Power BI pipelines on 300K+ transaction rows using star-schema models, DAX and Power Query M. Includes a master-data accuracy programme with 15 KPIs and route optimisation for 66 outlets, plus Power Platform automation.</sub>

</td> </tr> </table> <br/>
Stack
<p align="center"> <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,matlab,latex,django,docker,githubactions,git,vscode,linux&perline=11" /> </p> <table> <tr><td><b>Deep Learning</b></td><td> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/torch.autograd-1E293B?style=flat-square" /> <img src="https://img.shields.io/badge/torch.nn-1E293B?style=flat-square" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/LeRobot-1E293B?style=flat-square" /> </td></tr> <tr><td><b>Scientific Python</b></td><td> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" /> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" /> <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" /> <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" /> </td></tr> <tr><td><b>Signals & Vision</b></td><td> <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square" /> <img src="https://img.shields.io/badge/Signal%20Processing%20Toolbox-1E293B?style=flat-square" /> <img src="https://img.shields.io/badge/Audio%20Toolbox-1E293B?style=flat-square" /> <img src="https://img.shields.io/badge/Image%20Processing%20Toolbox-1E293B?style=flat-square" /> </td></tr> <tr><td><b>Robotics Research</b></td><td> <img src="https://img.shields.io/badge/SmolVLA-0F766E?style=flat-square" /> <img src="https://img.shields.io/badge/LIBERO%20benchmark-0F766E?style=flat-square" /> </td></tr> <tr><td><b>Backend & DevOps</b></td><td> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" /> </td></tr> <tr><td><b>Data & Automation</b></td><td> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logoColor=black" /> <img src="https://img.shields.io/badge/DAX-1E293B?style=flat-square" /> <img src="https://img.shields.io/badge/Power%20Query%20M-1E293B?style=flat-square" /> <img src="https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square" /> <img src="https://img.shields.io/badge/Power%20Apps-742774?style=flat-square" /> <img src="https://img.shields.io/badge/RPA-1E293B?style=flat-square" /> </td></tr> <tr><td><b>Research Writing</b></td><td> <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" /> <img src="https://img.shields.io/badge/Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white" /> <img src="https://img.shields.io/badge/BibTeX-1E293B?style=flat-square" /> </td></tr> </table> <br/> <details> <summary><b>Coursework depth</b></summary> <br/>
Course	Core topics
Deep Network Development	Regression & logistic regression · gradient descent · regularisation & early stopping · backpropagation via computational graphs · CNNs · ResNet & transfer learning · RNN/LSTM · attention · Word2Vec, BPE, Transformers
Image & Signal Processing	LTI systems & filters · RC circuits · Fourier series & transform · DFT/FFT · sampling, quantisation & windowing · image filtering & restoration
Research Methodologies	IMRaD writing · experimental design · controlled perturbation studies · proposal & budget design
Human Factors in Traffic	Attention & memory · workload · trust & emotion · cognitive bias · error-inducing design
Autonomous Driving	SAE J3016 taxonomy · ODD · L2 vs L3 responsibility & regulation
</details> <br/>
Education
	
MSc Computer Science for Autonomous Systems	Eötvös Loránd University (ELTE), Budapest · 2026 – present · Stipendium Hungaricum
BSc Business Information Technology	Strathmore University, Nairobi · First Class Honours, GPA 3.74 / 4.0
<br/>
Contact
<p align="left"> <a href="https://www.linkedin.com/in/YOUR-LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" /></a> <a href="mailto:YOUR-EMAIL"><img src="https://img.shields.io/badge/Email-0B1120?style=for-the-badge&logo=gmail&logoColor=white" /></a> </p> <p align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:0F766E,50:12305A,100:0B1120" width="100%" alt="footer"/> </p>
