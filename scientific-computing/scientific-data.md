# Scientific Data

### HDF5 (Hierarchical Data Format 5)
**Meaning:** A portable binary format/library organising multidimensional datasets and attributes in a hierarchical file.
**Usage:** "Store every field as an HDF5 dataset with units attached as attributes."
**Related:** NetCDF, dataset, chunking, parallel I/O

### NetCDF (Network Common Data Form)
**Meaning:** A self-describing array format/API (classic, NetCDF-4/HDF5-based) standard in climate and geoscience.
**Usage:** "Write the model output as NetCDF-4 so standard tools read it directly."
**Related:** HDF5, CF conventions, dimensions/variables, scientific data formats

### Zarr (cloud-native array store)
**Meaning:** Chunked array storage using many small objects (files or object storage) for cloud-parallel access.
**Usage:** "Chunk the cube into Zarr so analysts stream slices without downloading terabytes."
**Related:** chunking, object storage, scientific data formats, data lakes

### scientific data format (self-describing format)
**Meaning:** Formats embedding schema, types, and metadata in the file so tools interpret arrays without sidecars.
**Usage:** "A self-describing scientific data format saved us from lost read-me files."
**Related:** HDF5, NetCDF, metadata standards, interoperability

### dataset (HDF5 dataset, array variable)
**Meaning:** A named multidimensional array of typed values stored in a scientific file.
**Usage:** " one dataset per physical field keeps the file navigable at scale"
**Related:** HDF5, NetCDF, chunking, dtype/endianess

### group / hierarchy (groups, packages)
**Meaning:** Container organisation within HDF5/related formats grouping datasets by simulation, time, or variable.
**Usage:** "Organise groups by run, then by time step inside each run group."
**Related:** HDF5, dataset, metadata, file organisation

### attributes (metadata attributes, units attribute)
**Meaning:** Named metadata attached to files, groups, or datasets, such as units, long_name, and _FillValue.
**Usage:** "Attach units as an attribute on every dataset, no exceptions."
**Related:** metadata standards, CF conventions, self-describing formats, provenance

### dimensions (NetCDF dimensions, coordinates)
**Meaning:** Named extents and coordinate variables (time, lat, lon, z) defining an array's axes.
**Usage:** "Coordinate variables with standard names make the file CF-compliant."
**Related:** NetCDF, CF conventions, coordinate systems, mesh topology

### chunking (HDF5 chunks, chunk shape)
**Meaning:** Storing datasets in rectangular blocks enabling partial I/O, compression, and parallel access tuning.
**Usage:** "Chunk by time slices so reading one timestep touches few chunks."
**Related:** HDF5, compression filters, parallel I/O, Zarr

### contiguous vs chunked storage
**Meaning:** Whole-dataset contiguous layout versus chunked layout trading raw speed against partial access/filter support.
**Usage:** "Chunked storage costs a little on full reads and wins everywhere else."
**Related:** chunking, compression, partial I/O, dataset

### compression filters (shuffle, gzip/zlib, SZ, ZFP in HDF5)
**Meaning:** Pipeline stages (shuffle byte-reordering, lossless or lossy codecs) applied per chunk on write.
**Usage:** "The shuffle filter plus gzip halved our field sizes for free."
**Related:** chunking, error-bounded compression, quantisation, I/O performance

### parallel HDF5 / MPI-IO (PHDF5)
**Meaning:** MPI-integrated HDF5 allowing coordinated multi-rank reads/writes of the same file.
**Usage:** "Parallel HDF5 let each rank write its subdomain chunk directly."
**Related:** MPI-IO, collective I/O, chunking, independent vs collective access

### collective vs independent I/O (MPI-IO modes)
**Meaning:** Coordinated buffered collective access aggregating ranks versus per-rank independent access.
**Usage:** "Collective I/O buffered the strided writes into full stripes."
**Related:** parallel I/O, MPI-IO, striping, aggregators

### hyperslab (subset selection, strided selection)
**Meaning:** Rectangular/strided subsets of datasets read/written in partial-I/O operations.
**Usage:** "Read a hyperslab for the boundary layer instead of the whole 3-D field."
**Related:** chunking, partial I/O, dataset selections, strided access

### VDS (virtual dataset, HDF5)
**Meaning:** Virtual datasets composing multiple source datasets/chunks into a single logical array view.
**Usage:** "A virtual dataset stitched 400 timestep files into one logical field."
**Related:** chunking, dataset, file federation, virtual layouts

### SWMR (single-writer multiple-readers HDF5)
**Meaning:** Concurrent read access while writing, enabling live visualisation and monitoring of runs.
**Usage:** "SWMR mode fed the live dashboard straight from the running file."
**Related:** HDF5, streaming output, in-situ visualisation, monitoring

### in-situ visualisation / in-transit analysis
**Meaning:** Analysing or rendering data during the simulation instead of storing everything then post-processing.
**Usage:** "In-situ visualisation culled terabytes down to the features that matter."
**Related:** Catalyst/VisIt concepts, data reduction, streaming, post-processing

### ADIOS (Adaptable I/O System concepts)
**Meaning:** Streaming/flexible I/O middleware moving simulation data to files or analysis endpoints efficiently.
**Usage:** "ADIOS streaming fed the in-situ analysis without touching disk."
**Related:** parallel I/O, streaming, in-situ analysis, staging

### staging (data staging in workflows)
**Meaning:** Dedicated staging nodes/services buffering data between simulation and analysis/storage.
**Usage:** "Staging nodes absorbed the output burst while compute continued."
**Related:** burst buffer, data staging, ADIOS, workflow engines

### CF conventions (Climate and Forecast metadata conventions)
**Meaning:** Conventions for units, standard names, coordinates, and missing values making geoscientific NetCDF interoperable.
**Usage:** "CF conventions compliance is checked in CI for every output file."
**Related:** NetCDF, metadata standards, standard names, units

### standard_name (CF standard name)
**Meaning:** Controlled-vocabulary variable names (e.g. `air_temperature`) with canonical definitions/units.
**Usage:** "Assign a CF standard_name so tools know exactly what the variable is."
**Related:** CF conventions, controlled vocabularies, metadata, semantics

### units (UDUNITS string, unit conventions)
**Meaning:** Machine-readable unit strings ("m s-1", "K") attached to variables for safe interpretation/conversion.
**Usage:** "Never store a bare number: units attribute or it didn't happen."
**Related:** attributes, CF conventions, metadata standards, conversions

### _FillValue / missing value concepts
**Meaning:** Sentinels marking absent data in arrays, distinct from physical values, with masking conventions.
**Usage:** "Land points carry _FillValue; downstream code must mask, not average, them."
**Related:** masking, CF conventions, sentinel values, NaN handling

### scale_factor / add_offset (packed data)
**Meaning:** NetCDF packing storing integers linearly scaled to physical floats, saving space with controlled precision loss.
**Usage:** "Packed shorts with scale_factor shrank the archive fourfold."
**Related:** compression, quantisation, NetCDF, precision trade-offs

### coordinate systems / grid mapping (CRS, projection metadata)
**Meaning:** Metadata describing map projections and earth/object coordinates (CF grid_mapping, CRS/WKT).
**Usage:** "Write the grid_mapping so GIS tools place every pixel correctly."
**Related:** CF conventions, geospatial metadata, NetCDF, regridding

### mesh topology / unstructured grid metadata (UGRID conventions)
**Meaning:** Metadata encoding nodes, faces, edges, and connectivity for unstructured meshes in NetCDF/HDF5.
**Usage:** "UGRID connectivity lets generic tools read our triangular ocean mesh."
**Related:** NetCDF, unstructured mesh, connectivity, CF conventions

### topology / connectivity (mesh connectivity arrays)
**Meaning:** Integer arrays listing which nodes form each element/cell of an unstructured mesh.
**Usage:** "Store connectivity once; every field references the same elements."
**Related:** mesh topology, unstructured grids, indices, HDF5 groups

### provenance (workflow/data provenance)
**Meaning:** Record of origins, inputs, parameters, code versions, and transformations producing a dataset.
**Usage:** "Provenance records let reviewers rebuild the figure a year later."
**Related:** workflow provenance, reproducibility artifacts, metadata standards, W3C PROV

### workflow provenance (pipeline provenance)
**Meaning:** Structured lineage of workflow steps, files, and executions, capturing which job made which output.
**Usage:** "Workflow provenance linked each plot back to its exact solver invocation."
**Related:** provenance, reproducibility, workflow engines, lineage graphs

### lineage (data lineage)
**Meaning:** The graph of derivations from raw inputs through processing steps to final products.
**Usage:** "Data lineage exposed the stale intermediate file behind the wrong plot."
**Related:** provenance, dependency graphs, reproducibility, tracking

### W3C PROV (provenance data model)
**Meaning:** A standard ontology/model for representing provenance entities, activities, and agents.
**Usage:** "Export provenance in W3C PROV so any tool can audit the chain."
**Related:** provenance, metadata standards, ontologies, lineage

### reproducibility artifacts (run bundles, research compendia)
**Meaning:** Packaged code, inputs, environments, and metadata sufficient to rerun a result.
**Usage:** "Deposit the reproducibility artifact (data, code, environment) with the paper."
**Related:** provenance, containers, version control, FAIR data

### FAIR data (findable, accessible, interoperable, reusable)
**Meaning:** Principles requiring data to carry persistent identifiers, open access, rich metadata, and standard vocabularies.
**Usage:** "FAIR data with a DOI and CF metadata made the archive actually reusable."
**Related:** metadata standards, DOIs, repositories, provenance

### DOI / persistent identifier (PID)
**Meaning:** Persistent identifiers (DOI, Handle) durably naming datasets/software versions for citation.
**Usage:** "Cite the dataset DOI, not a fragile URL path."
**Related:** FAIR data, repositories, citation, archival

### metadata standards (Dublin Core, DataCite, ISO 19115 concepts)
**Meaning:** Shared schemas for describing resources, authorship, licensing, and spatial/temporal extent.
**Usage:** "DataCite metadata filled automatically at deposit from the run record."
**Related:** CF conventions, FAIR data, provenance, catalogues

### controlled vocabulary / ontology (schema.org, QUDT concepts)
**Meaning:** Agreed term lists and ontologies (units, quantities, materials) preventing synonym chaos in metadata.
**Usage:** "Map free-text materials to the controlled vocabulary at ingest."
**Related:** standard_name, metadata standards, semantics, units

### schema validation (format/convention checkers)
**Meaning:** Automated checking that files conform to format/convention rules before acceptance.
**Usage:** "Schema validation in the ingest pipeline rejected files missing units."
**Related:** CF conventions, metadata standards, quality gates, CI checks

### data catalogue / archive (data repository)
**Meaning:** Searchable services indexing datasets with metadata, access control, and download/transfer endpoints.
**Usage:** "Register the run in the data catalogue the moment the job finishes."
**Related:** FAIR data, DOIs, metadata standards, repositories

### data pipeline (lab/observatory data pipeline)
**Meaning:** Automated stages ingesting raw measurements, calibrating, archiving, and publishing products.
**Usage:** "The data pipeline calibrates, flags, and archives each night's frames."
**Related:** workflow provenance, ingest, quality control, ETL concepts

### ingest (data ingest)
**Meaning:** Receiving, validating, registering, and integrating new data into managed storage.
**Usage:** "Ingest validates checksums and metadata before anything hits the archive."
**Related:** data pipeline, validation, checksums, catalogues

### quality control (QC flags, data quality assurance)
**Meaning:** Automated/manual checks flagging suspect measurements with per-value or per-record quality flags.
**Usage:** "QC flags mask the dropout intervals so averages stay honest."
**Related:** _FillValue, masking, validation, metadata

### calibration data / calibration metadata
**Meaning:** Reference measurements and coefficients converting raw instrument output to physical quantities.
**Usage:** "Version every calibration so old data can be reprocessed consistently."
**Related:** data pipeline, provenance, instrument metadata, reprocessing

### instrument metadata (measurement provenance)
**Meaning:** Device, settings, firmware, and environment records describing how measurements were taken.
**Usage:** "Instrument metadata explained the step change as a gain switch."
**Related:** provenance, calibration, metadata standards, lineage

### laboratory notebook (electronic lab notebook concepts)
**Meaning:** Timestamped, attributable records linking experiments, samples, devices, and files.
**Usage:** "The electronic lab notebook ties sample IDs to every exported file."
**Related:** provenance, metadata, sample tracking, reproducibility

### sample tracking / specimen identifiers
**Meaning:** Persistent IDs following physical samples through measurements and analyses.
**Usage:** "Sample tracking barcodes prevented the plate-map mix-up entirely."
**Related:** lab notebooks, provenance, identifiers, chain of custody

### chain of custody (sample/data custody)
**Meaning:** Auditable record of who held/manipulated a sample or dataset and when.
**Usage:** "Chain of custody documentation satisfied the accreditation audit."
**Related:** provenance, sample tracking, audit trails, compliance

### checksum / fixity (content hash, SHA-256)
**Meaning:** Cryptographic hashes verifying files are bit-identical through transfers and storage.
**Usage:** "Verify the SHA-256 fixity before trusting the migrated archive."
**Related:** ingest, integrity, manifests, reproducibility

### manifest (file manifest, BagIt concepts)
**Meaning:** A listing of files with sizes/checksums (e.g. BagIt bags) guaranteeing transfer completeness.
**Usage:** "Ship a manifest so the receiver can prove nothing was lost."
**Related:** checksum, BagIt, data transfer, archival packaging

### BagIt (file packaging format for transfer/archiving)
**Meaning:** A hierarchical file-packaging convention with manifests for complete, verifiable transfers.
**Usage:** "BagIt packages made the inter-archive transfers self-verifying."
**Related:** manifest, checksum, archival, transfer

### archival format / preservation metadata (OAIS concepts)
**Meaning:** Long-term preservation packaging and metadata per the OAIS reference model.
**Usage:** "Preservation metadata per OAIS keeps fifty-year-old runs readable."
**Related:** BagIt, FAIR data, repositories, format migration

### format migration (obsolescence management)
**Meaning:** Converting aging files to current formats before readers/software disappear.
**Usage:** "Format migration moved the 1990s binary dumps into HDF5."
**Related:** preservation, archival formats, readers, obsolescence

### binary dump / raw format (proprietary binary)
**Meaning:** Undocumented or minimally documented binary files requiring custom readers and high loss risk.
**Usage:** "The raw binary dump is why we mandate self-describing formats now."
**Related:** scientific data formats, readers, codebooks, provenance

### README / data dictionary (codebook)
**Meaning:** Human documentation defining variables, units, codes, and processing history for a dataset.
**Usage:** "A data dictionary decoded every flag before the external release."
**Related:** metadata standards, codebooks, documentation, provenance

### codebook (variable codebook, DDI concepts)
**Meaning:** Structured definitions of variables, value codes, and question/measure meanings for datasets.
**Usage:** "The codebook resolves code 97 as 'not applicable' everywhere."
**Related:** data dictionary, metadata standards, controlled vocabularies

### licence / rights metadata (data licence, CC-BY concepts)
**Meaning:** Legal terms governing reuse, recorded in dataset metadata for downstream compliance.
**Usage:** "Rights metadata says CC-BY, so the figures can be republished freely."
**Related:** FAIR data, repositories, metadata standards, attribution

### versioning (dataset/software versioning, semantic versions for data)
**Meaning:** Numbered releases of datasets/models with changelogs and backward-compatibility rules.
**Usage:** "Version the dataset and bump on any recalibration that shifts values."
**Related:** provenance, DOIs, releases, changelogs

### dataset edition / release (data release)
**Meaning:** A frozen, citable snapshot of a dataset at a point in its evolving curation.
**Usage:** "Cite data release 3; release 4 quietly fixed the station offsets."
**Related:** versioning, DOIs, archival, reproducibility

### reprocessing (reprocessing campaign)
**Meaning:** Re-running pipelines over archived raw data with improved calibrations/algorithms.
**Usage:** "A reprocessing campaign lifted all years to the newest calibration."
**Related:** calibration, provenance, pipelines, versioning

### derived data products (level-1/2/3 data products)
**Meaning:** Processed tiers from raw telemetry (L0) through calibrated to analysed/gridded products (L1-L4).
**Usage:** "Publish level-2 products; the raw level-0 stays in the vault."
**Related:** data pipeline, processing levels, provenance, archives

### raw vs processed data (raw data retention)
**Meaning:** Unmodified measurements versus cleaned/derived forms, retention and recomputation policies differing.
**Usage:** "Never overwrite raw data: every cleaning step must be re-runnable."
**Related:** reprocessing, provenance, pipelines, immutability

### immutable data / write-once archive concepts
**Meaning:** Storage guarantees preventing alteration of archived objects, supporting audits/reproducibility.
**Usage:** "Immutable object locks made the regulated archive tamper-evident."
**Related:** checksum, archival, compliance, versioning

### data transfer (managed file transfer, Globus concepts)
**Meaning:** Reliable, resumable bulk movement between systems with verification and scheduling.
**Usage:** "Managed transfer resumed the 40 TB move after the network blip."
**Related:** DTN, checksum, manifest, staging

### data lifecycle management (retention policies, tiering)
**Meaning:** Policies moving data through hot/warm/cold tiers and eventual deletion by value/policy.
**Usage:** "Lifecycle rules tiered last year's ensembles to tape automatically."
**Related:** storage tiering, tape archives, retention, costs

### storage tiering (hot/warm/cold storage)
**Meaning:** Placing data on media matched to access frequency and latency needs.
**Usage:** "Storage tiering put active runs on NVMe and archives on tape."
**Related:** data lifecycle, tape, burst buffer, costs

### tape archive (enterprise tape, LTFS concepts)
**Meaning:** Removable-media mass archives offering cheap cold capacity with mount latency.
**Usage:** "Tape archive recalls take hours: request early, not at deadline."
**Related:** storage tiering, cold storage, lifecycle, retrieval

### object storage (S3-style stores for science data)
**Meaning:** Flat key-object storage accessed by HTTP APIs, underlying cloud data lakes and Zarr stores.
**Usage:** "Object storage hosts the public Zarr cube behind signed URLs."
**Related:** Zarr, data lakes, cloud storage, HTTP range reads

### data lake (lakehouse concepts for scientific data)
**Meaning:** Central object/file repositories holding raw and processed data with catalogued access.
**Usage:** "The data lake unified satellite, lab, and simulation holdings."
**Related:** object storage, catalogues, pipelines, FAIR data

### streaming data / event streams (telemetry streams)
**Meaning:** Continuous measurement feeds processed in near-real time rather than batch files.
**Usage:** "Streaming telemetry triggers the anomaly detector within a second."
**Related:** data pipelines, real-time analysis, message queues, IoT

### time-series database concepts (for instrument/lab streams)
**Meaning:** Stores optimised for timestamped measurements with downsampling and retention policies.
**Usage:** "A time-series store downsampled the 1 Hz lab stream to nightly means."
**Related:** streaming data, downsampling, pipelines, retention

### downsampling / decimation (data reduction by sampling)
**Meaning:** Reducing temporal/spatial resolution by averaging/selecting to manageable rates.
**Usage:** "Downsample by block means, not picking, to keep the integrals right."
**Related:** data reduction, aggregation, time-series stores, derived products

### data reduction (in-situ/online reduction)
**Meaning:** Discarding or compressing data at capture so storage/transfer remain feasible.
**Usage:** "Online data reduction kept only exceedance windows from the 24/7 stream."
**Related:** in-situ analysis, compression, triggering, pipelines

### triggering (event selection, trigger systems)
**Meaning:** Real-time criteria selecting rare interesting events for full recording from vast streams.
**Usage:** "The trigger kept one candidate in ten thousand: storage survived."
**Related:** data reduction, streaming, detectors, selection efficiency

### event data model (event records, run/event structure)
**Meaning:** Per-event records (timestamp, channels, computed features) as the unit of experimental data.
**Usage:** "Store the event data model once; all analyses consume the same records."
**Related:** streaming, derived products, schemas, pipelines

### run number / experiment run (run log)
**Meaning:** Identifiers and logs bookending acquisition periods with configuration snapshots.
**Usage:** "The run log ties the data files to the exact detector configuration."
**Related:** provenance, sample tracking, calibration, lineage

### configuration snapshot (acquisition config record)
**Meaning:** Frozen settings (hardware, software, parameters) under which data were acquired.
**Usage:** "A configuration snapshot per run enables honest reprocessing later."
**Related:** provenance, reproducibility artifacts, run numbers, metadata

### environment capture (software environment record)
**Meaning:** Recording versions, dependencies, and settings needed to reproduce an analysis/software run.
**Usage:** "Environment capture via lockfiles made the rerun bit-identical."
**Related:** reproducibility artifacts, containers, provenance, versioning

### container image (reproducibility container, Apptainer/Singularity concepts)
**Meaning:** Immutable filesystem images bundling code/dependencies for portable reruns on clusters/cloud.
**Usage:** "The container image reran the 2019 analysis unchanged on today's cluster."
**Related:** environment capture, reproducibility, HPC containers, deployment

### workflow engine (pipeline runner concepts)
**Meaning:** Systems executing multi-step workflows with dependency tracking, retries, and provenance capture.
**Usage:** "A workflow engine recorded every step's inputs for the audit trail."
**Related:** workflow provenance, DAG scheduling, pipelines, reproducibility

### DAG (directed acyclic graph of tasks)
**Meaning:** Task-dependency graphs structuring workflows/pipelines without cycles.
**Usage:** "Express the campaign as a DAG so independent branches run in parallel."
**Related:** workflow engines, dependency graphs, lineage, scheduling

### task graph / job graph (execution graph)
**Meaning:** Runtime/workflow graphs of tasks and their dependencies used for scheduling and provenance.
**Usage:** "The execution graph showed which tasks actually ran on the cluster."
**Related:** DAG, workflow provenance, schedulers, lineage

### Snakemake / Nextflow concepts (declarative pipeline languages)
**Meaning:** Domain languages defining file-driven or channel-driven workflows executed reproducibly anywhere.
**Usage:** "Rewrite the pipeline in Snakemake; rules replaced shell glue."
**Related:** workflow engines, DAG, reproducibility, pipelines

### Common Workflow Language (CWL concepts)
**Meaning:** A declarative standard describing command-line tool workflows portably across runners.
**Usage:** "CWL descriptions let the same pipeline run on cluster or cloud."
**Related:** workflow engines, standards, portability, provenance

### workflow run record (execution record, run provenance)
**Meaning:** Complete log of a workflow execution: inputs, outputs, times, versions, exit statuses.
**Usage:** "The run record proved exactly which data the thesis figures came from."
**Related:** provenance, lineage, workflow engines, auditing

### experiment tracking (ML/simulation run tracking concepts)
**Meaning:** Systems logging parameters, metrics, artifacts, and code versions per experiment run.
**Usage:** "Experiment tracking linked every loss curve to its exact config."
**Related:** provenance, metadata, versioning, run records

### artefacts / outputs registry (result store)
**Meaning:** Indexed stores of output files/models/figures tied to the runs that produced them.
**Usage:** "The artifacts registry made last year's checkpoint findable in seconds."
**Related:** catalogues, provenance, versioning, storage tiers

### FAIR workflow (workflow FAIRness, WorkflowHub concepts)
**Meaning:** Applying FAIR principles (PIDs, licences, metadata) to workflows themselves, not just data.
**Usage:** "Register the workflow with a DOI so citable methods outlive the project."
**Related:** FAIR data, workflow engines, DOIs, provenance

### research compendium (reproducible research bundle)
**Meaning:** A self-contained bundle of manuscript, code, data, and environment reproducing published results.
**Usage:** "Ship the research compendium; reviewers reran the headline figure from it."
**Related:** reproducibility artifacts, containers, provenance, FAIR

### Binder-ready / executable paper concepts
**Meaning:** Environments launching interactive notebooks/code in the browser from a repository snapshot.
**Usage:** "An executable paper let readers rerun the analysis notebook interactively."
**Related:** containers, reproducibility, notebooks, open science

### notebook provenance (Jupyter notebook reproducibility problems)
**Meaning:** Risks that out-of-order cell execution and hidden state make notebooks irreproducible.
**Usage:** "Notebook provenance failed review until we restarted-and-ran-all in CI."
**Related:** reproducibility, workflow engines, scripts, literate programming

### literate programming (executable documents)
**Meaning:** Documents interleaving narrative, code, and outputs so methods are readable and runnable.
**Usage:** "Literate programming kept the derivation beside the code that implements it."
**Related:** notebooks, reproducible research, documentation, provenance

### data validation (schema/range/plausibility checks)
**Meaning:** Checks that values satisfy types, ranges, units, and physical plausibility before use.
**Usage:** "Data validation rejects pressures outside the sensor's physical range."
**Related:** schema validation, QC flags, ingest, quality gates

### sanity checks (plausibility checks)
**Meaning:** Quick order-of-magnitude and invariant checks catching gross errors early.
**Usage:** "A sanity check on total mass caught the duplicated timestep instantly."
**Related:** validation, QC, invariants, conservation checks

### conservation checks (integral invariant checks)
**Meaning:** Verifying conserved quantities (mass/energy/charge) in datasets/simulation outputs within tolerance.
**Usage:** "Conservation checks flagged the leaky boundary flux before publication."
**Related:** sanity checks, discretisation conservation, validation, QC

### checksum mismatch / corruption detection
**Meaning:** Detecting bit rot or transfer damage by comparing stored versus computed hashes.
**Usage:** "A checksum mismatch quarantined the corrupted replica automatically."
**Related:** fixity, manifests, ingest, archival integrity

### bit rot (silent data corruption)
**Meaning:** Gradual undetected decay of stored bits/media over time.
**Usage:** "Scheduled fixity audits caught bit rot before the sole copy died."
**Related:** checksum, archival, scrubbing, redundancy

### scrubbing (storage scrubbing, fixity audits)
**Meaning:** Periodic read-and-verify passes over stored data comparing checksums/replicas.
**Usage:** "Monthly scrubbing repairs silent corruption from parity copies."
**Related:** bit rot, fixity, redundancy, archival

### replication factor (data replication, erasure coding concepts)
**Meaning:** Copies/coding fragments per object trading storage overhead against durability/availability.
**Usage:** "Erasure coding at 1.4× overhead replaced triple replication."
**Related:** redundancy, durability, object storage, archival

### durability vs availability (storage guarantees)
**Meaning:** Durability is surviving loss; availability is being served despite failures: designed separately.
**Usage:** "Eleven-nines durability still needs availability engineering during maintenance."
**Related:** replication, storage tiers, archives, SLO concepts

### retention schedule (data retention policy)
**Meaning:** Rules fixing how long each data class is kept, where, before deletion/archival review.
**Usage:** "The retention schedule purges raw streams after derived products verify."
**Related:** lifecycle management, compliance, storage tiers, deletion

### deletion / tombstoning (data disposal records)
**Meaning:** Controlled removal with audit records showing what/when/why data were destroyed.
**Usage:** "Tombstone records proved the personal data deletion to the auditor."
**Related:** retention, compliance, provenance, lifecycle

### regridding / remapping (grid-to-grid transfer)
**Meaning:** Interpolating/conservatively remapping fields between different meshes/grids (e.g. climate couplers).
**Usage:** "Conservative regridding preserved global integrals across the mesh change."
**Related:** mesh topology, interpolation, couplers, conservation

### conservative remapping (flux-form remapping)
**Meaning:** Remapping preserving integral quantities exactly by construction.
**Usage:** "Conservative remapping kept total rainfall identical between grids."
**Related:** regridding, conservation, interpolation, weights matrices

### remapping weights (sparse transfer weights)
**Meaning:** Sparse matrices encoding interpolation/remapping between source and target meshes.
**Usage:** "Precompute remapping weights once; apply them to every field cheaply."
**Related:** conservative remapping, sparse matrices, couplers, grids

### grid generation files / mesh files (mesh I/O formats)
**Meaning:** Files encoding nodes/elements/boundary sets consumed by solvers and post-processors.
**Usage:** "Version the mesh files; results are meaningless without the exact mesh."
**Related:** mesh topology, provenance, formats, CFD inputs

### restart files (simulation restart/checkpoint files)
**Meaning:** Solver state files enabling exact continuation of interrupted/extension runs.
**Usage:** "Restart files resume from the last step bit-for-bit."
**Related:** checkpointing, HDF5, provenance, fault tolerance

### checkpoint format (structured checkpointing)
**Meaning:** Checkpoint contents/layouts (fields, solver state, metadata) designed for reliable restart.
**Usage:** "A structured checkpoint format let any build resume the run."
**Related:** restart files, HDF5, versioning, compatibility

### input deck / case files (solver input specification)
**Meaning:** Text/structured input files specifying geometry, physics, numerics, and I/O for a run.
**Usage:** "Keep the input deck under version control; it is half the method."
**Related:** provenance, reproducibility, configuration snapshots, case setup

### case setup / run configuration (simulation setup record)
**Meaning:** Complete parameterisation of a simulation case beyond the raw input deck, including environment.
**Usage:** "Archive the full case setup, not just the deck the solver happened to read."
**Related:** input deck, provenance, reproducibility artifacts

### gold file / golden output (regression expected outputs)
**Meaning:** Trusted reference outputs against which regression tests compare new runs within tolerances.
**Usage:** "The gold file comparison caught the sign flip in the flux routine."
**Related:** regression testing, validation, benchmarks, tolerances

### regression testing for simulations (numerical regression tests)
**Meaning:** Automated reruns comparing physics-code outputs to references, handling floating-point drift tolerances.
**Usage:** "Numerical regression tests run nightly on the short benchmark suite."
**Related:** gold files, verification, CI, tolerances

### tolerance-based comparison (fuzzy comparison, allclose)
**Meaning:** Comparing floating-point outputs with absolute/relative tolerances rather than bit equality.
**Usage:** "Tolerance-based comparison passes cosmetically different but physically identical runs."
**Related:** regression testing, gold files, round-off, verification

### bitwise reproducibility (bit-for-bit reproducibility)
**Meaning:** Reruns producing identical bits, requiring deterministic reductions/orderings and pinned environments.
**Usage:** "Bitwise reproducibility broke when parallel reductions reordered sums."
**Related:** environment capture, containers, deterministic algorithms, floating-point

### deterministic reduction (reproducible parallel reduction)
**Meaning:** Fixed-order/tree reductions guaranteeing run-independent sums across thread/process counts.
**Usage:** "Deterministic reduction made the checksum identical at any rank count."
**Related:** pairwise summation, compensated summation, OpenMP/MPI reductions, reproducibility

### non-deterministic algorithms (order-dependent parallelism)
**Meaning:** Parallel algorithms whose floating-point results vary with scheduling/partitioning.
**Usage:** "Non-deterministic reductions are fine if validation uses tolerances, not hashes."
**Related:** deterministic reduction, bitwise reproducibility, race conditions, tolerances

### seeds (random seeds, RNG state)
**Meaning:** Recorded initial states of random number generators making stochastic runs reproducible.
**Usage:** "Log the seed per ensemble member; unlogged seeds are unrepeatable science."
**Related:** reproducibility, Monte Carlo, RNG streams, provenance

### RNG streams (parallel random number streams)
**Meaning:** Independent reproducible random sequences per worker/member ensuring statistical independence.
**Usage:** "Assign disjoint RNG streams per rank so runs don't correlate."
**Related:** seeds, Monte Carlo simulation, parallel RNG, reproducibility

### ensemble metadata (member descriptors)
**Meaning:** Per-member parameters, seeds, and configuration records describing ensemble composition.
**Usage:** "Ensemble metadata table lets us subset members by scheme choice later."
**Related:** ensemble runs, provenance, parameter sweeps, catalogues

### simulation database (run database concepts)
**Meaning:** Queryable stores indexing runs, parameters, and results across campaigns.
**Usage:** "The simulation database answered 'which runs used mesh B?' instantly."
**Related:** catalogues, provenance, run records, artefacts registries

### results database / queryable outputs
**Meaning:** Structured extraction of quantities of interest per run enabling campaign-wide analysis.
**Usage:** "Query the results database rather than grepping a thousand log files."
**Related:** simulation database, post-processing, quantities of interest, pipelines

### quantity of interest (QoI)
**Meaning:** The specific output a study exists to predict (lift, peak stress, failure probability).
**Usage:** "Convergence is judged on the QoI, not on every field variable."
**Related:** verification, UQ, convergence studies, validation metrics

### post-processing pipeline (analysis pipeline)
**Meaning:** Scripted stages turning raw fields into figures, tables, and derived quantities.
**Usage:** "The post-processing pipeline regenerates every figure from raw fields."
**Related:** pipelines, provenance, derived products, reproducibility

### visualisation pipeline (rendering pipeline)
**Meaning:** Structured stages from fields through filters/rendering to images/animations for inspection.
**Usage:** "The visualisation pipeline renders slices on ingest for quick QC."
**Related:** in-situ visualisation, post-processing, HDF5, derived products

### data sharing / open data release concepts
**Meaning:** Publishing datasets with licences, DOIs, and documentation for reuse beyond the project.
**Usage:** "Open data release after embargo satisfied the funder's mandate."
**Related:** FAIR data, repositories, licences, DOIs

### embargo period (data embargo)
**Meaning:** Interval before public release during which producers retain exclusive access.
**Usage:** "Embargo lifts automatically two years after acquisition per policy."
**Related:** data sharing, repositories, policies, releases

### access control (data access permissions, ACLs)
**Meaning:** Rules governing who may read/write datasets, balancing openness with privacy/security.
**Usage:** "Access control groups separate unpublished patient-derived data."
**Related:** repositories, compliance, sharing, security

### de-identification / anonymisation (privacy-preserving data release)
**Meaning:** Removing/replacing identifying information before sharing human data.
**Usage:** "De-identification checks precede any external data release."
**Related:** access control, compliance, metadata, sharing

### synthetic data (simulated/fake datasets)
**Meaning:** Artificial datasets mimicking real distributions for development/sharing without disclosure risk.
**Usage:** "Synthetic data let external teams develop against our schema safely."
**Related:** data sharing, privacy, test data, surrogates

### data citation (dataset citation practice)
**Meaning:** Formal referencing of datasets versions by PID/author/title/publisher/year norms.
**Usage:** "Data citation counts as a publication output in our reviews."
**Related:** DOIs, FAIR data, provenance, credit

### credit / attribution metadata (creator/contributor roles)
**Meaning:** Structured contributor roles (CRediT) and creators recorded for datasets/software.
**Usage:** "Attribution metadata lists the technician who collected the irreplaceable samples."
**Related:** metadata standards, citations, licences, provenance
