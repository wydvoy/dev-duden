# Computational chemistry and biology

Molecules, genomes and the software that studies them.

### bioinformatics
**Meaning:** The field that uses algorithms, statistics and databases to analyze biological data, especially DNA, RNA and protein sequences. Daily work includes aligning reads, finding variants and comparing genomes.
**Usage:** "The lab generates the reads, and bioinformatics turns them into a list of mutations."
**Related:** sequence alignment, genome assembly, variant calling, computational chemistry
**Plain:** Using computers to make sense of biological information such as genetic code.
**Simple:** Searching millions of pages of a living thing's instruction book for the few words that differ.

### computational chemistry
**Meaning:** The study of molecules and reactions by computer, using quantum mechanical calculations for electrons and faster classical models for large systems. It predicts structures, energies and properties and helps decide which experiments to run.
**Usage:** "Computational chemistry narrowed 500 candidate catalysts down to ten for the lab."
**Related:** ab initio method, energy minimization (geometry relaxation), free energy calculation, protein-ligand docking
**Plain:** Working out how molecules behave by calculating instead of mixing them in a lab.
**Simple:** Trying furniture arrangements on a floor plan before carrying anything heavy.

### sequence alignment
**Meaning:** Arranging DNA, RNA or protein sequences, with gaps where needed, so that matching positions line up. A scoring scheme ranks alignments, which reveal similarity, mutations and likely shared origin.
**Usage:** "The alignment shows a three-letter deletion compared with the reference."
**Related:** BLAST, variant calling, phylogenetic tree, FASTA and FASTQ
**Plain:** Placing two genetic texts side by side to see where they match and where they differ.
**Simple:** Comparing two drafts of a letter, leaving blanks where one has words the other lacks.

### BLAST
**Meaning:** Basic Local Alignment Search Tool, a program that quickly finds regions of similarity between a query sequence and a large database. It reports scores and an expectation value estimating how many such hits would occur by chance.
**Usage:** "BLAST that unknown sequence and see which organism it matches."
**Related:** sequence alignment, FASTA and FASTQ, bioinformatics, p-value (statistical significance)
**Plain:** A search engine for genetic sequences that finds the most similar known ones.
**Simple:** Humming a few bars to an app that finds songs containing a similar tune.

### genome assembly
**Meaning:** Reconstructing long genome sequences from many short or long sequencing reads by finding their overlaps. Repeated regions are ambiguous, so the result is often a set of contigs rather than complete chromosomes.
**Usage:** "The assembly is fragmented, we need long reads to get through the repeats."
**Related:** FASTA and FASTQ, sequence alignment, variant calling, bioinformatics
**Plain:** Putting many small pieces of DNA text back together into the full book.
**Simple:** Rebuilding a shredded document by matching strips whose words overlap.

### variant calling
**Meaning:** Identifying positions where a sample's DNA differs from a reference genome, from aligned sequencing reads. Software weighs read depth and quality to separate real variants from sequencing errors.
**Usage:** "Filter out variant calls supported by only two reads."
**Related:** sequence alignment, BAM and VCF files, genome assembly, quality control
**Plain:** Finding where one person's or organism's genetic text differs from the standard copy.
**Simple:** Checking many photocopies against the master page: a change seen on most copies is real, a single smudge is not.

### FASTA and FASTQ
**Meaning:** Two text formats for biological sequences. FASTA holds a header line and the sequence, while FASTQ adds a quality score for every base and is the usual output of sequencers.
**Usage:** "The FASTQ files are gzipped, and the reference genome is a plain FASTA."
**Related:** BAM and VCF files, sequence alignment, genome assembly, BLAST
**Plain:** Simple file types for storing genetic letters. One of them also notes how sure the machine was about each letter.
**Simple:** A typed transcript, and a second version with a confidence mark under every single letter.

### BAM and VCF files
**Meaning:** BAM is the compressed binary form of SAM and stores sequencing reads with their alignment positions. VCF, the Variant Call Format, lists differences from a reference with quality and genotype information.
**Usage:** "Index the BAM first, then call variants and send me the VCF."
**Related:** variant calling, sequence alignment, FASTA and FASTQ, bioinformatics
**Plain:** One file records where each DNA snippet fits, the other lists the differences found.
**Simple:** A detailed logbook of every sighting, and a short summary of only the unusual ones.

### RNA-seq analysis
**Meaning:** Estimating which genes are active, and how strongly, by sequencing a sample's RNA, mapping or counting the reads per gene, normalizing, and testing for differences between conditions.
**Usage:** "The RNA-seq analysis shows 200 genes up after treatment, but we only had two replicates."
**Related:** single-cell analysis, normalization (data scaling), p-value (statistical significance), Biopython and Bioconductor
**Plain:** A way to see which genes a cell is currently using and how much.
**Simple:** Counting which cookbook pages are stained shows which recipes the kitchen really cooks.

### single-cell analysis
**Meaning:** Measuring molecules, most often RNA, in thousands of individual cells instead of a blended sample. The analysis filters poor cells, reduces dimensions and clusters cells to find types and states.
**Usage:** "Single-cell analysis found a rare cell type that the bulk data averaged away."
**Related:** RNA-seq analysis, clustering (k-means), principal component analysis (PCA), normalization (data scaling)
**Plain:** Studying each cell on its own to see how they differ from one another.
**Simple:** Tasting each grape separately instead of drinking the juice made from all of them.

### phylogenetic tree
**Meaning:** A branching diagram of inferred evolutionary relationships between species, genes or virus samples, computed from aligned sequences. It is an estimate, often reported with support values for its branches.
**Usage:** "On the phylogenetic tree, the new sample sits right next to last winter's strain."
**Related:** sequence alignment, clustering (k-means), maximum likelihood estimation (MLE), bioinformatics
**Plain:** A family tree for living things or genes, worked out from how similar their genetic text is.
**Simple:** Copies of a hand-copied story can be sorted into branches by the copying mistakes they share.

### Biopython and Bioconductor
**Meaning:** Two open-source collections for biological data. Biopython is a Python library for sequences, file formats and database access, and Bioconductor is a large set of R packages for genomic analysis.
**Usage:** "Parse the files with Biopython and do the differential expression with a Bioconductor package."
**Related:** Python, bioinformatics, RNA-seq analysis, FASTA and FASTQ
**Plain:** Free toolboxes that save biologists from writing common data programs themselves.
**Simple:** A stocked workshop for one trade, so you don't have to make your own saws first.

### Protein Data Bank (PDB file)
**Meaning:** A public archive of experimentally determined 3D structures of proteins, nucleic acids and complexes. Its classic PDB text format lists atom coordinates, and the newer standard format is mmCIF.
**Usage:** "Download the structure from the Protein Data Bank and strip the water before docking."
**Related:** protein folding prediction (AlphaFold), protein-ligand docking, SMILES string, root mean square deviation (RMSD)
**Plain:** An open library of the 3D shapes of biological molecules, with files listing where each atom sits.
**Simple:** A catalog of building plans that give the exact position of every brick.

### SMILES string
**Meaning:** A compact line notation describing a molecule's atoms and bonds as text, for example CCO for ethanol. One molecule can have several valid strings, so tools produce a canonical form for comparison.
**Usage:** "Give me the SMILES string and I'll generate 3D coordinates from it."
**Related:** computational chemistry, protein-ligand docking, Protein Data Bank (PDB file), ab initio method
**Plain:** A short line of letters and symbols that spells out how a molecule is put together.
**Simple:** Writing a chess game as a line of moves instead of drawing every board.

### Hartree-Fock method
**Meaning:** A quantum chemistry method that treats each electron as moving in the average field of the others and solves for orbitals self-consistently. It misses electron correlation and is often the starting point for more accurate methods.
**Usage:** "Hartree-Fock underestimates the binding here, add correlation on top."
**Related:** coupled cluster method, SCF convergence (self-consistent field), exchange-correlation functional, ab initio method
**Plain:** A basic way to calculate how electrons arrange themselves, assuming each one only feels the others on average.
**Simple:** Planning your walk through a crowd by its overall density, without watching how each person dodges you.

### coupled cluster method
**Meaning:** A family of highly accurate electronic structure methods that add electron correlation on top of a reference such as Hartree-Fock. CCSD(T) is a widely used benchmark, but its cost grows so steeply that it suits small molecules.
**Usage:** "Check the DFT energies against coupled cluster on the small fragment."
**Related:** Hartree-Fock method, ab initio method, computational cost (time complexity), exchange-correlation functional
**Plain:** A very precise and very expensive way to calculate the energy of molecules.
**Simple:** A master watchmaker's inspection: trusted to judge other work, too slow to use on every watch.

### exchange-correlation functional
**Meaning:** In density functional theory, the approximate term capturing quantum effects between electrons that has no known exact form. The choice of functional, such as PBE or B3LYP, strongly affects accuracy.
**Usage:** "Say which exchange-correlation functional you used, the band gap depends on it."
**Related:** Hartree-Fock method, pseudopotential, VASP and Quantum ESPRESSO, SCF convergence (self-consistent field)
**Plain:** The part of a popular molecule calculation that has to be estimated, with several recipes to choose from.
**Simple:** Map makers must flatten a round globe somehow, and each projection gets different things right.

### VASP and Quantum ESPRESSO
**Meaning:** Widely used density functional theory packages for solids and surfaces based on plane waves. VASP is commercially licensed, while Quantum ESPRESSO is open source.
**Usage:** "Relax the slab in Quantum ESPRESSO before you compute the adsorption energy."
**Related:** pseudopotential, k-point sampling, exchange-correlation functional, Gaussian and ORCA (quantum chemistry programs)
**Plain:** Two programs that calculate how materials behave from the electrons and atoms inside them.
**Simple:** A virtual materials lab where you build a crystal on screen and ask how it holds together.

### Gaussian and ORCA (quantum chemistry programs)
**Meaning:** Software packages for electronic structure calculations on molecules, such as geometry optimization, energies and spectra. Gaussian is commercial, and ORCA is free for academic use under its license.
**Usage:** "Submit the ORCA input with eight cores, the frequency job takes a while."
**Related:** Hartree-Fock method, coupled cluster method, VASP and Quantum ESPRESSO, energy minimization (geometry relaxation)
**Plain:** Programs that chemists use to calculate the shape and energy of molecules.
**Simple:** Like two different brands of advanced calculator, each built for questions about molecules.

### pseudopotential
**Meaning:** An effective potential that replaces the nucleus and tightly bound inner electrons of an atom, so only the outer electrons are computed explicitly. This greatly reduces cost, and each file is made for a particular element and functional.
**Usage:** "Use pseudopotentials generated with the same functional as your calculation."
**Related:** VASP and Quantum ESPRESSO, exchange-correlation functional, k-point sampling, approximation
**Plain:** A shortcut that lumps the inner, unchanging part of an atom together so the computer only follows the active electrons.
**Simple:** To study how two people shake hands, you model their hands in detail and treat the rest as one body.

### k-point sampling
**Meaning:** Approximating integrals over a crystal's reciprocal space by a finite grid of k-points. Metals and small unit cells need dense grids, and results should be converged with respect to the grid.
**Usage:** "The energy still shifts when we add k-points, so the sampling isn't converged."
**Related:** VASP and Quantum ESPRESSO, mesh convergence study, pseudopotential, quadrature
**Plain:** In crystal calculations, checking a selection of electron wave directions and averaging, instead of all of them.
**Simple:** A poll asks enough people across town to get the opinion right without asking everyone.

### SCF convergence (self-consistent field)
**Meaning:** The loop in electronic structure calculations where the electron density determines the potential, which gives a new density, repeated until it stops changing. Difficult systems may oscillate and need density mixing or smearing.
**Usage:** "SCF won't converge on this metal cluster, reduce the mixing and add some smearing."
**Related:** Hartree-Fock method, Anderson acceleration, convergence, initial guess
**Plain:** The program guesses where electrons are, recalculates and repeats until the guess and the result agree.
**Simple:** Friends adjust seats around a table until nobody wants to move anymore.

### solvation model (explicit and implicit solvent)
**Meaning:** A way to include the surrounding liquid. Explicit solvent simulates individual solvent molecules, while implicit solvent replaces them with a continuous medium, which is much cheaper but misses specific interactions such as particular hydrogen bonds.
**Usage:** "Screen with implicit solvent, then rerun the best hits in explicit water."
**Related:** computational chemistry, radial distribution function, free energy calculation, protein-ligand docking
**Plain:** Two ways to account for the water around a molecule: every water molecule separately, or water as a smooth background.
**Simple:** Painting a crowd face by face versus as a soft wash of color behind the main figure.

### free energy calculation
**Meaning:** Estimating the change in free energy for a process such as binding or solvation, including entropy effects, by sampling many configurations with techniques such as thermodynamic integration or free energy perturbation.
**Usage:** "The free energy calculation puts the second compound ahead, but the error bars overlap."
**Related:** enhanced sampling (metadynamics, umbrella sampling), protein-ligand docking, NVE, NVT and NPT ensembles, uncertainty
**Plain:** Working out how strongly nature favors one molecular outcome over another.
**Simple:** How often people pick one park over another reflects both how nice it is and how much room it has.

### enhanced sampling (metadynamics, umbrella sampling)
**Meaning:** Methods that add bias to a molecular simulation so it crosses energy barriers and visits rare states that would otherwise take far too long, then correct for the bias to recover true probabilities.
**Usage:** "Plain MD never sees the ring flip, so we use metadynamics along that angle."
**Related:** free energy calculation, trajectory file (MD trajectory), Langevin dynamics, MCMC convergence diagnostics (R-hat, effective sample size)
**Plain:** Tricks that push a molecule simulation into rare situations, then adjust the numbers so the picture stays fair.
**Simple:** Nudging a ball over the hill between two valleys so you can map both sides.

### radial distribution function
**Meaning:** A function, often written g(r), giving how likely it is to find a particle at distance r from another, relative to a uniform spread. Its peaks show the neighbor shells in liquids and solids.
**Usage:** "The first peak in the radial distribution function is too close, check the force field."
**Related:** trajectory file (MD trajectory), cutoff radius (cutoff distance), histogram, solvation model (explicit and implicit solvent)
**Plain:** A curve showing at which distances atoms tend to find their neighbors.
**Simple:** Standing in a queue, people cluster at comfortable arm's length and almost never closer.

### root mean square deviation (RMSD)
**Meaning:** The square root of the average squared distance between corresponding atoms of two structures, usually after superimposing them. It tracks how far a simulated molecule drifts from a reference shape.
**Usage:** "The backbone RMSD levels off after 20 nanoseconds, so start the analysis there."
**Related:** trajectory file (MD trajectory), Protein Data Bank (PDB file), root mean square error (RMSE), protein-ligand docking
**Plain:** One number saying how different two 3D shapes of the same molecule are.
**Simple:** Lay two copies of a dance pose over each other and average how far each joint is off.

### SHAKE and LINCS (bond constraints)
**Meaning:** Algorithms that keep chosen bond lengths fixed during molecular dynamics, usually bonds to hydrogen. Removing their fast vibration allows a larger time step, commonly 2 femtoseconds instead of about 1.
**Usage:** "Turn on LINCS for bonds to hydrogen so we can use a 2 femtosecond step."
**Related:** time step (dt, timestep), leapfrog method, Langevin dynamics, stiffness
**Plain:** Methods that hold certain atom connections rigid so the simulation can take bigger steps.
**Simple:** Replace a jittery spring with a solid rod and you no longer need to watch it so closely.

### Langevin dynamics
**Meaning:** Molecular motion computed with the forces plus a friction term and random kicks that mimic collisions with an unseen environment. It also works as a thermostat that holds the temperature steady.
**Usage:** "Use Langevin dynamics with weak friction to keep it at 300 kelvin."
**Related:** NVE, NVT and NPT ensembles, stochastic differential equation, solvation model (explicit and implicit solvent), random number generator (PRNG)
**Plain:** Simulating particles as if they were constantly slowed and jostled by surroundings you don't model.
**Simple:** A pollen grain on water jitters and drags as unseen molecules bump into it.

### systems biology model (SBML)
**Meaning:** A mathematical model of interacting parts in cells, such as reaction or gene networks, often solved as differential or stochastic equations. SBML, the Systems Biology Markup Language, is an XML format for exchanging such models.
**Usage:** "Export the pathway model as SBML so their simulator can load it."
**Related:** ordinary differential equation, deterministic vs stochastic model, neuron model (Hodgkin-Huxley), numerical model
**Plain:** A computer description of how the parts inside a cell affect each other, with a standard file type for sharing it.
**Simple:** A wiring diagram of a house that shows which switch turns on which lamp and how fast.

### neuron model (Hodgkin-Huxley)
**Meaning:** Differential equations describing how a nerve cell's membrane voltage changes as ion channels open and close. The Hodgkin-Huxley model reproduces action potentials and is the basis for many more detailed or simplified neuron models.
**Usage:** "The Hodgkin-Huxley model is stiff during the spike, use a smaller step there."
**Related:** ordinary differential equation, systems biology model (SBML), stiff solver (solve_ivp stiff method), numerical model
**Plain:** Equations that imitate how a nerve cell fires an electrical pulse.
**Simple:** A mousetrap does nothing until pushed past a point, then snaps all at once and needs resetting.

### ab initio method
**Meaning:** A calculation that starts from the laws of quantum mechanics and physical constants, without parameters fitted to experimental data. It still uses approximations, and it costs far more than empirical models.
**Usage:** "There are no force field parameters for this species, so run it ab initio."
**Related:** Hartree-Fock method, coupled cluster method, computational chemistry, approximation
**Plain:** Working things out from basic physics instead of from measured rules of thumb. The Latin words mean from the beginning.
**Simple:** Predicting a ball's flight from gravity and air drag rather than from records of past throws.

### trajectory file (MD trajectory)
**Meaning:** A file storing atom positions, and sometimes velocities and forces, at regular intervals of a molecular dynamics run. Analysis reads these frames, and saving too often fills disks quickly.
**Usage:** "Write the trajectory every 10 picoseconds, not every step."
**Related:** root mean square deviation (RMSD), radial distribution function, downsampling / decimation, restart files
**Plain:** A recording of where every atom was over time, like frames of a film.
**Simple:** A time-lapse camera takes a picture every so often, and you study the album later.

### NVE, NVT and NPT ensembles
**Meaning:** Settings for which quantities molecular dynamics holds constant: particle number with volume and energy, with volume and temperature, or with pressure and temperature. Thermostats and barostats enforce the latter two.
**Usage:** "Equilibrate in NVT, then NPT to get the density right."
**Related:** Langevin dynamics, trajectory file (MD trajectory), energy minimization (geometry relaxation), free energy calculation
**Plain:** Choices about the conditions of a virtual experiment, such as keeping temperature or pressure steady.
**Simple:** A sealed thermos, a jar sitting in a warm bath and a balloon in a warm bath each hold different things fixed.

### cutoff radius (cutoff distance)
**Meaning:** The distance beyond which short-range interactions between particles are ignored or smoothed to zero, saving most of the pair calculations. Long-range electrostatics need separate treatment, such as particle mesh Ewald.
**Usage:** "A cutoff that short changes the density, go up to the value the force field expects."
**Related:** trajectory file (MD trajectory), periodic boundary conditions, computational cost (time complexity), radial distribution function
**Plain:** A limit on how far apart two particles can be before the computer stops counting their pull on each other.
**Simple:** At a party you only chat with people within earshot and ignore those across the building.

### energy minimization (geometry relaxation)
**Meaning:** Adjusting atom positions to lower the potential energy until forces are nearly zero. It removes clashes before dynamics or finds a stable structure, but usually only the nearest minimum, not the lowest of all.
**Usage:** "Minimize the structure first, or overlapping atoms will blow up the run."
**Related:** gradient, computational chemistry, quasi-Newton methods, divergence (solver blow-up)
**Plain:** Letting the atoms settle into a comfortable arrangement where nothing pushes hard on anything else.
**Simple:** Shake a blanket you just threw on the bed until it lies in the nearest flat resting shape.

### protein folding prediction (AlphaFold)
**Meaning:** Predicting a protein's 3D structure from its amino acid sequence. AlphaFold and similar deep learning tools often reach high accuracy and report per-region confidence, but low-confidence and flexible regions need care.
**Usage:** "The AlphaFold model is confident in the core, don't trust the floppy tail."
**Related:** Protein Data Bank (PDB file), protein-ligand docking, sequence alignment, root mean square deviation (RMSD)
**Plain:** An AI estimates the shape a chain of protein building blocks will fold into, and says how sure it is.
**Simple:** Looking at an unfolded pattern of paper creases and predicting what origami shape it will make.

### protein-ligand docking
**Meaning:** Predicting how a small molecule sits in a protein's binding site by trying positions and shapes and scoring them. It is fast enough to screen large libraries, but the scores are rough estimates of binding strength.
**Usage:** "Docking gives us a shortlist, the lab assay decides what actually binds."
**Related:** free energy calculation, Protein Data Bank (PDB file), SMILES string, simulated annealing
**Plain:** A computer tries how a small molecule could fit into a pocket on a larger one.
**Simple:** Trying many keys in a lock and ranking which ones seem to fit best.

### molecular fingerprint
**Meaning:** A fixed-length bit or count vector encoding which substructures or atom neighborhoods a molecule contains. Comparing fingerprints, often with the Tanimoto coefficient, gives a fast similarity measure for searching and machine learning.
**Usage:** "Compute a molecular fingerprint for each compound and drop the near duplicates."
**Related:** SMILES string, RDKit, QSAR model, virtual screening
**Plain:** A string of yes or no marks summing up a molecule's features, so a computer can compare molecules quickly.
**Simple:** Comparing two flats by a checklist of balcony, lift and garden, without walking through either.

### RDKit
**Meaning:** An open-source cheminformatics toolkit, written in C++ with Python bindings, for reading molecules, computing fingerprints and descriptors, searching substructures and generating 3D conformers.
**Usage:** "Parse the SMILES with RDKit and skip any that fail to load."
**Related:** SMILES string, molecular fingerprint, QSAR model, Biopython and Bioconductor
**Plain:** A free code library that lets programs understand and work with chemical structures.
**Simple:** A workbench of ready tools for drawing, measuring and comparing molecules.

### virtual screening
**Meaning:** Ranking large libraries of compounds by computer to pick candidates for laboratory testing, using docking, similarity search or predictive models. It enriches the shortlist but produces false positives and misses.
**Usage:** "Virtual screening cut a million compounds to 200 that we can actually order."
**Related:** protein-ligand docking, molecular fingerprint, QSAR model, computational chemistry
**Plain:** Letting a computer sift through huge numbers of molecules to find the few worth testing as possible medicines.
**Simple:** Skimming thousands of job applications to invite a handful for interview.

### QSAR model
**Meaning:** A quantitative structure-activity relationship: a statistical or machine learning model predicting a molecule's activity or property from descriptors of its structure. It is reliable mainly for molecules similar to those it was trained on.
**Usage:** "That scaffold is outside the QSAR model's training range, treat the prediction with caution."
**Related:** molecular fingerprint, cross-validation, virtual screening, R-squared
**Plain:** A formula learned from tested molecules that guesses how an untested one will behave.
**Simple:** A seasoned grocer guesses how sweet a melon is from its color and weight.

### basis set
**Meaning:** The set of mathematical functions, such as Gaussians or plane waves, used to build electron orbitals in a quantum calculation. Larger sets are more accurate and considerably more expensive.
**Usage:** "Repeat it with a bigger basis set to see whether the energy difference holds."
**Related:** Hartree-Fock method, coupled cluster method, Gaussian and ORCA (quantum chemistry programs), VASP and Quantum ESPRESSO
**Plain:** The building blocks a program combines to describe where electrons are. More blocks give a better picture but take longer.
**Simple:** A sculpture made from toy bricks looks smoother with more shapes of brick to choose from.
