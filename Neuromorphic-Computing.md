<todo: tidy up. a lot>

Nanoscale Brain inspired Artificial Synapses 2022 analog deep learning

Neuromorphic Computing, NEURON software

Brain Inspired Highly Scalable Neuromorphic Hardware, cointegration of single-transistor neurons and sysnapses with standard CMOS semiconductors

DeepDendrite

Memory boosting

Biophysical - Flatrion Institute for Computational Neuroscience

Linear systems - environment, biochemical signalling, 

Robustness - quality, ignore extringic noise, 

Computatonal Memory Models

Statistical models

!! find tool chain, api chain, software chain, ontologies, hierarchies space/time, i.e. LAMP(,s) for neurosience, does a grid exist?

Ontology - schema, taxonomies, data dictionaries
* Minimal Information for Neuroscience Data Standard MINDS, [GH](https://github.com/INCF/minds-schema), [WS](https://incf.github.io/minds-schema/) schema, INCF, 
* Open Archives Initiative [WS](https://www.openarchives.org/pmh/), 
* <todo: get other realted things from in silico>

Database
* CKAN [WS](https://ckan.org/) data management system, open source, open knowledge foundation

Software - anatomy
* Hippocampome.org ?

Software - blue brain project
* Blue Brain Project [GH](https://github.com/BlueBrain)
* Bluima, [GH](https://github.com/BlueBrain/bluima), NLP for neuroscience, Blue Brain project, document parsing, science papers, 
* NeuroCurator, literature anotation, code data values from literature, Blue Brain project, <todo: find it, was it deleted? renamed? refactored? >

Hardware
* Field Programmable Gate Arrays FPGA 
* Application Specific Integrated Circuits ASIC
* FACETS Flexible Analog Circuit Technology for Emulation and Simulation, wafer-scale hardware system, analog neuron and synapse circuits, builds on BrainScaleS, 
* ANC Analog Network Chip

Differential computing
* SpiNNaker project [WP](https://en.wikipedia.org/wiki/SpiNNaker), digital circuit and distributed architecture, Human Brain Porject, 
* SpiNNaker 1, [WS](https://apt.cs.manchester.ac.uk/projects/SpiNNaker/project/), PyNN API, Manchester University, SNN's
* SpiNNaker 2, [WS](https://open-neuromorphic.org/neuromorphic-computing/hardware/spinnaker-2-university-of-dresden/), [GL](https://spinnaker2.gitlab.io/) aka BIMPA, PyNN API, NEST, University of Dresden, SNN's, DNN's, 
* SpiNNcloud, SpiNNaker 2 base, ARM chip, Globally Asynchronous Locally Synchronous GALS, 
* SpiNNcloud Systems, [WS](https://spinncloud.com/)
* SpiNNcloud Platform, based on SpiNNaker 2 (BIMPA), ~circa 10 million neurons simulation, 

Lib - neural networks, circuits, layer columns, <todo: what is LAMP equivalent tool sets for neurosience. >
* PyNN, 'pine', [GH](https://github.com/NeuralEnsemble/PyNN), lib, Python, various NN types, multiple simulator support, neuromorphic hardware system support, connection-set algebra, 
* NineML, lib, connection-set algebra, 
* Connection-Set Algebra, CSA, Python, INCF [GH](https://github.com/INCF/csa), lib, 
* Connection-Set Algebra, CSA, Haskell, [WS](https://hackage.haskell.org/package/csa), lib, 

Lib - anatomy, imaging <todo: relation to PyNN or similar? use by PyNN?>
* Voxel Brain API, for brain atlas creation, and neural circuits, Python, data formats; NRRD, JSON, CSV, . Algo; DARTEL, VBM
* FiftyOne Brain, large scale brain dataset analysis

Simulator
* NEST, C++, SNN, simulator, stand alone, command line interface, 
* NEURON, simulator
* Brain, simulator
* Arbor, simulator

Org
* Neural Ensemble org, [WS](https://neuralensemble.org/), open source, neurosicence, home of PyNN
* International Neuroinformatics Coordinating Facility org, INCF, [GH](https://github.com/INCF), [WS](https://www.incf.org/), 

Gov
* Human Brain Project HBP
* EBRAINS (European Brain Research Arm for Innovation, Networking, and Science), [WS](https://www.ebrains.eu/), successor to HBP

Edu
* Neurogrid - Stanford
* BrainScaleS, wafer scale neuromorphic hardware system, University of Heidelberg, Technische Universität Dresden
* SpiNNaker - Manchseter, Heidelberg, Dresden, HBP, EBRAINS, 

## References

* Neomorphic computing, [WP](https://en.wikipedia.org/wiki/Neuromorphic_computing)
* SMIRN, memory model?
* Tensor network theory

Datamining
* Extractors
* Named entity recognition NER,  
* Connectivity satement, formalisation? relation to SPO in RDF?

Mathematics 
* Connection-Set Algebra, CSA, [WD](https://www.wikidata.org/wiki/Q46074090) 2011, [WD](https://www.wikidata.org/wiki/Q31052359) 2012, [DOI](https://doi.org/10.1007/s12021-012-9146-1) july 2012, info, implementations in Python, C++, other, [PDF](https://neuralensemble.org/media/slides/Djurfeldt_CSA_CodeJam5.pdf), info, Mikael Djurfeldt, INCF/KTH, neuralensemble, presentation - slide deck
