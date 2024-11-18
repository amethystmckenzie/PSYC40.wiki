<div align="center">
  
# About The Human Connectome Project

<div align="center">
<code><a href="Home">Home</a></code> | <code><a href="About">About</a></code> | <code><a href="Applications">Applications</a></code> | <code><a href="Future">Potential</a></code> | <code><a href="FAQ">FAQ</a></code>
<br><br>

HCP is all about mapping the brain's complex network of connections to reveal how different regions work together to shape thoughts, behaviours and cognitive functions that truly mirror the brain’s architecture. By integrating neuroscience, computer science, and advanced data analysis & imaging technology, HCP is creating a comprehensive "wiring diagram" of the brain. But this isn't just about mapping structures—it’s about understanding how these connections work in real time. To me, this is the ultimate goal of computational neuroscience—to model and replicate the mind in order to better understand it. 

_As Professor Granger quoted our first day of class:_

`If we understand our own brains, perhaps we can outperform them.`


***
**Contents of Page**

[Mapping the Connectome:](#mapping-the-connectome-structural-and-functional-networks)
  
  [Structural MRI](#structural-mri)
  [Diffusion MRI](#diffusion-mri)
  [Functional MRI](#functional-mri)

--

[Data Collection:](#data-collection)

  [Extensive Participant Data](#extensive-participant-data)
  [Data Processing](#data-processing)
  [Data Quality Control](#data-quality-control)

***



![Picture 13](https://github.com/user-attachments/assets/2a82b4e2-17c1-4fe7-8e1a-dd4c431c425f)


## Mapping the Connectome: Structural and Functional Networks
_One of the most fascinating parts of the HCP is its focus on mapping both structural and functional networks within the brain...but how does it do this?_
</div>

> ### **Structural MRI**
- The HCP uses high-resolution T1-weighted (1) and T2-weighted scans (2), which are typically used to obtain clear images of brain anatomy. These sequences help map gray matter, white matter, and cerebrospinal fluid regions. Standardised structural MRI sequences ensure consistency in spatial resolution, contrast, and signal-to-noise ratio.

<div align="center">

![t1t2flairbrain jpg copy](https://github.com/user-attachments/assets/a91f56dc-56e8-470f-be25-f078024cb691)

</div>

> ### **Diffusion MRI**

- The HCP uses **diffusion MRI** (dMRI) to trace physical connections in the brain, capturing the pathways along which information travels. This technique allows researchers to visualise the "wiring" of the brain, showing how different regions are linked via white matter tracts.

- dMRI is a non-invasive neuroimaging technique that utilises the movement (or "diffusion") of water molecules within tissues to generate images. Water molecules in the brain move along pathways in predictable ways (depending on the tissue’s structure). By measuring how water diffuses, dMRI gives us insight into the brain’s microstructural properties.

<div align="center">
<img src="https://github.com/user-attachments/assets/338b83bd-3c7d-4e5d-9d13-c4816b1f338a" width="800">
</div>

- dMRI reveals the microstructural organisation of brain tissues, including the density, integrity, and direction of white matter tracts.By tracing these white matter pathways, researchers can create a map of the brain’s structural connectome. This "wiring diagram" illustrates how different areas are connected, providing a foundation for understanding how signals travel and how brain architecture relates to function.

- DTI is a specific type of dMRI. It is the most common and foundational dMRI technique, using a mathematical model (a "tensor") to represent the directional movement of water molecules. 


> ### **Functional MRI**

- The HCP also uses **functional MRI** (fMRI) to examine how different brain regions communicate in real-time. fMRI captures which areas of the brain "light up" simultaneously, showing that they are likely working together during specific cognitive processes. This synchronisation, known as **functional connectivity**, reveals networks involved in various mental states, like attention, memory, and emotion. 
- Unlike dMRI, which maps physical structure, fMRI is focused on <u>activity</u> within the brain. This technique observes blood flow changes, which is what reflects that neural activity, in response to tasks (such as memory exercises) or during rest. This approach reveals functional connections—how various areas synchronise during specific cognitive processes or mental states. 

> It’s like watching the brain’s “software” in action! showing which regions communicate to perform tasks or respond to external stimuli💡

<div align="center">

![812064135b8141d48e1881dd6c7900e5 png copy](https://github.com/user-attachments/assets/c2d37614-899b-4c17-9419-3c95d7f0c16b)

</div>

Together, these imaging techniques provide a pretty comprehensive map of the brain's structure and function, giving us a view of both the "hardware" (the structural pathways) and the "software" (the active networks) of brain connectivity. By combining dMRI and fMRI, the HCP can capture the brain’s physical connections and the functional dynamics that emerge from those connections! (cool, right?)

<div align="center">

## Data Collection
_How does the HCP collect and train its data?_

![essay-white-matter-fibers-hcp-dataset-red-corpus-callosum jpg copy](https://github.com/user-attachments/assets/63535bf8-694c-4b52-bcd8-75ee1ccdc594)

</div>

The HCP's (arguably) most incredible strength is its vast, diverse, and meticulously organised data collection, which has become a valuable resource for researchers around the world. By openly sharing its data, the HCP creates an environment of collaboration--enabling discoveries that extend well beyond its original objectives.

> ### Extensive Participant Data

`The HCP collects its data through a carefully controlled process involving hundreds of voluntary participants.`
- The HCP recruited a large cohort of healthy adult participants, aiming for diversity in age, sex, and other demographic factors (i.e. socioeconomic, handedness, race, etc.) to create a representative dataset. Most participants were between 22 and 35 years old to establish a baseline of healthy adult brain connectivity.
- Participants volunteered for the project and gave informed consent, agreeing to undergo multiple imaging sessions, complete cognitive tests, and provide other data over the study period.

> ### Data Processing
`The HCP gathers its data from the following information...`
- **Neuroimaging Data**: The core of HCP data collection which we went over above (dMRI + fMRI). 
- **Cognitive Data**: Alongside brain imaging, the HCP collects data on each participant’s cognitive abilities and behaviour to understand how brain structure and function relate to individual differences in thinking and personality. Some of these tests include:
  - **Memory**: Participants are asked to remember sequences or items over short periods. 
    - Verbal memory (e.g., recalling words or stories)
    - Visual memory tasks (e.g., remembering images or spatial arrangements)

  - **Attention**: Participants might complete tasks that require sustained focus over time or selective attention tasks where they respond to specific stimuli while ignoring distractions. 
    - Continuous performance tasks (CPT) 
  
  - **Language**: Language assessments can include tests like reading comprehension or verbal fluency tasks, where participants must generate as many words as possible in a given category within a short timeframe. 
  
  - **Executive Function**: Executive function tests assess skills like problem-solving, decision-making, and impulse control. 
    - The Stroop Task (measuring response inhibition and cognitive flexibility)
    - Task-switching tests (measuring ability to switch between different mental tasks or rules)

  - **Processing Speed**: Tasks that measure processing speed evaluate how quickly participants can perceive and react to information. 
    - Participants might complete timed tasks where they match symbols or recognise patterns.

- **Personality and Behaviour**: The HCP also includes self-reported surveys on personality traits, emotional states, and lifestyle factors (i.e. sleep, exercise, diet, substance use), providing insight into how brain connectivity might correlate with personality and behavioural tendencies.
- **Genetic Data**: In some cases, the HCP collected genetic information from participants. This data allows researchers to study potential links between genetic variations, heritability and brain connectivity--how might genetics influence brain structure and function?

- Each participant undergoes several imaging sessions, ensuring that high-quality, high-resolution data is collected. The sessions can take several hours, and participants are often scanned multiple times to increase reliability.
  - **Task-Based fMRI**: During fMRI scans, participants perform specific cognitive tasks such as the ones listed above. These tasks activate different brain networks, helping researchers understand which areas of the brain work together for different functions.
  - **Resting-State fMRI**: Participants are also scanned at rest (with no specific task), which reveals the brain’s default functional networks. Resting-state fMRI is important for mapping _intrinsic_ connectivity patterns that represent the brain’s baseline functional organisation.

> ### Data Quality Control
- The HCP uses standardised imaging protocols (MRI, dMRI, fMRI) and rigorous data collection procedures to ensure consistency and accuracy. This makes it easier for researchers worldwide to compare results and conduct reproducible studies.

- Raw imaging data is preprocessed (e.g., motion correction, spatial alignment, etc.) before being shared to ensure quality and consistency. Preprocessed data is easier for researchers to analyse and integrate into computational models

`Why is this needed?`
- Motion can blur and distort MRI images, so standardised protocols often include motion correction algorithms. These algorithms detect and adjust for participant movement, aligning all images in a time series to reduce artifacts.
- Data from sessions with excessive motion that cannot be corrected may be excluded based on set thresholds for head movement.

`What else can help preserve the quality of collected data?`
- Software tools like [FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/) (FMRIB Software Library), [SPM](https://www.fil.ion.ucl.ac.uk/spm/) (Statistical Parametric Mapping), and the HCP-specific [HCP Pipelines](https://www.humanconnectome.org/software/hcp-mr-pipelines) are often used to preprocess raw MRI data. 
  - These pipelines apply standardised steps such as motion correction, brain extraction (skull-stripping), normalisation to standard brain templates, and smoothing (which we should be somewhat familiar with now after project 2!)
  - Data is often transformed to fit a standardised template, such as the **MNI (Montreal Neurological Institute) template**, to align brain structures across participants. This standardisation allows for easier comparison and group analysis.

- Magnetic field inhomogeneities (lack of uniformity) can distort images, especially in fMRI and dMRI. **Field maps** measure these inhomogeneities and are used to correct distortions during preprocessing.
- **Gradient nonlinearity** correction adjusts for other distortions made by scans, ensuring that the images are spatially accurate.
- MRI data can also be affected by scanner noise or physiological artifacts (like heartbeat or breathing). Techniques like **Signal-to-Noise Ratio (SNR)** and **Independent Component Analysis (ICA)** are used in fMRI preprocessing to identify and remove noise components that don’t correspond to brain activity. In SNR, the "signal" is the message or data we want to focus on and the "noise" is the unwanted disruptions which can include thermal noise and interference. Data with an SNR below a certain level may be flagged for review or discarded.

<div align="center">
  <img src="https://github.com/user-attachments/assets/56359987-064c-4333-b7a3-fefd1b3b5dc7" width="800">

</div>

- After all this scanning...data is run through automated QC checks that flag issues like low contrast, motion artifacts, and alignment errors. These checks help identify problematic datasets that might require manual review or re-scanning.
- Trained technicians or researchers may also manually inspect the data for issues missed by automated checks. Visual inspection of slices can identify distortions or artifacts not detected algorithmically.
- In some cases, repeat scans are performed on a subset of participants to assess reproducibility. This involves scanning the same participant multiple times to ensure that the measurements are consistent, which helps validate the reliability of the imaging protocols (me when I employ the scientific method).

