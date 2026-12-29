# Scientific Data

### HDF5 (Hierarchical Data Format 5)
**Meaning:** A portable binary format/library organising multidimensional datasets and attributes in a hierarchical file.
**Usage:** "Store every field as an HDF5 dataset with units attached as attributes."
**Related:** NetCDF, dataset, chunking, parallel I/O
**Plain:** A file format and code library for storing big grids of numbers. Data sits in a folder-like tree inside one file, with labels attached, and works on any computer.
**Simple:** One binder holds tabbed sections, each with tables of measurements and a sticky note saying what the numbers mean.

### NetCDF (Network Common Data Form)
**Meaning:** A self-describing array format/API (classic, NetCDF-4/HDF5-based) standard in climate and geoscience.
**Usage:** "Write the model output as NetCDF-4 so standard tools read it directly."
**Related:** HDF5, CF conventions, dimensions/variables, scientific data formats
**Plain:** A file format and code library for storing grids of numbers together with descriptions of what they are. It is standard in climate and earth science; newer versions build on another format, HDF5.
**Simple:** A weather map file comes with its own legend, so any viewer knows each number is a temperature at a certain place.

### Zarr (cloud-native array store)
**Meaning:** Chunked array storage using many small objects (files or object storage) for cloud-parallel access.
**Usage:** "Chunk the cube into Zarr so analysts stream slices without downloading terabytes."
**Related:** chunking, object storage, scientific data formats, data lakes
**Plain:** A way to store large grids of numbers as many small pieces, each saved as its own file or cloud object. Many computers can read different pieces at once over the internet.
**Simple:** A giant jigsaw puzzle stored in numbered bags, so you grab only the bags for the corner you want to see.

### scientific data format (self-describing format)
**Meaning:** Formats embedding schema, types, and metadata in the file so tools interpret arrays without sidecars.
**Usage:** "A self-describing scientific data format saved us from lost read-me files."
**Related:** HDF5, NetCDF, metadata standards, interoperability
**Plain:** File formats that store, inside the file itself, what each piece of data is, its type and extra descriptions. Tools can make sense of the numbers without a separate notes file.
**Simple:** A jar labeled with its contents, ingredients and date, so nobody needs a separate list to know what's inside.

### dataset (HDF5 dataset, array variable)
**Meaning:** A named multidimensional array of typed values stored in a scientific file.
**Usage:** " one dataset per physical field keeps the file navigable at scale"
**Related:** HDF5, NetCDF, chunking, dtype/endianess
**Plain:** A named grid of values, all of one type and possibly with many dimensions, stored inside a scientific data file.
**Simple:** A spreadsheet tab called "rainfall" holding a grid of numbers, one cell per day and city.

### group / hierarchy (groups, packages)
**Meaning:** Container organisation within HDF5/related formats grouping datasets by simulation, time, or variable.
**Usage:** "Organise groups by run, then by time step inside each run group."
**Related:** HDF5, dataset, metadata, file organisation
**Plain:** Folder-like containers inside a scientific file that bundle related datasets together, for example by simulation run, time step or measured quantity.
**Simple:** A photo album with a section per vacation, and inside each section, a page for every day.

### attributes (metadata attributes, units attribute)
**Meaning:** Named metadata attached to files, groups, or datasets, such as units, long_name, and _FillValue.
**Usage:** "Attach units as an attribute on every dataset, no exceptions."
**Related:** metadata standards, CF conventions, self-describing formats, provenance
**Plain:** Small named notes attached to a file, a group or a dataset, such as its units, a full descriptive name, or the value used to mark missing entries.
**Simple:** A sticky note on a chart says the heights are in centimeters and a dash means nobody measured.

### dimensions (NetCDF dimensions, coordinates)
**Meaning:** Named extents and coordinate variables (time, lat, lon, z) defining an array's axes.
**Usage:** "Coordinate variables with standard names make the file CF-compliant."
**Related:** NetCDF, CF conventions, coordinate systems, mesh topology
**Plain:** Named axes of a data grid, such as time, latitude, longitude and height, with their own value lists (coordinates) saying where each row or column sits.
**Simple:** A cinema seating chart labels rows with letters and seats with numbers, so every ticket points to one exact spot.

### chunking (HDF5 chunks, chunk shape)
**Meaning:** Storing datasets in rectangular blocks enabling partial I/O, compression, and parallel access tuning.
**Usage:** "Chunk by time slices so reading one timestep touches few chunks."
**Related:** HDF5, compression filters, parallel I/O, Zarr
**Plain:** A dataset is stored as many rectangular blocks instead of one long piece. Programs can read just the blocks they need, shrink each block separately, and tune parallel access.
**Simple:** A chocolate bar scored into squares lets you snap off just the piece you want without unwrapping it all.

### contiguous vs chunked storage
**Meaning:** Whole-dataset contiguous layout versus chunked layout trading raw speed against partial access/filter support.
**Usage:** "Chunked storage costs a little on full reads and wins everywhere else."
**Related:** chunking, compression, partial I/O, dataset
**Plain:** Data can be stored as one unbroken stretch, which is fastest for reading everything, or in blocks, which allow reading parts and adding compression or other processing steps.
**Simple:** A paper scroll reads fastest start to finish, but a book with pages lets you jump straight to chapter five.

### compression filters (shuffle, gzip/zlib, SZ, ZFP in HDF5)
**Meaning:** Pipeline stages (shuffle byte-reordering, lossless or lossy codecs) applied per chunk on write.
**Usage:** "The shuffle filter plus gzip halved our field sizes for free."
**Related:** chunking, error-bounded compression, quantisation, I/O performance
**Plain:** Processing steps applied to each block of data as it is written. One reorders bytes so similar ones line up; others shrink the data, either exactly or with a slight, accepted loss of precision.
**Simple:** Before packing, you sort socks by color, then roll them tight, so the suitcase fits far more.

### parallel HDF5 / MPI-IO (PHDF5)
**Meaning:** MPI-integrated HDF5 allowing coordinated multi-rank reads/writes of the same file.
**Usage:** "Parallel HDF5 let each rank write its subdomain chunk directly."
**Related:** MPI-IO, collective I/O, chunking, independent vs collective access
**Plain:** A version of the HDF5 file library built to work with MPI (a way for many processes to cooperate), so many processes can read and write one shared file together.
**Simple:** Ten students edit one shared document at once, each typing only in their own section, without overwriting each other.

### collective vs independent I/O (MPI-IO modes)
**Meaning:** Coordinated buffered collective access aggregating ranks versus per-rank independent access.
**Usage:** "Collective I/O buffered the strided writes into full stripes."
**Related:** parallel I/O, MPI-IO, striping, aggregators
**Plain:** In collective mode, processes coordinate and their requests are gathered and buffered into larger combined reads or writes. In independent mode, each process accesses the file on its own.
**Simple:** Neighbors pool their letters into one trip to the post office, instead of everyone driving there separately.

### hyperslab (subset selection, strided selection)
**Meaning:** Rectangular/strided subsets of datasets read/written in partial-I/O operations.
**Usage:** "Read a hyperslab for the boundary layer instead of the whole 3-D field."
**Related:** chunking, partial I/O, dataset selections, strided access
**Plain:** A rectangular piece of a dataset, possibly taking only every second or third item, that is read or written on its own instead of the whole thing.
**Simple:** From a giant egg carton, you lift out just one rectangle of eggs, or every other egg in a row.

### VDS (virtual dataset, HDF5)
**Meaning:** Virtual datasets composing multiple source datasets/chunks into a single logical array view.
**Usage:** "A virtual dataset stitched 400 timestep files into one logical field."
**Related:** chunking, dataset, file federation, virtual layouts
**Plain:** A virtual dataset combines pieces from several source datasets or files into what looks like one single grid of values.
**Simple:** A playlist joins songs from many albums so they play like one album, though each song stays where it was.

### SWMR (single-writer multiple-readers HDF5)
**Meaning:** Concurrent read access while writing, enabling live visualisation and monitoring of runs.
**Usage:** "SWMR mode fed the live dashboard straight from the running file."
**Related:** HDF5, streaming output, in-situ visualisation, monitoring
**Plain:** One program keeps writing to a file while other programs read it at the same time. This allows watching and charting a simulation's results live while it runs.
**Simple:** A scorekeeper updates the scoreboard during the game while everyone in the stands reads the latest score.

### in-situ visualisation / in-transit analysis
**Meaning:** Analysing or rendering data during the simulation instead of storing everything then post-processing.
**Usage:** "In-situ visualisation culled terabytes down to the features that matter."
**Related:** Catalyst/VisIt concepts, data reduction, streaming, post-processing
**Plain:** Data is analysed or turned into pictures while the simulation is still running, instead of saving everything first and processing it afterward.
**Simple:** A sports camera picks out highlight clips during the match, instead of recording the whole game to sort through later.

### ADIOS (Adaptable I/O System concepts)
**Meaning:** Streaming/flexible I/O middleware moving simulation data to files or analysis endpoints efficiently.
**Usage:** "ADIOS streaming fed the in-situ analysis without touching disk."
**Related:** parallel I/O, streaming, in-situ analysis, staging
**Plain:** Middle-layer software that moves data out of a running simulation, either into files or straight to analysis programs, choosing an efficient route.
**Simple:** A delivery service picks up packages from a factory and drops them at a warehouse or directly at the customer's door.

### staging (data staging in workflows)
**Meaning:** Dedicated staging nodes/services buffering data between simulation and analysis/storage.
**Usage:** "Staging nodes absorbed the output burst while compute continued."
**Related:** burst buffer, data staging, ADIOS, workflow engines
**Plain:** Dedicated machines or services act as a holding area, buffering data on its way from a simulation to analysis or long-term storage.
**Simple:** A loading dock holds boxes from the factory until trucks arrive, so the assembly line never waits for a truck.

### CF conventions (Climate and Forecast metadata conventions)
**Meaning:** Conventions for units, standard names, coordinates, and missing values making geoscientific NetCDF interoperable.
**Usage:** "CF conventions compliance is checked in CI for every output file."
**Related:** NetCDF, metadata standards, standard names, units
**Plain:** Shared rules for how climate and weather files label units, standard variable names, map positions and missing values, so files from different groups work with the same tools.
**Simple:** Every country's weather office labels temperature the same way, so one app reads all their files without guessing.

### standard_name (CF standard name)
**Meaning:** Controlled-vocabulary variable names (e.g. `air_temperature`) with canonical definitions/units.
**Usage:** "Assign a CF standard_name so tools know exactly what the variable is."
**Related:** CF conventions, controlled vocabularies, metadata, semantics
**Plain:** A variable label picked from an agreed official list, like air_temperature, where each name has a fixed meaning and expected units.
**Simple:** Instead of "temp", "T" or "heat", every recipe card must write "oven temperature" from the shared word list.

### units (UDUNITS string, unit conventions)
**Meaning:** Machine-readable unit strings ("m s-1", "K") attached to variables for safe interpretation/conversion.
**Usage:** "Never store a bare number: units attribute or it didn't happen."
**Related:** attributes, CF conventions, metadata standards, conversions
**Plain:** Short text labels like "m s-1" (meters per second) attached to a variable in a form computers can read, so the numbers are understood and converted correctly.
**Simple:** A recipe says "2 cups" instead of just "2", so nobody adds two spoons by mistake.

### _FillValue / missing value concepts
**Meaning:** Sentinels marking absent data in arrays, distinct from physical values, with masking conventions.
**Usage:** "Land points carry _FillValue; downstream code must mask, not average, them."
**Related:** masking, CF conventions, sentinel values, NaN handling
**Plain:** A special placeholder value marking spots in a grid where no data exists. It is kept distinct from real measurements, and programs are expected to hide it rather than use it.
**Simple:** On a test score sheet, "absent" goes in the box, so the class average skips that student instead of counting a zero.

### scale_factor / add_offset (packed data)
**Meaning:** NetCDF packing storing integers linearly scaled to physical floats, saving space with controlled precision loss.
**Usage:** "Packed shorts with scale_factor shrank the archive fourfold."
**Related:** compression, quantisation, NetCDF, precision trade-offs
**Plain:** Real numbers are stored as small whole numbers to save space. A multiplier and an added amount stored with them turn each back into the real value, losing a little, controlled precision.
**Simple:** Prices are written as whole cents, 1999, and a note says divide by 100 to get 19.99 dollars.

### coordinate systems / grid mapping (CRS, projection metadata)
**Meaning:** Metadata describing map projections and earth/object coordinates (CF grid_mapping, CRS/WKT).
**Usage:** "Write the grid_mapping so GIS tools place every pixel correctly."
**Related:** CF conventions, geospatial metadata, NetCDF, regridding
**Plain:** Notes stored with the data that say which map projection (way of drawing round Earth flat) and position system it uses, so each value can be placed correctly on Earth or an object.
**Simple:** A treasure map notes "north is up, one square equals one mile," so anyone can find the real spot.

### mesh topology / unstructured grid metadata (UGRID conventions)
**Meaning:** Metadata encoding nodes, faces, edges, and connectivity for unstructured meshes in NetCDF/HDF5.
**Usage:** "UGRID connectivity lets generic tools read our triangular ocean mesh."
**Related:** NetCDF, unstructured mesh, connectivity, CF conventions
**Plain:** Standard descriptions stored in a file that list a mesh's points, edges and faces and how they connect, for meshes made of irregular shapes like triangles.
**Simple:** A connect-the-dots sheet lists every dot and which dots join into each triangle, so anyone can redraw the picture.

### topology / connectivity (mesh connectivity arrays)
**Meaning:** Integer arrays listing which nodes form each element/cell of an unstructured mesh.
**Usage:** "Store connectivity once; every field references the same elements."
**Related:** mesh topology, unstructured grids, indices, HDF5 groups
**Plain:** Lists of whole numbers saying which corner points make up each cell of an irregular mesh, such as the three points of each triangle.
**Simple:** A beading pattern says triangle one uses beads 3, 7 and 9, and triangle two uses beads 7, 9 and 12.

### provenance (workflow/data provenance)
**Meaning:** Record of origins, inputs, parameters, code versions, and transformations producing a dataset.
**Usage:** "Provenance records let reviewers rebuild the figure a year later."
**Related:** workflow provenance, reproducibility artifacts, metadata standards, W3C PROV
**Plain:** A record of where a dataset came from: its inputs, settings, code versions and every change made to produce it.
**Simple:** A cake's recipe card notes the flour brand, oven setting and every step, so anyone can bake the same cake again.

### workflow provenance (pipeline provenance)
**Meaning:** Structured lineage of workflow steps, files, and executions, capturing which job made which output.
**Usage:** "Workflow provenance linked each plot back to its exact solver invocation."
**Related:** provenance, reproducibility, workflow engines, lineage graphs
**Plain:** A structured record of every step, file and run in a workflow, showing exactly which job produced which output.
**Simple:** Each photo in an album has a label: which camera, which day, and which edit made it look that way.

### lineage (data lineage)
**Meaning:** The graph of derivations from raw inputs through processing steps to final products.
**Usage:** "Data lineage exposed the stale intermediate file behind the wrong plot."
**Related:** provenance, dependency graphs, reproducibility, tracking
**Plain:** The full map of how final results were made, tracing back from them through each processing step to the original raw inputs.
**Simple:** A family tree for a pie: crust from this flour, filling from those apples, picked from that tree.

### W3C PROV (provenance data model)
**Meaning:** A standard ontology/model for representing provenance entities, activities, and agents.
**Usage:** "Export provenance in W3C PROV so any tool can audit the chain."
**Related:** provenance, metadata standards, ontologies, lineage
**Plain:** A standard way to describe where something came from, using three kinds of things: entities (the data), activities (what was done) and agents (who or what did it).
**Simple:** Every museum label follows one format: the object, how it was made, and who made it.

### reproducibility artifacts (run bundles, research compendia)
**Meaning:** Packaged code, inputs, environments, and metadata sufficient to rerun a result.
**Usage:** "Deposit the reproducibility artifact (data, code, environment) with the paper."
**Related:** provenance, containers, version control, FAIR data
**Plain:** A package containing the code, input data, software setup and descriptions needed to run an analysis again.
**Simple:** A meal kit box with the exact ingredients, utensils and recipe card, so anyone can make the same dish at home.

### FAIR data (findable, accessible, interoperable, reusable)
**Meaning:** Principles requiring data to carry persistent identifiers, open access, rich metadata, and standard vocabularies.
**Usage:** "FAIR data with a DOI and CF metadata made the archive actually reusable."
**Related:** metadata standards, DOIs, repositories, provenance
**Plain:** Principles saying data should be easy to find, access, combine and reuse. That means permanent identifiers, open access, rich descriptions and shared standard vocabulary.
**Simple:** A library book has a permanent shelf number, a clear summary on the back, and anyone with a card can borrow it.

### DOI / persistent identifier (PID)
**Meaning:** Persistent identifiers (DOI, Handle) durably naming datasets/software versions for citation.
**Usage:** "Cite the dataset DOI, not a fragile URL path."
**Related:** FAIR data, repositories, citation, archival
**Plain:** A permanent ID, such as a DOI, that names one specific dataset or software version and keeps pointing to it over time, so it can be cited reliably.
**Simple:** A book's catalogue number stays the same even when the library redesigns its website, so your reference still works.

### metadata standards (Dublin Core, DataCite, ISO 19115 concepts)
**Meaning:** Shared schemas for describing resources, authorship, licensing, and spatial/temporal extent.
**Usage:** "DataCite metadata filled automatically at deposit from the run record."
**Related:** CF conventions, FAIR data, provenance, catalogues
**Plain:** Shared templates for describing a resource: who made it, how it may be reused (licensing), and what place and time period it covers.
**Simple:** Every library card follows one layout: title, author, borrowing rules, and where the story takes place.

### controlled vocabulary / ontology (schema.org, QUDT concepts)
**Meaning:** Agreed term lists and ontologies (units, quantities, materials) preventing synonym chaos in metadata.
**Usage:** "Map free-text materials to the controlled vocabulary at ingest."
**Related:** standard_name, metadata standards, semantics, units
**Plain:** Agreed lists of terms, and maps of how they relate, for things like units and materials. Everyone uses the same word, so synonyms and spelling variations don't cause confusion.
**Simple:** A grocery app makes you pick "bell pepper" from a list, so nobody types "capsicum" or "sweet pepper" instead.

### schema validation (format/convention checkers)
**Meaning:** Automated checking that files conform to format/convention rules before acceptance.
**Usage:** "Schema validation in the ingest pipeline rejected files missing units."
**Related:** CF conventions, metadata standards, quality gates, CI checks
**Plain:** Automatic checks that a file follows the required format and labeling rules before it is accepted.
**Simple:** A school form gets bounced back at the desk because the date-of-birth box was left blank.

### data catalogue / archive (data repository)
**Meaning:** Searchable services indexing datasets with metadata, access control, and download/transfer endpoints.
**Usage:** "Register the run in the data catalogue the moment the job finishes."
**Related:** FAIR data, DOIs, metadata standards, repositories
**Plain:** Searchable services that list datasets with their descriptions, control who may see them, and offer ways to download or transfer them.
**Simple:** A library website where you search for a book, see if you're allowed to borrow it, and reserve a copy.

### data pipeline (lab/observatory data pipeline)
**Meaning:** Automated stages ingesting raw measurements, calibrating, archiving, and publishing products.
**Usage:** "The data pipeline calibrates, flags, and archives each night's frames."
**Related:** workflow provenance, ingest, quality control, ETL concepts
**Plain:** Automatic steps that take in raw measurements, correct them with calibration (adjusting for the instrument's quirks), store them and publish the finished results.
**Simple:** Each night a telescope's photos flow through steps: fix colors, mark smudges, file away, and post to a website.

### ingest (data ingest)
**Meaning:** Receiving, validating, registering, and integrating new data into managed storage.
**Usage:** "Ingest validates checksums and metadata before anything hits the archive."
**Related:** data pipeline, validation, checksums, catalogues
**Plain:** Receiving new data, checking that it is correct, registering it, and adding it into managed storage.
**Simple:** A museum receives a donated painting, checks it's genuine, gives it a catalogue number, and hangs it in a gallery.

### quality control (QC flags, data quality assurance)
**Meaning:** Automated/manual checks flagging suspect measurements with per-value or per-record quality flags.
**Usage:** "QC flags mask the dropout intervals so averages stay honest."
**Related:** _FillValue, masking, validation, metadata
**Plain:** Automatic or human checks that mark questionable measurements with quality labels, on each single value or whole record, so they can be handled with care later.
**Simple:** A teacher stamps a question mark on test scores where the scanner smudged, so those aren't counted blindly.

### calibration data / calibration metadata
**Meaning:** Reference measurements and coefficients converting raw instrument output to physical quantities.
**Usage:** "Version every calibration so old data can be reprocessed consistently."
**Related:** data pipeline, provenance, instrument metadata, reprocessing
**Plain:** Reference measurements and conversion numbers used to turn an instrument's raw readings into real physical amounts, like degrees or meters.
**Simple:** Your bathroom scale reads two pounds heavy, so you subtract two each time to know your real weight.

### instrument metadata (measurement provenance)
**Meaning:** Device, settings, firmware, and environment records describing how measurements were taken.
**Usage:** "Instrument metadata explained the step change as a gain switch."
**Related:** provenance, calibration, metadata standards, lineage
**Plain:** Records of which device took a measurement, its settings, its built-in software version and the surrounding conditions, describing exactly how the data was collected.
**Simple:** A photo's info tab shows the camera model, zoom setting and lighting, explaining why one picture looks darker.

### laboratory notebook (electronic lab notebook concepts)
**Meaning:** Timestamped, attributable records linking experiments, samples, devices, and files.
**Usage:** "The electronic lab notebook ties sample IDs to every exported file."
**Related:** provenance, metadata, sample tracking, reproducibility
**Plain:** Records, each stamped with a time and an author, that link experiments, samples, devices and files together.
**Simple:** A cooking diary entry, dated and signed, notes which jar of flour and which oven made which loaf of bread.

### sample tracking / specimen identifiers
**Meaning:** Persistent IDs following physical samples through measurements and analyses.
**Usage:** "Sample tracking barcodes prevented the plate-map mix-up entirely."
**Related:** lab notebooks, provenance, identifiers, chain of custody
**Plain:** Permanent IDs that stay with physical samples, so each one can be followed through every measurement and analysis.
**Simple:** Each test tube wears a barcode sticker, so scanning it shows every machine it went through.

### chain of custody (sample/data custody)
**Meaning:** Auditable record of who held/manipulated a sample or dataset and when.
**Usage:** "Chain of custody documentation satisfied the accreditation audit."
**Related:** provenance, sample tracking, audit trails, compliance
**Plain:** A checkable record of who held or handled a sample or dataset, and when.
**Simple:** A package's tracking page lists every person who handled it and when, from warehouse to your doorstep.

### checksum / fixity (content hash, SHA-256)
**Meaning:** Cryptographic hashes verifying files are bit-identical through transfers and storage.
**Usage:** "Verify the SHA-256 fixity before trusting the migrated archive."
**Related:** ingest, integrity, manifests, reproducibility
**Plain:** A short fingerprint calculated from a file's contents with a hash (a math scrambling process). Matching fingerprints before and after copying or storage confirm the file is exactly identical.
**Simple:** Before and after mailing a finished puzzle, you photograph it; identical photos show no piece was swapped.

### manifest (file manifest, BagIt concepts)
**Meaning:** A listing of files with sizes/checksums (e.g. BagIt bags) guaranteeing transfer completeness.
**Usage:** "Ship a manifest so the receiver can prove nothing was lost."
**Related:** checksum, BagIt, data transfer, archival packaging
**Plain:** A list of every file in a delivery with its size and fingerprint (checksum). The receiver compares against it to confirm everything arrived complete.
**Simple:** A packing slip in a moving box lists every item, so you check them off as you unpack.

### BagIt (file packaging format for transfer/archiving)
**Meaning:** A hierarchical file-packaging convention with manifests for complete, verifiable transfers.
**Usage:** "BagIt packages made the inter-archive transfers self-verifying."
**Related:** manifest, checksum, archival, transfer
**Plain:** A standard way to package files in a set folder layout along with lists of contents and fingerprints, so a transfer can be checked as complete and correct.
**Simple:** A sealed gift basket comes with a card listing every item, so the receiver can confirm nothing is missing.

### archival format / preservation metadata (OAIS concepts)
**Meaning:** Long-term preservation packaging and metadata per the OAIS reference model.
**Usage:** "Preservation metadata per OAIS keeps fifty-year-old runs readable."
**Related:** BagIt, FAIR data, repositories, format migration
**Plain:** Ways of packaging data and its descriptions for long-term keeping, following a standard reference model for archives (OAIS), so the data stays usable for a long time.
**Simple:** A time capsule holds letters plus a note explaining the language and who wrote them, for readers decades later.

### format migration (obsolescence management)
**Meaning:** Converting aging files to current formats before readers/software disappear.
**Usage:** "Format migration moved the 1990s binary dumps into HDF5."
**Related:** preservation, archival formats, readers, obsolescence
**Plain:** Converting old files into current formats before the software that can read them disappears.
**Simple:** Copying family videos from old tapes onto a phone before the last working tape player breaks.

### binary dump / raw format (proprietary binary)
**Meaning:** Undocumented or minimally documented binary files requiring custom readers and high loss risk.
**Usage:** "The raw binary dump is why we mandate self-describing formats now."
**Related:** scientific data formats, readers, codebooks, provenance
**Plain:** Files saved in a raw internal form with little or no documentation. Reading them needs custom-made tools, and the data is easily lost if those tools or that know-how disappear.
**Simple:** A notebook written in your late grandpa's private shorthand: nobody alive can read it anymore.

### README / data dictionary (codebook)
**Meaning:** Human documentation defining variables, units, codes, and processing history for a dataset.
**Usage:** "A data dictionary decoded every flag before the external release."
**Related:** metadata standards, codebooks, documentation, provenance
**Plain:** Written documentation for people that explains each variable in a dataset, its units, what its codes mean, and how the data was processed.
**Simple:** A board game's rulebook page explains what each colored token means and how points are counted.

### codebook (variable codebook, DDI concepts)
**Meaning:** Structured definitions of variables, value codes, and question/measure meanings for datasets.
**Usage:** "The codebook resolves code 97 as 'not applicable' everywhere."
**Related:** data dictionary, metadata standards, controlled vocabularies
**Plain:** Structured definitions of a dataset's variables, what each coded value stands for, and what question or measurement each variable came from.
**Simple:** A survey sheet says 1 means yes, 2 means no, and 9 means the question was skipped.

### licence / rights metadata (data licence, CC-BY concepts)
**Meaning:** Legal terms governing reuse, recorded in dataset metadata for downstream compliance.
**Usage:** "Rights metadata says CC-BY, so the figures can be republished freely."
**Related:** FAIR data, repositories, metadata standards, attribution
**Plain:** The legal rules for how others may reuse a dataset, written into its descriptive information so later users can follow them.
**Simple:** A photo's caption says "free to share if you credit me," so a blog posts it with the photographer's name.

### versioning (dataset/software versioning, semantic versions for data)
**Meaning:** Numbered releases of datasets/models with changelogs and backward-compatibility rules.
**Usage:** "Version the dataset and bump on any recalibration that shifts values."
**Related:** provenance, DOIs, releases, changelogs
**Plain:** Datasets or models are released with numbers, along with a list of changes and rules about whether things built on older releases still work.
**Simple:** A cookbook's second edition notes which recipes changed, so cooks know if their old favorite still tastes the same.

### dataset edition / release (data release)
**Meaning:** A frozen, citable snapshot of a dataset at a point in its evolving curation.
**Usage:** "Cite data release 3; release 4 quietly fixed the station offsets."
**Related:** versioning, DOIs, archival, reproducibility
**Plain:** A frozen, citable copy of a dataset as it was at one moment, while the dataset itself keeps being improved.
**Simple:** A yearbook prints the class photo as it was in June; later name corrections don't change your printed copy.

### reprocessing (reprocessing campaign)
**Meaning:** Re-running pipelines over archived raw data with improved calibrations/algorithms.
**Usage:** "A reprocessing campaign lifted all years to the newest calibration."
**Related:** calibration, provenance, pipelines, versioning
**Plain:** Running processing steps again over stored raw data, using better calibration or improved methods, to produce updated results.
**Simple:** You re-edit all your old vacation photos with a new filter app, starting again from the untouched originals.

### derived data products (level-1/2/3 data products)
**Meaning:** Processed tiers from raw telemetry (L0) through calibrated to analysed/gridded products (L1-L4).
**Usage:** "Publish level-2 products; the raw level-0 stays in the vault."
**Related:** data pipeline, processing levels, provenance, archives
**Plain:** Data comes in levels: level 0 is raw readings sent from an instrument, then calibrated data, then analysed or map-like grid products, up to level 4.
**Simple:** Raw recordings become cleaned-up tracks, then a mixed song, then a finished album, each version a step further along.

### raw vs processed data (raw data retention)
**Meaning:** Unmodified measurements versus cleaned/derived forms, retention and recomputation policies differing.
**Usage:** "Never overwrite raw data: every cleaning step must be re-runnable."
**Related:** reprocessing, provenance, pipelines, immutability
**Plain:** Raw data is the untouched measurements; processed data is cleaned or calculated from it. Each is kept under its own rules, and processed data can be recomputed from the raw.
**Simple:** You keep the original photo file and save edited copies separately, so you can always redo the editing.

### immutable data / write-once archive concepts
**Meaning:** Storage guarantees preventing alteration of archived objects, supporting audits/reproducibility.
**Usage:** "Immutable object locks made the regulated archive tamper-evident."
**Related:** checksum, archival, compliance, versioning
**Plain:** Storage that blocks anyone from changing archived items once saved, which supports audits and repeating past work.
**Simple:** A message carved in stone at the park can be read forever, but nobody can rewrite a word.

### data transfer (managed file transfer, Globus concepts)
**Meaning:** Reliable, resumable bulk movement between systems with verification and scheduling.
**Usage:** "Managed transfer resumed the 40 TB move after the network blip."
**Related:** DTN, checksum, manifest, staging
**Plain:** Moving large amounts of data between systems reliably, with scheduling, checks that it arrived correctly, and the ability to resume after an interruption.
**Simple:** A huge game download pauses when the Wi-Fi drops, then picks up where it left off and checks the files.

### data lifecycle management (retention policies, tiering)
**Meaning:** Policies moving data through hot/warm/cold tiers and eventual deletion by value/policy.
**Usage:** "Lifecycle rules tiered last year's ensembles to tape automatically."
**Related:** storage tiering, tape archives, retention, costs
**Plain:** Rules that move data from fast storage to slower, cheaper storage as it gets used less, and eventually delete it, based on its value or policy.
**Simple:** Fresh clothes hang in the closet, last season's go to the attic, and worn-out ones get donated.

### storage tiering (hot/warm/cold storage)
**Meaning:** Placing data on media matched to access frequency and latency needs.
**Usage:** "Storage tiering put active runs on NVMe and archives on tape."
**Related:** data lifecycle, tape, burst buffer, costs
**Plain:** Putting data on different kinds of storage depending on how often it is used and how quickly it must be reached.
**Simple:** Daily dishes sit on the counter, holiday plates in a high cupboard, and grandma's china boxed in the basement.

### tape archive (enterprise tape, LTFS concepts)
**Meaning:** Removable-media mass archives offering cheap cold capacity with mount latency.
**Usage:** "Tape archive recalls take hours: request early, not at deadline."
**Related:** storage tiering, cold storage, lifecycle, retrieval
**Plain:** Large archives on removable tapes that hold huge amounts of rarely used data cheaply. A tape must be loaded into a drive before reading, which causes a delay.
**Simple:** Old photos sit in labeled boxes in storage; you wait for someone to fetch the box before you can look.

### object storage (S3-style stores for science data)
**Meaning:** Flat key-object storage accessed by HTTP APIs, underlying cloud data lakes and Zarr stores.
**Usage:** "Object storage hosts the public Zarr cube behind signed URLs."
**Related:** Zarr, data lakes, cloud storage, HTTP range reads
**Plain:** Storage where each piece of data is saved under a single name in one flat space, not folders, and fetched through web requests. It underpins cloud data collections.
**Simple:** A coat check gives you a ticket number; you hand it over later and get exactly your coat back.

### data lake (lakehouse concepts for scientific data)
**Meaning:** Central object/file repositories holding raw and processed data with catalogued access.
**Usage:** "The data lake unified satellite, lab, and simulation holdings."
**Related:** object storage, catalogues, pipelines, FAIR data
**Plain:** A central store of files or objects that keeps both raw and processed data together, with a catalogue so people can find and access it.
**Simple:** One giant shared drive holds every team's photos, videos and spreadsheets, with a searchable index to find anything.

### streaming data / event streams (telemetry streams)
**Meaning:** Continuous measurement feeds processed in near-real time rather than batch files.
**Usage:** "Streaming telemetry triggers the anomaly detector within a second."
**Related:** data pipelines, real-time analysis, message queues, IoT
**Plain:** Measurements arrive as a continuous flow and are handled almost immediately, instead of being collected into files and processed in batches later.
**Simple:** A smartwatch shows your heart rate updating second by second, instead of a summary emailed at day's end.

### time-series database concepts (for instrument/lab streams)
**Meaning:** Stores optimised for timestamped measurements with downsampling and retention policies.
**Usage:** "A time-series store downsampled the 1 Hz lab stream to nightly means."
**Related:** streaming data, downsampling, pipelines, retention
**Plain:** Databases built for measurements stamped with times. They can shrink older data into summaries and automatically remove data past a set age.
**Simple:** A fitness app keeps every step from today, but for last year shows only your daily totals.

### downsampling / decimation (data reduction by sampling)
**Meaning:** Reducing temporal/spatial resolution by averaging/selecting to manageable rates.
**Usage:** "Downsample by block means, not picking, to keep the integrals right."
**Related:** data reduction, aggregation, time-series stores, derived products
**Plain:** Reducing how detailed data is in time or space, by averaging groups of values or picking some of them, so the amount becomes manageable.
**Simple:** A temperature reading every second becomes one average per hour, small enough to graph for a whole year.

### data reduction (in-situ/online reduction)
**Meaning:** Discarding or compressing data at capture so storage/transfer remain feasible.
**Usage:** "Online data reduction kept only exceedance windows from the 24/7 stream."
**Related:** in-situ analysis, compression, triggering, pipelines
**Plain:** Throwing away or compressing data right as it is captured, so storing and moving it stays possible.
**Simple:** A doorbell camera saves only clips when someone walks up, not hours of an empty porch.

### triggering (event selection, trigger systems)
**Meaning:** Real-time criteria selecting rare interesting events for full recording from vast streams.
**Usage:** "The trigger kept one candidate in ten thousand: storage survived."
**Related:** data reduction, streaming, detectors, selection efficiency
**Plain:** Rules applied instantly decide which rare, interesting events from an enormous flow of data get recorded in full; everything else is dropped.
**Simple:** A trail camera snaps a photo only when an animal walks by, ignoring hours of empty forest.

### event data model (event records, run/event structure)
**Meaning:** Per-event records (timestamp, channels, computed features) as the unit of experimental data.
**Usage:** "Store the event data model once; all analyses consume the same records."
**Related:** streaming, derived products, schemas, pipelines
**Plain:** Each recorded event is stored as one record with its time, channel readings and calculated features, and these records are the basic unit of the experiment's data.
**Simple:** A sports app saves each goal as one card: the time, the player, the angle and the shot speed.

### run number / experiment run (run log)
**Meaning:** Identifiers and logs bookending acquisition periods with configuration snapshots.
**Usage:** "The run log ties the data files to the exact detector configuration."
**Related:** provenance, sample tracking, calibration, lineage
**Plain:** Each recording session in an experiment gets an ID number and a log entry. The log marks when recording started and stopped and saves the equipment settings in use.
**Simple:** A notebook page says: Session 12, started at nine, stopped at eleven, camera on night mode. Every photo from that session points back to this page.

### configuration snapshot (acquisition config record)
**Meaning:** Frozen settings (hardware, software, parameters) under which data were acquired.
**Usage:** "A configuration snapshot per run enables honest reprocessing later."
**Related:** provenance, reproducibility artifacts, run numbers, metadata
**Plain:** A frozen copy of every setting in use when data was collected, covering hardware, software and their chosen values. It lets someone later know exactly how the data was made.
**Simple:** Before recording a song, you photograph every knob on the mixing board. Months later, the photo shows exactly how that song was set up.

### environment capture (software environment record)
**Meaning:** Recording versions, dependencies, and settings needed to reproduce an analysis/software run.
**Usage:** "Environment capture via lockfiles made the rerun bit-identical."
**Related:** reproducibility artifacts, containers, provenance, versioning
**Plain:** Writing down the exact program versions, the add-on packages they rely on, and the settings used, so someone can set up the same analysis again and rerun it.
**Simple:** You save a list: game version, which mods, which settings. Your friend copies the list and gets the exact same game you played.

### container image (reproducibility container, Apptainer/Singularity concepts)
**Meaning:** Immutable filesystem images bundling code/dependencies for portable reruns on clusters/cloud.
**Usage:** "The container image reran the 2019 analysis unchanged on today's cluster."
**Related:** environment capture, reproducibility, HPC containers, deployment
**Plain:** A sealed, unchangeable package holding a program plus everything it needs to run. The same package can be moved to another computer or cloud service and run there the same way.
**Simple:** A board game box with every piece sealed inside. Open it at any friend's house, years later, and you play the exact same game.

### workflow engine (pipeline runner concepts)
**Meaning:** Systems executing multi-step workflows with dependency tracking, retries, and provenance capture.
**Usage:** "A workflow engine recorded every step's inputs for the audit trail."
**Related:** workflow provenance, DAG scheduling, pipelines, reproducibility
**Plain:** Software that runs a multi-step job in the right order, starting each step once its inputs are ready, retrying failed steps, and recording what each step used and produced.
**Simple:** A recipe app starts the oven only after the dough is ready, tries again if the timer fails, and notes every ingredient it used.

### DAG (directed acyclic graph of tasks)
**Meaning:** Task-dependency graphs structuring workflows/pipelines without cycles.
**Usage:** "Express the campaign as a DAG so independent branches run in parallel."
**Related:** workflow engines, dependency graphs, lineage, scheduling
**Plain:** A map of tasks where arrows show which task must finish before another can start. The arrows never form a loop, so no task ever waits on itself.
**Simple:** Make dough before baking; chop toppings before adding them. Dough and chopping can happen at once, and nothing sends you back to redo a step.

### task graph / job graph (execution graph)
**Meaning:** Runtime/workflow graphs of tasks and their dependencies used for scheduling and provenance.
**Usage:** "The execution graph showed which tasks actually ran on the cluster."
**Related:** DAG, workflow provenance, schedulers, lineage
**Plain:** A map of the tasks in a job and which ones depend on which. A scheduler uses it to decide what runs next, and afterwards it shows what actually ran.
**Simple:** A moving-day checklist with arrows: pack boxes before loading the truck. Afterwards, ticked boxes show which jobs really got done.

### Snakemake / Nextflow concepts (declarative pipeline languages)
**Meaning:** Domain languages defining file-driven or channel-driven workflows executed reproducibly anywhere.
**Usage:** "Rewrite the pipeline in Snakemake; rules replaced shell glue."
**Related:** workflow engines, DAG, reproducibility, pipelines
**Plain:** Special languages for describing a pipeline as rules saying which files or data each step needs and produces. A runner then works out the order and can repeat the run on other computers.
**Simple:** You write: toast needs bread; sandwich needs toast. Ask for a sandwich, and any kitchen figures out to make toast first.

### Common Workflow Language (CWL concepts)
**Meaning:** A declarative standard describing command-line tool workflows portably across runners.
**Usage:** "CWL descriptions let the same pipeline run on cluster or cloud."
**Related:** workflow engines, standards, portability, provenance
**Plain:** A shared standard for describing how command-line programs (programs run by typed commands) chain together into a workflow. Different workflow runners can read the same description and run it.
**Simple:** A recipe written on a standard card format, so any kitchen, at home or in a restaurant, can follow it and cook the same dish.

### workflow run record (execution record, run provenance)
**Meaning:** Complete log of a workflow execution: inputs, outputs, times, versions, exit statuses.
**Usage:** "The run record proved exactly which data the thesis figures came from."
**Related:** provenance, lineage, workflow engines, auditing
**Plain:** A complete log of one workflow run: what went in, what came out, when each step ran, which software versions were used, and whether each step succeeded or failed.
**Simple:** A delivery receipt lists every package picked up, every stop and its time, the truck used, and which drops were completed or missed.

### experiment tracking (ML/simulation run tracking concepts)
**Meaning:** Systems logging parameters, metrics, artifacts, and code versions per experiment run.
**Usage:** "Experiment tracking linked every loss curve to its exact config."
**Related:** provenance, metadata, versioning, run records
**Plain:** Tools that log, for every experiment run, the settings chosen, the scores measured, the files produced and the code version used, so runs can be compared later.
**Simple:** Each cake you bake gets a card: oven temperature, recipe version, taste score, photo. Later you see which card led to the best cake.

### artefacts / outputs registry (result store)
**Meaning:** Indexed stores of output files/models/figures tied to the runs that produced them.
**Usage:** "The artifacts registry made last year's checkpoint findable in seconds."
**Related:** catalogues, provenance, versioning, storage tiers
**Plain:** A searchable store of result files, such as trained models and figures, each linked to the run that produced it.
**Simple:** A photo album where each picture is labeled with the day, camera and trip that produced it, so you can find any photo fast.

### FAIR workflow (workflow FAIRness, WorkflowHub concepts)
**Meaning:** Applying FAIR principles (PIDs, licences, metadata) to workflows themselves, not just data.
**Usage:** "Register the workflow with a DOI so citable methods outlive the project."
**Related:** FAIR data, workflow engines, DOIs, provenance
**Plain:** Applying the FAIR principles (making things findable, accessible, interoperable and reusable) to workflows themselves, giving them permanent IDs, licences and descriptions, not only to data.
**Simple:** You publish your recipe with a permanent library number, a note saying others may use it, and a clear label, so anyone can find it.

### research compendium (reproducible research bundle)
**Meaning:** A self-contained bundle of manuscript, code, data, and environment reproducing published results.
**Usage:** "Ship the research compendium; reviewers reran the headline figure from it."
**Related:** reproducibility artifacts, containers, provenance, FAIR
**Plain:** A self-contained package holding a paper plus the code, data and software setup needed to reproduce its published results.
**Simple:** A science fair box holds your report, your measurements and all your tools, so a judge can redo your experiment and get your chart.

### Binder-ready / executable paper concepts
**Meaning:** Environments launching interactive notebooks/code in the browser from a repository snapshot.
**Usage:** "An executable paper let readers rerun the analysis notebook interactively."
**Related:** containers, reproducibility, notebooks, open science
**Plain:** A setup that turns a saved copy of a code project into a live, interactive notebook running in a web browser, so readers can run the code themselves.
**Simple:** You click a link in an article and a page opens where you can rerun the author's calculations and change the numbers yourself.

### notebook provenance (Jupyter notebook reproducibility problems)
**Meaning:** Risks that out-of-order cell execution and hidden state make notebooks irreproducible.
**Usage:** "Notebook provenance failed review until we restarted-and-ran-all in CI."
**Related:** reproducibility, workflow engines, scripts, literate programming
**Plain:** In a notebook (a document of code pieces you run one at a time), running pieces out of order or relying on leftover hidden values can make results impossible to reproduce.
**Simple:** You ran step 5, then step 2, then deleted step 3. The answer looks fine, but running everything from top to bottom gives a different number.

### literate programming (executable documents)
**Meaning:** Documents interleaving narrative, code, and outputs so methods are readable and runnable.
**Usage:** "Literate programming kept the derivation beside the code that implements it."
**Related:** notebooks, reproducible research, documentation, provenance
**Plain:** Writing documents that mix explanation, code and the code's results, so a method can be read like text and also run like a program.
**Simple:** A math worksheet where each explanation sits beside the calculation, and pressing a step shows its answer right there on the page.

### data validation (schema/range/plausibility checks)
**Meaning:** Checks that values satisfy types, ranges, units, and physical plausibility before use.
**Usage:** "Data validation rejects pressures outside the sensor's physical range."
**Related:** schema validation, QC flags, ingest, quality gates
**Plain:** Checking values before use: right type, sensible range, correct units, and physically possible. Bad values are caught before they reach the analysis.
**Simple:** A form asking your age refuses “banana” and refuses 250, because one isn't a number and the other isn't a possible age.

### sanity checks (plausibility checks)
**Meaning:** Quick order-of-magnitude and invariant checks catching gross errors early.
**Usage:** "A sanity check on total mass caught the duplicated timestep instantly."
**Related:** validation, QC, invariants, conservation checks
**Plain:** Quick rough checks, such as whether a number is the right size or a known total still holds, that catch big mistakes early.
**Simple:** Your shopping app says the groceries cost $4,000. You glance, know that's wildly wrong, and find the extra zeros before paying.

### conservation checks (integral invariant checks)
**Meaning:** Verifying conserved quantities (mass/energy/charge) in datasets/simulation outputs within tolerance.
**Usage:** "Conservation checks flagged the leaky boundary flux before publication."
**Related:** sanity checks, discretisation conservation, validation, QC
**Plain:** Checking that amounts that should stay constant, like total mass, energy or electric charge, really do stay the same in data or simulation results, within an allowed margin.
**Simple:** You pour water between three jugs. At the end, the jugs together should hold what you started with; if not, something leaked.

### checksum mismatch / corruption detection
**Meaning:** Detecting bit rot or transfer damage by comparing stored versus computed hashes.
**Usage:** "A checksum mismatch quarantined the corrupted replica automatically."
**Related:** fixity, manifests, ingest, archival integrity
**Plain:** A file's fingerprint (a short code calculated from its contents) is saved. Later the code is recalculated; if the two differ, the file was damaged in storage or transfer.
**Simple:** You count 52 cards before mailing a deck. Your friend counts 51 on arrival, so something went wrong on the way.

### bit rot (silent data corruption)
**Meaning:** Gradual undetected decay of stored bits/media over time.
**Usage:** "Scheduled fixity audits caught bit rot before the sole copy died."
**Related:** checksum, archival, scrubbing, redundancy
**Plain:** Stored data slowly decaying over time as the storage itself wears out, with nothing warning you that it has changed.
**Simple:** An old photo in a drawer slowly fades. Nobody notices until the day you pull it out and the faces are gone.

### scrubbing (storage scrubbing, fixity audits)
**Meaning:** Periodic read-and-verify passes over stored data comparing checksums/replicas.
**Usage:** "Monthly scrubbing repairs silent corruption from parity copies."
**Related:** bit rot, fixity, redundancy, archival
**Plain:** Regularly reading through all stored data and checking it against saved fingerprints or spare copies, to find damage that went unnoticed.
**Simple:** Every month a librarian opens each book, compares it with a spare copy, and notes any page that has quietly gone blank.

### replication factor (data replication, erasure coding concepts)
**Meaning:** Copies/coding fragments per object trading storage overhead against durability/availability.
**Usage:** "Erasure coding at 1.4× overhead replaced triple replication."
**Related:** redundancy, durability, object storage, archival
**Plain:** How many copies, or coded pieces, of each piece of data are kept. More copies survive more failures but take up more storage space.
**Simple:** You keep keys in your pocket, with a neighbor and under a pot. Lose one and you still get in, but extra keys cost more.

### durability vs availability (storage guarantees)
**Meaning:** Durability is surviving loss; availability is being served despite failures: designed separately.
**Usage:** "Eleven-nines durability still needs availability engineering during maintenance."
**Related:** replication, storage tiers, archives, SLO concepts
**Plain:** Durability means stored data survives and isn't lost; availability means you can reach it when needed, even during failures. Each has to be designed for separately.
**Simple:** Your photos are safe in a bank vault, but the bank is closed today. They aren't lost; you just can't look at them right now.

### retention schedule (data retention policy)
**Meaning:** Rules fixing how long each data class is kept, where, before deletion/archival review.
**Usage:** "The retention schedule purges raw streams after derived products verify."
**Related:** lifecycle management, compliance, storage tiers, deletion
**Plain:** Rules saying how long each kind of data is kept, and where, before it is deleted or reviewed for archiving.
**Simple:** Keep shop receipts until the return window ends, then shred them; keep tax papers much longer, in the attic box.

### deletion / tombstoning (data disposal records)
**Meaning:** Controlled removal with audit records showing what/when/why data were destroyed.
**Usage:** "Tombstone records proved the personal data deletion to the auditor."
**Related:** retention, compliance, provenance, lifecycle
**Plain:** Deleting data in a controlled way while keeping a record of what was removed, when, and why, so the deletion can be proven later.
**Simple:** You shred an old customer file and log what it was, the date, and that the customer asked. The file is gone; the note remains.

### regridding / remapping (grid-to-grid transfer)
**Meaning:** Interpolating/conservatively remapping fields between different meshes/grids (e.g. climate couplers).
**Usage:** "Conservative regridding preserved global integrals across the mesh change."
**Related:** mesh topology, interpolation, couplers, conservation
**Plain:** Moving values like temperature from one grid of points onto a different grid by working out values at the new points, often so models with different grids can share data.
**Simple:** A weather map drawn on big squares is redrawn on small hexagons, each hexagon's temperature worked out from the squares it overlaps.

### conservative remapping (flux-form remapping)
**Meaning:** Remapping preserving integral quantities exactly by construction.
**Usage:** "Conservative remapping kept total rainfall identical between grids."
**Related:** regridding, conservation, interpolation, weights matrices
**Plain:** Moving values from one grid to another in a way built to keep totals exactly the same, such as total rainfall over the whole area.
**Simple:** You pour sand from square ice-cube trays into round muffin tins. The cups differ, but the total sand stays exactly the same.

### remapping weights (sparse transfer weights)
**Meaning:** Sparse matrices encoding interpolation/remapping between source and target meshes.
**Usage:** "Precompute remapping weights once; apply them to every field cheaply."
**Related:** conservative remapping, sparse matrices, couplers, grids
**Plain:** A table, mostly empty, saying how much each old grid cell contributes to each new grid cell. Worked out once, it can convert many data sets quickly.
**Simple:** A chart says new tin A gets half of cup 1 and a quarter of cup 2. You reuse that chart for sand, sugar and flour.

### grid generation files / mesh files (mesh I/O formats)
**Meaning:** Files encoding nodes/elements/boundary sets consumed by solvers and post-processors.
**Usage:** "Version the mesh files; results are meaningless without the exact mesh."
**Related:** mesh topology, provenance, formats, CFD inputs
**Plain:** Files describing a mesh (a shape broken into small pieces): its corner points, the pieces connecting them, and labeled edge regions. Simulation programs and result viewers read them.
**Simple:** A papercraft sheet lists every corner, which corners join into each triangle, and which edges form the bottom. Different builders follow the same sheet.

### restart files (simulation restart/checkpoint files)
**Meaning:** Solver state files enabling exact continuation of interrupted/extension runs.
**Usage:** "Restart files resume from the last step bit-for-bit."
**Related:** checkpointing, HDF5, provenance, fault tolerance
**Plain:** Files saving a simulation's full current state, so an interrupted run can continue exactly where it stopped, or a finished run can be extended.
**Simple:** Your game saves just before a power cut. You reload and continue from the same spot with the same score, as if nothing happened.

### checkpoint format (structured checkpointing)
**Meaning:** Checkpoint contents/layouts (fields, solver state, metadata) designed for reliable restart.
**Usage:** "A structured checkpoint format let any build resume the run."
**Related:** restart files, HDF5, versioning, compatibility
**Plain:** The planned layout of a saved simulation state, including its values, the solver's internal progress and descriptive notes, designed so a run can be restarted reliably.
**Simple:** A save-game file with labeled sections for position, inventory and game version, so even an updated copy of the game can load it.

### input deck / case files (solver input specification)
**Meaning:** Text/structured input files specifying geometry, physics, numerics, and I/O for a run.
**Usage:** "Keep the input deck under version control; it is half the method."
**Related:** provenance, reproducibility, configuration snapshots, case setup
**Plain:** Text or structured files telling a simulation program everything for a run: the shape being simulated, the physics, the calculation settings, and what to read and write.
**Simple:** A cake order form lists the shape, flavors, baking method and pickup address. The bakery makes exactly what the form says.

### case setup / run configuration (simulation setup record)
**Meaning:** Complete parameterisation of a simulation case beyond the raw input deck, including environment.
**Usage:** "Archive the full case setup, not just the deck the solver happened to read."
**Related:** input deck, provenance, reproducibility artifacts
**Plain:** The full description of a simulation case, going beyond the main input file to include everything else that shaped the run, such as the software environment.
**Simple:** Besides the recipe card, you note the oven model, your altitude and the flour brand, everything needed to bake the same cake again.

### gold file / golden output (regression expected outputs)
**Meaning:** Trusted reference outputs against which regression tests compare new runs within tolerances.
**Usage:** "The gold file comparison caught the sign flip in the flux routine."
**Related:** regression testing, validation, benchmarks, tolerances
**Plain:** Trusted saved results from an earlier run. Tests compare new results against them and flag differences bigger than an allowed margin.
**Simple:** A teacher keeps an answer key. Each new paper is checked against it, and answers off by more than a little are marked wrong.

### regression testing for simulations (numerical regression tests)
**Meaning:** Automated reruns comparing physics-code outputs to references, handling floating-point drift tolerances.
**Usage:** "Numerical regression tests run nightly on the short benchmark suite."
**Related:** gold files, verification, CI, tolerances
**Plain:** Automatically rerunning simulation code and comparing its results to trusted references, allowing tiny differences caused by how computers round decimal numbers.
**Simple:** Every night a robot bakes the test cake and weighs it. A crumb's difference is fine; a cake half the size raises an alarm.

### tolerance-based comparison (fuzzy comparison, allclose)
**Meaning:** Comparing floating-point outputs with absolute/relative tolerances rather than bit equality.
**Usage:** "Tolerance-based comparison passes cosmetically different but physically identical runs."
**Related:** regression testing, gold files, round-off, verification
**Plain:** Comparing decimal results by asking whether they are close enough, within a set absolute or relative margin, instead of demanding every digit match.
**Simple:** Two kitchen scales read 500.01 and 499.99 grams of flour. You call it a match, because they're within a hair of each other.

### bitwise reproducibility (bit-for-bit reproducibility)
**Meaning:** Reruns producing identical bits, requiring deterministic reductions/orderings and pinned environments.
**Usage:** "Bitwise reproducibility broke when parallel reductions reordered sums."
**Related:** environment capture, containers, deterministic algorithms, floating-point
**Plain:** A rerun producing exactly the same stored data, down to every bit. This needs calculations combined in a fixed order and an unchanged software setup.
**Simple:** You print the same document twice and lay the pages over each other against a window. Not a single dot differs.

### deterministic reduction (reproducible parallel reduction)
**Meaning:** Fixed-order/tree reductions guaranteeing run-independent sums across thread/process counts.
**Usage:** "Deterministic reduction made the checksum identical at any rank count."
**Related:** pairwise summation, compensated summation, OpenMP/MPI reductions, reproducibility
**Plain:** Adding up results from many parallel workers in a fixed order, so the total comes out identical no matter how many workers were used.
**Simple:** Friends add up a bill, each rounding their part. However many help, parts are always combined in seating order, so the total never changes.

### non-deterministic algorithms (order-dependent parallelism)
**Meaning:** Parallel algorithms whose floating-point results vary with scheduling/partitioning.
**Usage:** "Non-deterministic reductions are fine if validation uses tolerances, not hashes."
**Related:** deterministic reduction, bitwise reproducibility, race conditions, tolerances
**Plain:** Parallel methods whose decimal results change slightly from run to run, because the order in which pieces are combined depends on how the work is split and scheduled.
**Simple:** Friends add up a bill, rounding each subtotal. Depending on who finishes first, the total comes out a cent different each time.

### seeds (random seeds, RNG state)
**Meaning:** Recorded initial states of random number generators making stochastic runs reproducible.
**Usage:** "Log the seed per ensemble member; unlogged seeds are unrepeatable science."
**Related:** reproducibility, Monte Carlo, RNG streams, provenance
**Plain:** The recorded starting value of a random number generator. Reusing the same seed produces the same “random” sequence, so a run involving chance can be repeated.
**Simple:** A game builds its world from a code word. Type the same code word on another device and you get the exact same map.

### RNG streams (parallel random number streams)
**Meaning:** Independent reproducible random sequences per worker/member ensuring statistical independence.
**Usage:** "Assign disjoint RNG streams per rank so runs don't correlate."
**Related:** seeds, Monte Carlo simulation, parallel RNG, reproducibility
**Plain:** Separate random number sequences, one per worker or run, that can each be repeated and don't overlap or influence each other.
**Simple:** Each player gets their own shuffled deck, so nobody's cards mirror anyone else's, and each shuffle can be repeated exactly.

### ensemble metadata (member descriptors)
**Meaning:** Per-member parameters, seeds, and configuration records describing ensemble composition.
**Usage:** "Ensemble metadata table lets us subset members by scheme choice later."
**Related:** ensemble runs, provenance, parameter sweeps, catalogues
**Plain:** Records for each member of a group of related simulation runs, listing its settings, random seed and configuration, describing how the group is made up.
**Simple:** A team roster lists each runner's start lane and training plan, so later you can pick out everyone who trained the same way.

### simulation database (run database concepts)
**Meaning:** Queryable stores indexing runs, parameters, and results across campaigns.
**Usage:** "The simulation database answered 'which runs used mesh B?' instantly."
**Related:** catalogues, provenance, run records, artefacts registries
**Plain:** A searchable store that indexes simulation runs with their settings and results across many projects, so questions about past runs can be answered quickly.
**Simple:** Instead of digging through boxes of old notebooks, you type “which bakes used rye flour?” and the list appears.

### results database / queryable outputs
**Meaning:** Structured extraction of quantities of interest per run enabling campaign-wide analysis.
**Usage:** "Query the results database rather than grepping a thousand log files."
**Related:** simulation database, post-processing, quantities of interest, pipelines
**Plain:** Pulling the key numbers out of each run into an organized table, so a whole set of runs can be analyzed together.
**Simple:** After each race you write every runner's finish time on one sheet, so you can compare all races without rereading each race report.

### quantity of interest (QoI)
**Meaning:** The specific output a study exists to predict (lift, peak stress, failure probability).
**Usage:** "Convergence is judged on the QoI, not on every field variable."
**Related:** verification, UQ, convergence studies, validation metrics
**Plain:** The specific result a study exists to predict, such as how much lift a wing makes, the highest stress in a part, or the chance of failure.
**Simple:** You test many things about a paper airplane, but the one number you really care about is how far it flies.

### post-processing pipeline (analysis pipeline)
**Meaning:** Scripted stages turning raw fields into figures, tables, and derived quantities.
**Usage:** "The post-processing pipeline regenerates every figure from raw fields."
**Related:** pipelines, provenance, derived products, reproducibility
**Plain:** A series of scripted steps that turns raw simulation results into figures, tables and calculated numbers.
**Simple:** Raw vacation footage goes in; the editing app trims it, adds captions, and makes a highlight reel and a photo collage.

### visualisation pipeline (rendering pipeline)
**Meaning:** Structured stages from fields through filters/rendering to images/animations for inspection.
**Usage:** "The visualisation pipeline renders slices on ingest for quick QC."
**Related:** in-situ visualisation, post-processing, HDF5, derived products
**Plain:** Ordered steps that take simulation data, filter it, and draw it into pictures or animations people can inspect.
**Simple:** Raw weather readings go in; the app picks your region, colors hot areas red, and plays a moving map.

### data sharing / open data release concepts
**Meaning:** Publishing datasets with licences, DOIs, and documentation for reuse beyond the project.
**Usage:** "Open data release after embargo satisfied the funder's mandate."
**Related:** FAIR data, repositories, licences, DOIs
**Plain:** Publishing data sets with a licence saying how they may be reused, a permanent ID, and documentation, so people outside the project can use them.
**Simple:** You post your bird-count spreadsheet online with a note saying anyone may use it, a permanent link, and a page explaining each column.

### embargo period (data embargo)
**Meaning:** Interval before public release during which producers retain exclusive access.
**Usage:** "Embargo lifts automatically two years after acquisition per policy."
**Related:** data sharing, repositories, policies, releases
**Plain:** A stretch of time before data is made public, during which the people who produced it keep exclusive access.
**Simple:** A studio holds a finished film for months. Only the crew can watch it until the public release date.

### access control (data access permissions, ACLs)
**Meaning:** Rules governing who may read/write datasets, balancing openness with privacy/security.
**Usage:** "Access control groups separate unpublished patient-derived data."
**Related:** repositories, compliance, sharing, security
**Plain:** Rules deciding who may read or change each data set, balancing openness against privacy and security.
**Simple:** In a shared photo album, family can add pictures, friends can only look, and strangers see nothing at all.

### de-identification / anonymisation (privacy-preserving data release)
**Meaning:** Removing/replacing identifying information before sharing human data.
**Usage:** "De-identification checks precede any external data release."
**Related:** access control, compliance, metadata, sharing
**Plain:** Removing or replacing information that could identify a person, like names or addresses, before sharing data about people.
**Simple:** Before sharing a class survey, the teacher blacks out every name and writes Student 1, Student 2, and so on instead.

### synthetic data (simulated/fake datasets)
**Meaning:** Artificial datasets mimicking real distributions for development/sharing without disclosure risk.
**Usage:** "Synthetic data let external teams develop against our schema safely."
**Related:** data sharing, privacy, test data, surrogates
**Plain:** Made-up data that copies the patterns of real data, used for building and sharing without revealing real people's information.
**Simple:** A game is tested with fake player profiles that have realistic ages and scores, so testers never see any real player's account.

### data citation (dataset citation practice)
**Meaning:** Formal referencing of datasets versions by PID/author/title/publisher/year norms.
**Usage:** "Data citation counts as a publication output in our reviews."
**Related:** DOIs, FAIR data, provenance, credit
**Plain:** Formally referencing a specific version of a data set, with its permanent ID, authors, title, publisher and year, much like citing a book.
**Simple:** At the end of your report you list the bird-count spreadsheet's authors, title, version, year and permanent link, just like a book.

### credit / attribution metadata (creator/contributor roles)
**Meaning:** Structured contributor roles (CRediT) and creators recorded for datasets/software.
**Usage:** "Attribution metadata lists the technician who collected the irreplaceable samples."
**Related:** metadata standards, citations, licences, provenance
**Plain:** Structured records of who created and contributed to a data set or software, and what role each person played.
**Simple:** A movie's end credits list who directed, who filmed and who edited, so everyone's part is on record.

### Matplotlib (pyplot)
**Meaning:** The standard Python plotting library for static, animated and interactive 2D charts, with a MATLAB-like pyplot interface and an object-oriented Figure/Axes API. Many other Python plotting tools build on it.
**Usage:** "Just dump the residuals with Matplotlib and save the figure as a PDF for the paper."
**Related:** NumPy, Jupyter notebook, data visualization, pandas
**Plain:** A popular free tool for the Python programming language that turns numbers into charts and graphs.
**Simple:** Like graph paper and coloured pens that draw the chart for you once you hand over the numbers.

### colormap (perceptually uniform colormap, viridis)
**Meaning:** A mapping from data values to colors in plots and visualizations. Perceptually uniform colormaps like viridis change brightness evenly and stay readable for colorblind viewers, while rainbow maps like jet create false features.
**Usage:** "Swap jet for viridis; the rainbow is inventing boundaries that aren't in the data."
**Related:** scientific visualization (ParaView, VisIt), data visualization, heatmap, accessibility
**Plain:** The color scale a chart uses to show numbers. A good one changes evenly, so the colors don't fake patterns that aren't there.
**Simple:** Like a weather map shading cooler to warmer, where every equal step in temperature looks like an equal color step.

### Conda (environment and package manager)
**Meaning:** A cross-language package and environment manager, popular in science, that installs prebuilt binaries including non-Python libraries such as compilers, BLAS and CUDA. Packages come from channels like conda-forge; mamba is a faster compatible client.
**Usage:** "Pin the environment in environment.yml so everyone gets the same conda-forge builds."
**Related:** Spack / EasyBuild (HPC package managers), virtual environment (build venv), lockfile (reproducible deps), package manager
**Plain:** A tool that installs scientific software and keeps separate setups for each project, so they don't interfere with each other.
**Simple:** Like separate labeled toolboxes for each hobby, so your painting supplies never get mixed with your fishing gear.

### R (statistical programming language)
**Meaning:** An open-source language and environment for statistics, data analysis and graphics, with a large package ecosystem on CRAN and tools like the tidyverse and ggplot2. It is widely used in research and biostatistics.
**Usage:** "The stats team prototypes the models in R, then we reimplement the scoring in the service."
**Related:** Julia (programming language), MATLAB, data visualization, Jupyter notebook (notebook)
**Plain:** A free programming language made for statistics and drawing charts, popular with researchers and data analysts.
**Simple:** Like a calculator built for statisticians, with a huge library of ready-made methods and chart styles.

### scientific visualization (ParaView, VisIt)
**Meaning:** Turning simulation and measurement data into images and animations to understand it, using techniques like slicing, isosurfaces, volume rendering and streamlines. ParaView and VisIt are open-source tools that scale to huge parallel datasets.
**Usage:** "Load the .vtu files in ParaView and add a slice filter to see the vortex."
**Related:** VTK (Visualization Toolkit, .vtk / .vtu files), colormap (perceptually uniform colormap, viridis), marching cubes (isosurface extraction), in situ visualization
**Plain:** Making pictures and animations from scientific data so people can see patterns, like air flowing around a wing.
**Simple:** Like turning a spreadsheet of weather readings into the animated storm map shown on TV.

### VTK (Visualization Toolkit, .vtk / .vtu files)
**Meaning:** An open-source library for 3D graphics, image processing and scientific visualization, underlying ParaView. Its file formats, legacy .vtk and XML .vtu/.vti, are common interchange formats for mesh and field data.
**Usage:** "Write the results as .vtu so we can open them in ParaView."
**Related:** scientific visualization (ParaView, VisIt), mesh / grid, HDF5 (Hierarchical Data Format 5), marching cubes (isosurface extraction)
**Plain:** Free software and file types used to turn simulation results into 3D pictures, widely shared between science tools.
**Simple:** Like a common photo format that every viewer app can open, but for 3D simulation results.

### bootstrap resampling (statistical bootstrapping)
**Meaning:** A statistical method that estimates the uncertainty of a statistic by repeatedly resampling the data with replacement and recomputing it, giving standard errors and confidence intervals without strong distribution assumptions.
**Usage:** "Bootstrap the benchmark runs to get a confidence interval on the speedup."
**Related:** confidence interval, Monte Carlo simulation, pseudo-random number generator (PRNG), standard error
**Plain:** A way to judge how certain a result is by redrawing many fake samples from your own data and seeing how much the answer changes.
**Simple:** Like re-drawing marbles from a jar, putting each back, many times to see how much the average color varies.

### FITS (Flexible Image Transport System)
**Meaning:** The standard astronomy file format for images, data cubes and tables, consisting of ASCII header units with keyword metadata followed by binary data. It is read with libraries such as CFITSIO and astropy.io.fits.
**Usage:** "The WCS keywords are in the FITS header, so astropy can map pixels to sky coordinates."
**Related:** HDF5 (Hierarchical Data Format 5), NetCDF (Network Common Data Form), metadata, GRIB (GRIdded Binary, meteorological data format)
**Plain:** The standard file type astronomers use to store telescope pictures and data tables, with readable notes at the start of each file.
**Simple:** Like a photo with a detailed label taped to the front saying where and when it was taken.

### GRIB (GRIdded Binary, meteorological data format)
**Meaning:** A compact binary format standardized by the World Meteorological Organization for gridded weather and climate data such as forecasts. GRIB1 and GRIB2 messages are read with tools like ecCodes, wgrib2 or cfgrib.
**Usage:** "Pull the GRIB2 forecast files and convert the fields we need to NetCDF."
**Related:** NetCDF (Network Common Data Form), HDF5 (Hierarchical Data Format 5), FITS (Flexible Image Transport System), compression
**Plain:** A compact file type weather services use worldwide to share forecast data laid out on a map grid.
**Simple:** Like a zipped bundle of weather maps that forecast offices worldwide can open with the same tool.

### Mersenne Twister / PCG / Philox (PRNG algorithms)
**Meaning:** Common pseudo-random number generators. Mersenne Twister (MT19937) has a huge period but large state; PCG is small, fast and statistically strong; Philox is counter-based, so any stream position can be computed independently, ideal for GPUs.
**Usage:** "Use Philox on the GPU so each thread derives its own stream from a counter, no shared state."
**Related:** pseudo-random number generator (PRNG), RNG streams (parallel random number streams), Monte Carlo simulation, seed
**Plain:** Well-known recipes computers use to produce long sequences of numbers that look random but can be repeated exactly.
**Simple:** Like a shuffling machine that always produces the same card order when started with the same setting.

### XDMF / Exodus II / CGNS (simulation mesh formats)
**Meaning:** File formats for storing simulation meshes and field results: XDMF pairs an XML description with HDF5 heavy data, Exodus II is a netCDF-based finite element format, and CGNS is the standard for CFD grids and solutions.
**Usage:** "Write the results as XDMF over HDF5 so ParaView can open each time step without a converter."
**Related:** HDF5, mesh generation, finite element method (FEM), computational fluid dynamics (CFD)
**Plain:** Standard file types that simulation programs use to save the shape they computed on (the mesh) and the results, so other tools can open them.
**Simple:** Like PDF for documents: a shared format so a simulation saved by one program can be opened and viewed by another.

### xarray (labelled multidimensional arrays)
**Meaning:** A Python library that adds named dimensions, coordinates and attributes to NumPy-like arrays, so data is selected by time or latitude instead of by index position. It reads NetCDF and Zarr and works with Dask for data larger than memory.
**Usage:** "With xarray it's just temp.sel(time='2024-07').mean('lon')."
**Related:** NetCDF, Zarr, NumPy, Dask / Ray
**Plain:** A tool for large tables with many directions, where each direction has a name. You ask for "July" instead of "column 7".
**Simple:** Drawers labelled "socks" and "shirts" instead of drawer 1 and drawer 2.

### JupyterHub (multi-user notebook server)
**Meaning:** A server that gives many users their own Jupyter sessions through the browser, on a shared machine, cluster or Kubernetes. Institutes use it so nobody has to install software or copy large datasets.
**Usage:** "Students log in to JupyterHub and get the course environment with the data already mounted."
**Related:** Jupyter notebook, interactive job, Open OnDemand, environment capture
**Plain:** A central service where many people can open their own calculation notebook in the browser, with everything already installed.
**Simple:** A school computer room, except that you can enter it from any browser.

### GeoTIFF (Cloud Optimized GeoTIFF, COG)
**Meaning:** A TIFF image format with embedded map projection and position, standard for satellite images and elevation data. The Cloud Optimized variant arranges tiles and overviews so clients can fetch just a part over HTTP.
**Usage:** "Serve the scenes as Cloud Optimized GeoTIFF and read only the tiles we need."
**Related:** coordinate systems / grid mapping, Zarr, chunking, object storage
**Plain:** An image file that also knows which place on Earth it shows.
**Simple:** A holiday photo with exact map coordinates written on the back of every corner.
