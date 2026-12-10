# base-docs-vision

The haicc platform's vision: the directions the work takes, not yet settled.

Kept so that decisions take them into account. Parts marked agreed (or
settled, decided) were agreed with the human; parts marked discussed
were discussed with the human; parts marked ours, proposed or open are
not agreed; a section's intro says whose its items are; the rest is
direction. Nothing here is built unless the packages' own documentation
says it is: what is built is documented where it is, and leaves the
vision.

## Links

- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Mycelium

Mycelium is the data repository concept (agreed): stream processing and
data change records first; XPath over it, logical apart from physical
("XPath"); AVRO the base layer of its data; the paradigms (objects,
documents, tables) built on top. The data repository plane and the
processing plane are a functional split on it ("The four planes").
A constant layer (agreed), no family in its modules' names
("Organisations"): a module's concern and its exposed handlers defined
and kept a constant. Its dependency tree a good design (agreed); Open:
that design, from today's imports: in code, `mycelium-avro` on
`mycelium-uri` (`mycelium-git` imports nothing of ours); in tests, among
them, the storage modules on `mycelium-value-json`, `mycelium-value` on
`mycelium-avro`, `mycelium-git` on `mycelium-uri`. The
request-processing items below: their place, "Request realms".

From the bottom:

- **Hypercore:** storage and replication. Hyperdrive, and the
  filesystems git engines run on, sit here.
- **mycelium-git:** objects, trees, checkpoints and the repository rules,
  over a backend contract with several engines. p2p-git on Hyperdrive is
  one of the main components. Git at the base layer, within mycelium
  (agreed).
- **AVRO:** objects become data structures, with schemas and typed values.
  From here up, a URI names a typed value, not stored bytes.
- **One type system, an encoding per storage** (agreed): the schema is
  the type; a document in git stays JSON, a record in a topic AVRO's
  binary, a table Parquet's columns, all typed by the same schema. A
  node's kind names its schema. The shapes JSON keeps to get there:
  `base-docs-avro`, "Data shapes". Built: the encoding
  (`mycelium-value-avro`), packages carrying their types, the schema
  registry as a component, the `avro` layer in every mrepo
  (`base-docs-avro`, "In a package"; "Type system"; `base-docs-haicc`,
  `boot`). Next: the kinds' schemas (a swarm's tree node, the `howtos`
  namespace, a lookup db entry, a trace), documents validated against
  their kind where they enter (`crud/create`); the `avro` package: "Type
  system".
- **AVRO containers in p2p** (agreed): AVRO containers are likely good
  data containers to use in p2p. An AVRO object container file carries
  its schema with its records, compressed, in blocks: self-describing,
  as a bundle is. Proposed: a container of mycelium's own (beside
  `mycelium-container-document`), for sets that move between
  repositories (an export, a training set, a log's archived segment).
  Inside a topic, a record in AVRO's single-object encoding: the first
  build's (`mycelium-value-avro`); within the family a record is to name
  its type by URI, no fingerprint (`base-docs-avro`, "Fingerprints").
- **Kafka:** streaming and high-volume data: records and topics. On
  Hypercore, a partition is a core, an offset a block index; no central
  broker, its functions taken on by peers.
- **Topics from the ground up:** a Kafka record is the elementary data
  container (the data in its `value`, whose schema is the data's schema;
  metadata in its `headers`, the value's type named there; only the
  properties needed so far). Data
  lives in topics in Kafka's sense, single-partition to start, with
  Kafka's functionality and names, built basic and evolving into
  mycelium's p2p Kafka; state is built from topics, never written
  directly (`mycelium-topic`).
- **Data change records, not events** (agreed): what streams is a record
  of what changed in the data, immutable; data change records, for the
  emphasis, since events can be confusing, people mostly thinking of
  orchestration events rather than data change events. "Event" only
  where the data change is clear from its context, never for
  orchestration.
- **Data-driven processing** (agreed): processing is woken by data
  change records and by patterns in the data, never orchestrated from
  outside; the direction of `myctrans` ("Pipelines").
- **Lazy and functional** (agreed): a request is completed by its
  processing, not answered by a second message (built: one record around
  a request, its `returned` filled in); an `XPathRequest` is completed
  as it is read (built in part: its slices fetched as the reading
  crosses them); processing done just in time, when what it produces is
  asked for; a replica loading lazily what it reads ("Data is local").
  The request a functional piece of code: handed over and handed back
  completed, not asked and answered; the handing over and receiving back
  is the processing, from recipe to actual value.
- **One object, from its input to its output** (agreed): a general
  pattern: a piece of work is one object, made from its input and
  fulfilled by its processing into its output, its whole history in it;
  logged locally from it while it lives, kept as a log of it once
  complete. **The fulfilment request** (agreed): a pattern, in contrast
  to the usual request-response pattern, to be the standard pattern;
  new, alongside request and execute: a data structure of which a
  command or an XPath selector is a part, its result included, an
  internal part of it by lazy loading; one data structure passed around
  and given back. Built, so far: the request record (one record around a
  request, its `returned` filled in, its processing log in it); the
  `XPathRequest` (`base-docs-xpath`, "Single access point"). Decided,
  not built: handlers with one data structure for their input and their
  output, discussed with the handler mapping ("Type system").
- **Synchronous request processing, by full state preservation**
  (agreed): a request that needs another processed first keeps its whole
  state on its own branch of `request/execute`, the request it handed
  over linked there, and is processed again once that comes back
  completed; the runtime free meanwhile. Built for a command sent on and
  a job waited for; a pipeline's steps the same way ("Pipelines"). **A
  subrequest's output queued under its parent's id** (agreed): the
  parent exits once it has submitted, its state kept in `execute`, no
  output to the outbox yet; the parent's id its number (the number
  identifies the branch that holds the execute request/main pair, made
  to have a parent id context), the subrequest carrying it (`parent`);
  the subrequest's output, completed, queued in `pending` under the
  parent's id, its continuation, under an offset of its own there;
  execute continues the parent by the one rule its action declared
  (`processing.waiting.resume`: returned with the answer, or executed
  again with it); both, the subrequest's output and the parent, go to
  `done` in the end, the parent's completed form to its plane's outbox.
  A waiting request times out, the execute layer's housekeeping (not
  built). One pattern for every subrequest: a command sent on (its
  output back through the parent's inbox: the child completes, the
  completed request is picked up, wrapped if necessary, and pushed on
  the mrepo's inbox of the correct plane, by a runtime process listening
  on the outbox; built), a job (queued as its promise ends, handed to
  the runtime; built). For what is missing in the request's execution
  context, a subrequest; for what is missing in the internals, a wait in
  the function call: a type requested of the registry is internal,
  awaited, the request never seeing it. The mrepo waits meanwhile, one
  request at a time (a job's request for a type waits in the job, not
  the mrepo); parallel request threads later; waiting shows an mrepo
  never calls itself while dealing internally with a request.
- **Multi-paradigm data:** records in topics are the lower level,
  objects (files, documents, any git object) the higher, side by side in
  a repository; an object may be generated from a change log of records,
  or exist in its own right (mycelium's later layer; in `base` every
  datum inside an mrepo is a record: `base-docs-avro`, "`base` runs on
  data change records"). Built up as mycelium matures. **Records first,
  everywhere; documents as views** (agreed): every datum a topic of data
  change records, each its whole value, the data base layer of a
  mycelium mrepo; its current state the latest record (by key, where a
  topic holds many), read for settings and the like; a document, where
  one is wanted, a view of its latest record, built from the topic.
  Built for the `runtime` layer: its identity and service state topics,
  a setting its topic's latest record, its hooks files typed by their
  folder's variant. Not built: `main`'s data and the other layers' files
  are documents today, each brought over as its package is (next).
- **The `base` family works from the data change records; a later family
  from the data** (agreed): in `base`, a datum is read at the records
  level, a setting its latest record; no view is built from the records.
  The data built from its change records is mycelium's, later, and the
  platform's system data moves to that higher layer then. The data in
  motion layer now is the platform implementation's bootstrapping.
- **Tables in Parquet files** (agreed, for the model work; a mycelium
  pattern to be implemented): record data read as a table (a training or
  evaluation set, analytics over logs) in columnar Parquet files. The
  topic stays the source: a table is materialised from a topic up to an
  offset, as Confluent's Tableflow materialises Kafka topics as Iceberg
  tables (Iceberg: a table a series of snapshots, each a manifest of its
  Parquet files, read as it was at any snapshot). On mycelium
  (proposed): the Parquet files objects in a repository, a snapshot a
  commit with its manifest and the offsets it was taken up to, the
  schema AVRO's carried into Parquet's.

`mycelium-uri` and `mycelium-xpath` are the shared vocabulary across its
four layers (Hypercore, `mycelium-git`, AVRO, Kafka). On top sit the
**repository paradigms**: the dev env, the test-run instance, the
module repository, data instance repositories. Each is its own set of
rules and capabilities; the request flow, deploy, publish and sync
belong to the paradigms that use them.

## The four planes

New, embryonic, developing (agreed):

- **Administration**: managing the system, its installs, mrepos,
  swarms and their lifecycle; haicc's own (`haiccing`), the platform
  being built out now.
- **The data repository**: the repository's internal functionality,
  data validated, merged and committed (`myctral`, "Distributed
  applications").
- **Processing**: data transformation, pipelines run, driven by data
  change records (`myctrans`, "Pipelines").
- **Two planes on Mycelium**: the two planes, organisations, a
  functional split: data repository internal functionality and data
  transformation functionality; both built on the Mycelium concept
  ("Mycelium"); their organisations public, their development to start
  in due course.
- **Interaction**: the boundary with people, agents and other systems
  (`splectral`, SPLectral).
- **Each its own**: its packages, its server, its request plane (a
  plane of its own over the one processing core: "Request realms"). The three platforms of
  `base-docs-haicc`, "Platforms", with administration beside them.

## Type system

AVRO as the data contracts (agreed); built in part: `base-docs-avro`,
and the boot's part, `base-docs-haicc`, `boot`.

- **One name, avro** (agreed): the docs, the modules, the protocols, the
  layer.
- **The registry, a component**: `base-component-avro-registry`,
  standalone, its protocol `avro-registry` (built: `load`, `types`,
  `get`, ours to choose; `variants` and `versions` later); every core
  type across the source packages, as the docs are (agreed). Its module
  `mrepo-base-avro-registry`. **Its type data is in its `main`, its
  visible state** (agreed): a type at its URI there, a file while the
  file is its only asset, a folder of its own when it has more
  (versions). Its own `avro` layer is what every mrepo's is, its
  register of what it uses itself.
- **A fixture of every install**, the first deployed by the boot
  mrepo, at a fixed position, `local/avro-registry` (`base-docs-haicc`,
  "Terms", fixture).
- **No folder index in the store**: the first build kept the schemas
  by fingerprint in the install's store, written as packages were
  placed; nothing writes it any more (`base-docs-avro`, "The
  registry"). The registry's type data is its `main`'s.
- **The data side, a package**: `base-package-avro`, its protocol `avro`
  (`validate`, `read`, `write`, `is-like`), in every install, the
  registry its prerequisite (agreed). Its module `mrepo-base-avro`.
- **An `avro` layer in every mrepo**: its register, what is in use and
  where (agreed). Three base folders (agreed): `avro/registry/`, the
  link to the schema registry; `avro/types/<org>/<package>/<name>.avsc`,
  the types the mrepo holds; `avro/variants/<layer>/<folders>/`, a
  variant where it is in use, its folders mirroring the positions as
  they are addressed (agreed; `avro/variants/haicc/inbox`,
  `/haicc/outbox`, `/request/done`: the type in use there by its URI,
  `base-docs-avro`, "Data shapes"; built for the request layers: laid in
  by the runtime package's setup). Its types dynamic (agreed): filled as
  the mrepo works, from the registry, not laid out from its packages;
  nothing preloaded (`base-docs-package`, `mrepo/avro`, "Its types").
  Local to the machine, a cache (agreed), atomic not needed: never
  replicated, rebuilt from the registry.
- **A package that brings variants carries their type's package**
  (agreed): variants laid into the `avro` layer at deploy, by a
  package's setup; the package that declares their core type in that
  package's own list, so its install is whole on its own. Built for the
  first: the runtime package lays the request layers' variants, their
  type its own (`request`), so its list carries it; a package with a
  list lays its link to the registry; no package lays types. The
  structure check refuses variants from any other package until the
  first that needs them.
- **The registry, the authoritative point for schemas** (agreed): what
  an mrepo holds of types it was given by the registry; knowledge of
  type use and of variants is the registry's to gather, later.
- **The registry linked into it** (agreed), for system access: how an
  mrepo's own processing reaches the registry, from anywhere, without
  having it in its `main`, a missing type or any other registry query
  submitted through the link. Rolled out by a package's config, laid in
  as the mrepo is deployed; the same in every mrepo but the registry,
  whose package carries none (built in the working set's packages, the
  parked ones as they are brought over), the registry's position fixed.
  Built: the topic `avro/registry/link`, a laid record of the type
  `link` (its first, `avro/registry/link/first.json`), the URI it points
  to, asked through where a value is written by a type the mrepo does
  not hold (reading a value of such a type: not built yet).
- **A type asked of the registry by a request** (agreed, of a request,
  direct folder access, or a socket and later an RPC server: the first
  or the last, as it preserves functionality): to the registry's own
  action, `avro-registry/get`, through that link; the registry answers,
  checks and logs. Never direct folder access. Asked once a type an
  mrepo, kept in its `avro` layer, so its weight matters little; an RPC
  server in front of it later, the asker's two calls the same ("Request
  realms"). Its answer carries the schema as an attachment, its content
  as bytes (below), its type the registry's own
  `haiccing/base-component-avro-registry/schema` (`base-docs-avro`, "The
  platform gives correct contract information"; built: written by a
  fixed writer, read by a fixed reader, nothing preloaded).
- **A type's schema cached for good**: within the family its URI names
  one schema, never changed under it; asked of the registry once, kept
  in the mrepo's `avro` layer (`base-docs-package`, `mrepo/avro`).
- **Nothing preloaded**: the bootstrapping structures fixed in code,
  checked at build time (`base-docs-avro`, "Build time and runtime
  apart"; `base-docs-package`, `mrepo/avro`, "Its types").
- **The modules**: `mycelium-avro`, the schema concern only, whatever
  the encoding (types, names, fingerprints, validation, is and is-like,
  logical types; JSON kept in AVRO's shapes is typed by them too): it
  encodes nothing. `mycelium-value`, the simple value transformations
  (agreed): a value to bytes and back by a handler, an extension, an
  encode and a decode, what a storage container is given; JSON, and
  AVRO's binary by a type, plain within the family, its fingerprint in
  front where bytes cross between families (`base-docs-avro`,
  "Fingerprints"). A module of its own only for a transformation that
  brings its own machinery (Parquet, an AVRO container file). Not a
  module a value type (agreed): `mycelium-value-json` and the first
  build's `mycelium-value-avro` go into it as what uses them is brought
  over (`mycelium-value-avro` removed instead with SPLectral's stage 1,
  decided, its last active user gone; not built). The storage containers
  the same way (agreed): one `mycelium-container` for the simple ones, a
  folder of documents and a stream of records, each given a handler;
  `mycelium-container-document` holds both today and is renamed into it
  when the request history moves to AVRO containers, not before; a
  container that brings its own machinery (an AVRO container file, a
  bundle) a module of its own.
- **Replicated**: on a swarm, the registry at the master, replicated to
  the peers; a peer also from its sources, and a swarm managed by a
  local host replicating even its master from the host (these flows to
  be discussed later). The replicating mode cascaded down from the
  installing manager (agreed), by triggering a "replicated installer"
  boot on deploy.
- **The variant name always present**, as the in-use indicator, even if
  the schema is the same as the base type (agreed); a variant with the
  base's schema is not declared, it is derived.
- **Writers and readers**: a writer writes under its unit's name; a
  position reads under its own.
- **Who declares what**: the runtime package the envelope, the request
  and the attachment, each package what it keeps and what its actions
  attach, the registry component its own entry: a type declared by the
  package that owns its contract, never moved. Open: the constant
  layers' contracts, their record types `base` types today
  (`haiccing/base-package-runtime/request/stream/record`;
  `haiccing/base-package-runtime/xpath-request`: "XPath", "XPath a
  package of its own").
- **The checks**: in each package's own test, its `types/` valid AVRO,
  following "Data shapes", a `doc` everywhere; across the family, in the
  code check, each core type declared by one package only, every
  variant reading as its base ("is").
- **Typed where they enter**: documents validated against their kind
  (`crud/create`); a query predicate, `is-like`.
- **The object container file** (its schema inside), for sets that move
  between repositories; inside a topic, the single-object encoding.
- **The record a container, its value of the type it names** (agreed):
  topic, key, offset, timestamp, headers; the value any data structure,
  its type named in the record's headers (`valueType`, a declared type's
  internal URI), the topic's variant naming what every record there is;
  typed apart from the container. A request is the value type of the
  request streams.
- **The request, four parts** (agreed): the command line as typed, to be
  parsed and often used; the structured form, still very generic; the
  processing metadata (metrics, auditing, all sorts); what is returned,
  potentially. Its design in discussion, an important piece of work,
  taken carefully, in no hurry.
- **Natural language first, structure where it is operationally
  necessary** (agreed): natural language is the default, structure earns
  its place; what is acted on exactly is structured (an identifier
  passed on, a status branched on, an address, a number aggregated, who
  asked); what was asked, what happened, why it failed and what to do
  next are said, written so they parse: the outcome first, a fact a
  line, names exact. The criteria: `base-docs-avro`, "Structure or
  language".
- **Returned data, an attachment structure** (agreed): a message,
  natural language; data attached where the data is the product, each
  attachment naming its type.
- **Self-contained levels, the wrapper the transport** (agreed): the
  envelope says one leg of a record's way and nothing of what its value
  means; the request carries what is its own, who it is from and to,
  where its answer goes; neither leans on the other.
- **A record's headers, a tree** (agreed): over time a header tree
  structure with metadata leaves; settled as a map of JSON values, each
  of the declared subtype of `json` its key names, keyed by that
  subtype's variant name, the key a type name so a handler can be mapped
  to it: `valueType` built; journey metadata a header of its own type,
  later.
- **AVRO, JS and JSON, the same structure** (agreed): every field of a
  concrete type, so a request can be stored in AVRO; AVRO has no any,
  and none is wanted: JSON only as a JSON encapsulated type, the base
  `json` (a value's JSON text in AVRO, the value itself in JSON and
  memory, the first build's form kept), its content typed by a declared
  subtype (`base-docs-avro`, "Data shapes"); built for the headers.
- **The schema set as the structure loads** (agreed): the `avro` layer
  and the registry hold the types, a topic's variant its structure; a
  record names its value's type by URI, an attachment its content's
  (`base-docs-avro`, "Data in motion is fully self-contained"; built,
  the record's in its headers).
- **Structure as data** (agreed): a folder's structure a declared type,
  its variant at its position naming it (a topic, a node's kind, a link,
  a layer); the variants the mapping between logical and physical
  ("XPath"); handlers: the items below. Built: the variants at the
  runtime package's positions, applied by XPath where it maps a query
  onto storage (`base-docs-xpath`, "Structure at a medium transition");
  the handler mapping, build side: `base-docs-package`, "Handler
  mapping".
- **AVRO, several concerns** (agreed): the general profile (types,
  names, data shapes, fingerprints), on URI alone; the variants
  (below); the RPC server, to come ("Request realms").
- **A variant, one mechanism, two uses** (agreed): a variant at a
  position names a single type or a type mixture (a composition,
  `request/record`). Static: the structure there, the mapping between
  logical and physical ("XPath"; built: `avro/variants/<position>`).
  Dynamic: the same variant mapped to specific functionality, and that
  to a handler, a function that operates on that data structure;
  expected to matter more than the static side.
- **A functional mapping is not a type** (agreed): it maps a type onto
  functionality; the types' rules (`base-docs-avro`, "Core types") do
  not apply to it. Named in its package's namespace, apart from the
  types by its first level ("Packages"):
  `<org>/<package>/handlers/<function>/<input type>`
  (`haiccing/base-package-service/handlers/initialise/request`), the
  input type last, its last segment that type's short name; the
  runtime's, not a package's action record (`base-docs-package`,
  "Handler mapping").
- **Short names**: Open: whether a variant at a position, a type or a
  mixture of types used there, follows the types' rule
  (`base-docs-avro`, "Every type and subtype unique by its name").
- **One exposing package** (agreed): a module's mappings are exposed
  within one package, the one that exposes the module, its protocols
  together of one overall concern; a mapping's record names the code that runs, a
  module's function (`<org>/<module>/<function>`), so a function moved
  to another module changes its record, not its name. Other packages
  may carry the module as a dependency, not as functionality they
  expose. Open: whether the exposing package is the module's
  `principal` (`base-docs-package`, `principal`).
- **The link between modules and packages, explicit** (agreed): the
  package says what (its types, the variants it defines), the modules
  (`pear-full-square`) how (their functions); the mappings link the
  two, where `package.json`'s `modules` and `principal` and
  `protocol.js`'s wiring leave it implicit today.
- **Gathered at deploy, run in its package** (agreed): the mappings of
  the packages in a deployable package's list put together at deploy,
  one list, made available to the runtime; each handler runs in its
  exposing package's context, on that package's dependencies (its
  bundle, its copies of the modules), so packages signed off for the
  functionality they expose share no dependencies (`base-docs-hdlc`,
  "Single concern", "Shared in development, copied into packages"). One
  of two stages; the other, the registry's at build time ("In `handlers/`",
  below).
- **Internal functionality** (agreed): code modules expose mappings, a
  function mapped on its input data structure, its output said for
  information; together, the internal functionality. Chaining handlers
  checks compatibility: a handler's required input against the data
  structure it is sourced from.
- **External functionality** (agreed): protocol actions mapped onto
  functional mappings, and those onto handlers; these mappings are the
  external functionality, in planes: `haicc`, `splectral`, `myctral`,
  `myctrans` ("The four planes", "Request realms").
- **Resolved along the name** (proposed): a mapping found by its URI,
  exact; a URI with none of its own falls back to its base's, a
  variant's level dropped, so a variant needs one only where its
  handling differs; a composed name by its outermost structure
  (`request/stream/record` by the stream's record's handler, given its
  inner type).
- **Designed with XPath's mapping** (proposed): the handler mapping and
  the mapping applying the variants ("XPath") designed together, not
  one after the other.
- **Data type and handler apart** (discussed): a position registers its
  data type, its variant, and a handler only where there is one (a
  folder like the inbox, its watcher invoking it on new records); kept
  apart: XPath's mapping applies the variant alone, a position may have
  more than one reactor, a handler's input is checked against the
  position's type.
- **The `handlers` and `api` layers** (discussed): a `handlers` layer,
  the function map as data (a mapping's URI to the code that runs it,
  its input data structure and its output), written by a commissioning
  step from the packages' declarations; an `api` layer, the protocol
  actions mapped onto the functional mappings with each action's config,
  written by the protocol protocol (`activate`, `deactivate`), today's
  `protocols` layer evolved; `avro` stays data structure.
- **Commission and activation**: Open: their order (proposed: the
  commission registers the handlers, then activates, the boot hook's
  activations moved into it); the bootstrap (what commissions and
  activates runs before its own registration: the runtime's own,
  hardcoded, a small fixed set); separate layers, or folders of one.
- **Concerns their own packages** (discussed): code concerns split into
  packages of their own with the handlers; the costs: lists grow, each
  package installable on its own, the runtime booting before any
  handler (what it needs to start, hardcoded), a package's protocols
  of one overall concern against a package of handlers with no commands (to
  decide), new repositories.
- **A grouping package** (discussed): a list, no code, no protocol, no
  mrepo of its own, injected in place where a list names it, never
  last; the tools expand it, a cycle refused; one level to start.
- **Meaning and code** (discussed): externally by meaning
  (`protocol/action`, a protocol the actions on one data object),
  internally by code (`<org>/<module>/<function>`); the `api` layer
  joins them at run time; packages split along meaning, not modules.
- **In `handlers/`** (agreed): the registry gathering a package's
  functional mappings from the sources, beside its action records
  (`base-docs-package`, "Handler mapping"),
  as it gathers types, and checking a chain's compatibility at build
  time (a handler's required input against what it is sourced from).
- **Module names as levels** (discussed): a module's name unpacked into
  URI levels in a mapping's record (`mrepo-base-request` as
  `base/mrepo/request`), more meaningful as a target. The order and the
  family: "Organisations". Open: what a hyphen means, and the levels,
  with the cost of renaming.
- **The mapping's forms** (proposed): a position's handler on its
  variant's record (`{ type, handler }`) or a registration beside it; a
  mapping declared as an AVRO protocol's message (request, response); a
  package's `protocol.js`, which fuses each action's config with its
  function, split: an action to a mapping to a function, so a handler
  is invoked alike from a command, a folder's watcher or another
  handler.
- **Left open**: Open: how the registry holds and answers the mappings;
  how a functional mapping's name and an action record's, both under
  `handlers/`, are told apart; what is fixed in code meanwhile.
- **A type named, to be read** (agreed): by its URI, what is read and
  loaded by, unique within the family; its fingerprint for what crosses
  between families (`base-docs-avro`, "Fingerprints").
- **Natural language that maps to a schema**, a future vision (agreed):
  natural language that also maps to an AVRO schema, structure embedded
  in the natural language.
- **Across a family's boundary, import and export** (agreed): data from
  another family mapped and validated there.
- **An attachment embedded, a wrapper carrying its content as bytes**
  (agreed): one fixed type, the attachment: what it is, said; its
  content's type, by URI; its content, AVRO's binary of the value by
  that type; or where its value is, when it is not carried. A request is
  typed whole, nothing set aside; an mrepo that passes an answer on
  carries the bytes and needs nothing of the content's type. In JSON and
  in memory the bytes are base64 text, a logical type of the engine's,
  as a time is ISO 8601 text. Before: a side topic of `request/done` for
  the values; not built, the history's move to AVRO containers the place
  to take it up. A large attachment, pointed to and picked up by a
  continuation in the answer: later, when there is one.
- **A type's URI is unique** (agreed): unique within an install,
  fingerprints for evolutions over time and across installs; it names
  one schema there, the registry refusing another under it. So content
  as bytes is read by the type its URI names; the wrapper carries no
  fingerprint. Now: the URI unique within a family, a fingerprint for
  what crosses between families (`base-docs-avro`, "Data shapes",
  "Within a family the URI, across families the fingerprint"); a new
  version in the family a new type name, the fingerprint on the type.
- **Every type by a URI, AVRO's own too** (agreed): a primitive is named
  by a URI in a namespace of AVRO's own (`avro/string`), held by every
  mrepo without asking; an attachment's `type` is always a URI.
- **Encoding and decoding under the hood** (agreed): seamless, a
  standard transformation of the platform's own processing, more of that
  kind to come; an action hands over a value and is given a value, never
  bytes; what shows an answer to a reader converts it into a readable
  form as needed.
- **Checked at the boundary, trusted inside** (agreed): a check only at
  a boundary with an untrusted writer, another install (through an RPC
  server later); within an install nothing written is checked again
  where it is read, an answer an mrepo collects from another of its
  install taken as it is (`base-docs-avro`, "Internal is trusted";
  built: the inbox checks no type).
- **What is attached is not also said** (agreed, of a schema in the
  registry's answer): the message says what it is, the data is the
  attachment's.
- **A request sent on is linked, not copied** (agreed): it is in
  `request/done` elsewhere; its identity the mrepo's unique URI and its
  offset there, no guid; a trace through a chain, later, a leaf of the
  record's header tree.
- **XPath's queries logged in a structure of their own**, optionally
  (agreed): the physical log, back with xpath's own type when xpath is
  brought to the request. Decided: always written to start, a record an
  `XPathRequest` (`base-docs-xpath`, "Single access point"), built; a
  config to guard it, later.
- **Types made by an install**, later (agreed), for data research,
  greater AI autonomy, the system used to explore before making changes:
  two origins in the registry, from packages (collated, rebuilt on
  redeploy) and from the install (registered while it runs, kept); an
  existing core type's name a variant, named from its base
  (`base-docs-avro`, "Names"), a new name a core type in the install's
  own scope; promotion the HDLC path, into a package's `types/`, the old
  name an alias; nothing removed while data refers to it.

## XPath

Direction; what is built is `base-docs-xpath`'s.

- **Logical, mapped, physical** (agreed): XPath a constant layer, its
  interfaces clear between logical, structure mapping and physical; a
  logical query is pure XPath, on URI alone; the variants (AVRO) express
  the mapping between logical and physical, its fixed basis the whole of
  AVRO ("Type system", "AVRO, several concerns"), through which a
  logical query is transformed into a physical selection; neither the
  logical query nor the stored data reads them, the mapping applies
  them. `request/done/*`, logical; the variant at `request/done`, a
  topic of request records; the selection over its stored offset files,
  latest first.
- **The physical selection in XPath** (agreed): a design decision of
  the physical selector's implementation. Built within one medium, by
  pointer only (`base-docs-xpath`: "The node set", a batch a physical
  query; "Structure at a medium transition"; "Shortcuts", a link a
  chunk end). Direction: a logical query, mapped, becomes physical
  XPath chunks, one for each physical section it crosses (links,
  storage containers; documents and AVRO containers once logical
  selectors reach into them); another medium could map to another
  language (SQL).
- **XPath a package of its own** (agreed, when the handlers are
  mapped): `base-package-xpath`, the XPath modules' principal, the
  `xpath/log` layer and the `xpath-request` type moving with it;
  `mycelium-avro` the same way to `base-package-avro` (proposed; "Type
  system", "The data side, a package").
- **In phases**: functions where they can be done efficiently (agreed);
  what is not built in two phases (ours): phase 2, the fan-out over
  shortcuts ("Queries across links"), descendants, the union, `count()`,
  a bare position joined with something else; phase 3, the axes written
  out, the siblings after a node, a filter's path that crosses a
  shortcut, the other string, number and boolean functions; a node set
  in the system's order by default, a set order (a sort) on request,
  what depends on position repeatable only on a set order (ours, to
  confirm). Full coverage in steps: `base-docs-xpath`, "Standard only".
- **Physical mode** (`--flags physical`): dots in a name only in
  physical mode (agreed; `base-docs-uri`, "Names", as built, allows a
  file's extensions); Open: a logical name without its extension;
  hidden files visible, read-only, in physical mode (ours).

## P2P

Fetch and push are the outside world's way: a client reaches a server.
Inside P2P the same needs are met by subscription and replication. The
boundary is found, not assumed, once Hypercore is understood. Links over
copies follow naturally from the cluster: a peer holds links and loads
lazily what it reads.

- **P2P patterns, not always remote members** (agreed): the parts keep
  their contracts (requests, records, types) wherever they run;
  collocated on one server, what crosses between them goes the short way
  (in process, or by AVRO RPC, as the request realms foresee an RPC
  server in front of an inbox), compacted into one high performance
  unit; spread over a swarm, the p2p way. Where a part runs is a
  deployment's choice, not the design's: the aim is designs invariant to
  being highly remote or highly collocated, and it is the
  decentralisation that makes them so. Today one host already holds a
  swarm and its peers, a dispatch on one machine a drop into the peer's
  inbox folder; the compacting, AVRO RPC: not built.

## Connectivity

Research, not done: how peers reach each other beyond one network, each
option a probe, a phone on mobile data the hard case.

- **Direct holepunching** between peers over the public HyperDHT.
- **A home peer reachable from outside** (a public IP, a forwarded UDP
  port, dynamic DNS), a private bootstrap and a blind relay. Fails under
  CGNAT.
- **A cheap VPS** in the same role, when the home connection cannot be
  reached.
- **Cloudflare at the edges only**: Tunnel and Access for remote reach of
  a peer's UI, Durable Objects as a WebSocket rendezvous, R2 for backups.
  Cloudflare cannot host a peer: no UDP in Workers, no inbound UDP in
  Containers, Spectrum's UDP for Enterprise only.

Found so far: peers on one network connect directly; a private DHT needs
two persistent peers; a cloud session cannot reach the public DHT, so a
phone and a home peer are tested from a local machine.

## Private data

Every application needs it: private instance repositories, replicated
only between the owner's paired devices, encrypted, with an always-on
blind peer for availability. Research, not done:

- **Holepunch's building blocks** checked against their current
  documentation: keys and discovery keys, `encryptionKey`, the
  Corestore's primary key, Hyperswarm's firewall, Autobase, blind
  pairing, blind peers; where a device's primary key is kept (the OS
  keystore, from Bare?).
- **A probe**: a phone and a home peer paired into one encrypted
  instance repository, with a blind peer. Until storage is
  Holepunch-based throughout, git with encryption (age or sops) fills
  the gap.
- **A cloud session's private data**: how it gets what it needs, and
  whether an AI session can act as an operator.
- **Post-quantum readiness**: Holepunch's stack is classical (Ed25519,
  X25519), with no post-quantum plan found; symmetric encryption and
  hashing hold. The risk is harvest now, decrypt later on key exchange.
  By default keys move out of band (pairing by QR or locally). To check:
  whether sodium-native exposes libsodium 1.0.22's ML-KEM768 or X-Wing;
  a post-quantum handshake inside a Hyperswarm connection (the
  third-party `post-quantum-core` approach); WireGuard with an
  out-of-band preshared key, or Rosenpass, between one's own devices;
  SSH's hybrid ML-KEM for git; whether Bare's TLS negotiates
  X25519MLKEM768 for a peer's UI.

## Devices

A full peer on every device, the phone included: Bare in an app, or
Termux (a Termux probe agreed for later); a peer's git store and its
local UI on the phone; a real phone in the test loop, its execution data
read like any peer's.

## Values

Agreed: the data type, encodings and containers (compact-encoding the
envelope, AVRO the content; RPC on the replication connection); mycelium
repositories, the branch model and portable execution; the levels'
structure, Pear below HAICC.

## Cluster

- No npm inside P2P: a package comes in once, at the boundary, and then
  lives in P2P under its own identity, as a repository.
- A deployment links to packages (gitlinks or a manifest; on Hypercore a
  key and a commit) rather than containing them.
- A package repository holds the bytes; everything else holds links.
  Towards a single code repository: run repositories stay self-contained
  by holding links the cluster resolves, so kept runs get small.
- A seed peer starts from a plain base with the runtime (Bare) only; a
  self-contained bootstrap repository sets it up. It is the first
  always-on peer; later peers need only the bootstrap repository and its
  key.
- A cluster has a deployment repository, alive while the cluster runs:
  what it is, its peers, its state and its monitoring.

## Operators

Single-concern repositories: each does one step of a multistep process
and keeps the record of it. Input is a request, output its response on
`main`; the next one takes it in itself. Every step can be traced and
rerun on its own. The test-run instance was the first.

## Storage

Bundles are the transport between repositories outside replication:
self-contained, immutable, verifiable, shared by hash. Loose objects stay
the working store; deltas are an optimisation for later.

Where an mrepo's layers are kept (settled, not built):

- `main` on the Corestore is the external state; what is on the
  filesystem is the internal state.
- **Only `main` on the Corestore.** On disk, by default, every other
  layer, unless an exception is raised; at least the inbox and the
  outbox (the `haicc` plane's, `haicc/inbox` and `haicc/outbox`).
- Needed: a folder synced with the Corestore, both ways.
- The code does not follow the rule yet: under `p2p` storage it routes
  `runtime`, `packages` and `protocols` to the Corestore as well.

## Request realms

- **A request realm** (agreed): a plane over the one processing core
  (below, "One processing core"): its own inbox and outbox under its
  prefix, topics both, the processing and the history the core's.
  Managing the mrepo (deploy, service, crud) is the `haicc` plane's, the
  management plane; its boxes `haicc/inbox` and `haicc/outbox`.
- **A platform's traffic in the platform's realm** (agreed): SPLectral's
  exchange with a component (a page asked, the data it needs, the page
  answered), then `myctral`'s and `myctrans`'s: `<plane>/inbox`,
  `<plane>/outbox`, laid in by the platform's package as any layer is.
  Managing the mrepo stays the `haicc` plane's, as protocol actions.
- **Process separation**: a platform's traffic neither waits behind the
  mrepo's management nor holds it up; the scheduler's concern (below).
- **Encapsulation**: what is a plane's own is in its layers; its
  requests' history read apart by a query (below).
- **One pattern, written once**: every plane on the same mechanics: a
  record under its offset, dropped with the one drop method, read past
  a pointer, nothing removed, read with XPath as any topic. A platform
  does not write a request loop of its own.
- **One writer of the repository**: records are dropped into a plane's
  boxes; the runtime commits them, every plane's alike.
- **Non-local, seamlessly** (agreed): a plane's inbox and outbox are its
  whole interface: a record in, its offset the confirmation; its
  response out, under that offset. A sender uses two calls for it, to
  drop and to wait for the completed request, and nothing else of a
  plane. An RPC server in front of a plane takes the same record from
  elsewhere and answers from its outbox: the sender's calls the same,
  local or not.
- **One processing core, a scheduler in front, the planes at its
  boundary** (agreed): every plane (`haicc`, the management plane;
  SPLectral, `myctral`, `myctrans`) a full request/execute setup by
  using the one there is, so each scales with it: one `pending` queue,
  `execute`, `done`, untouched; a scheduler in front, the one step that
  admits into `pending`, reading every plane's inbox and deciding the
  order, the priorities and the flow (and, with parallel request
  threads, how many run); each plane its own inbox and outbox under its
  prefix (`haicc/inbox`, `haicc/outbox`; `splectral/inbox`,
  `splectral/outbox`), a request's completed form going to the outbox
  its `reply` names. The boxes are tied to their plane: a record's topic
  its plane's position, the same form for both (`/haicc/inbox`,
  `/haicc/outbox`); a `reply` an address, the asker's plane outbox by
  its URI (`/<uri>/haicc/outbox`), the outbox there written by the
  asker's own runtime (not built: every reply still goes to the
  answering mrepo's one outbox). Each plane's layers hold what is its
  own (its boxes, its state, its config), the core the processing: a
  plane's requests in the history read apart by a query on where they
  came from. Not built: the scheduler; SPLectral's exchange still a loop
  of its own. **The core, a constant layer** (agreed): request and
  execute, the explicit engine every plane runs on, not mycelium's
  concern; its interfaces the request streaming record and the data and
  metadata execution state layers (`base-docs-package`,
  `mrepo/execute/`); what changes is the infill: a request fulfilment
  channel on data in motion records, an interface into execute running
  on git. Open: the place of the request-processing items, in "Mycelium"
  today ("Lazy and functional", "One object", the fulfilment request
  with it, "Synchronous request processing"); an internal plane for the core,
  perhaps (the human's word).
- **A request's name by its plane, its number by the core** (agreed):
  its name `{ mrepo, layer, offset }`, the offset its plane's inbox gave
  it, its identity throughout, a sender's wait by it; its number given
  as it is admitted into `pending`, by the one admitter (the scheduler;
  until it is built, the runtime's intake), never repeated in the mrepo,
  kept by name in `pending` so it goes on after a restart; it names the
  execution branch holding the request and its `main` pair, and is the
  parent id a subrequest carries. A subrequest's answer comes back
  through the parent's plane inbox, its continuation (built;
  `base-docs-package`, `mrepo/request`, "The number", "Commands sent
  on").
- **Where it stands**: built, the management plane, `haicc`, on
  streaming layers over the one processing core, its boxes `haicc/inbox`
  and `haicc/outbox`, a request numbered as it is admitted, every sender
  through the two calls (`mrepo-base-request`: `drop`, `completed`).
  Next: with the log viewer redone, SPLectral's exchange with a
  component, today two folders beside its mrepo (a record by a GUID,
  removed once taken), made its plane; the runtime committing every
  plane's boxes. Decided (SPLectral brought over): a plane beside
  `haicc` declared by a package, read by the runtime's intake, behind
  the service's door; SPLectral's stage 2 (`base-package-splectral`,
  "Decided"). Not built: `myctral`'s and `myctrans`'s planes; the
  scheduler; the RPC server.


## Solutions

The naming (settled, not built):

- **A package** brings a protocol and its part of the mrepo structure.
- **More package kinds** (agreed): `protocol` the first named (one
  package, one protocol). Open: the package kinds' list, collected as
  each package is renamed.
- **A component** (`base-component-<name>`) delivers a service to the
  solution; the components are its physical view.
- **An application** (`base-application-<name>`) delivers user-facing
  functionality, a logical view within the solution: an mrepo on one or
  more components, one mrepo per component it spans, exclusive (a child
  mrepo, at `main/<application>/`) or shared (a section of the
  component's `main`, with its own protocols). The URI is the same
  either way. With several applications there are relationships between
  them.
- **A solution** (`base-solution-<name>`) is a number of applications and
  components, possibly across swarms.
- **Why it matters**: haicc can place deployments again, to satisfy the
  resources needed, with nothing changing for the application; with the
  replication p2p gives, a new install can come in as passive before the
  switch.

The boot, what is not built of it (agreed); what is built, its layers
and its stages, the senses of the word: `base-docs-haicc`, `boot`.

- **JSON at the boundary, with a schema**: a command reaches a runtime,
  and an mrepo another, as a JSON record in its inbox, typed by
  `request`, not checked against it where it is read (`base-docs-avro`,
  "Internal is trusted"); the `haicc` command sends the same and shows
  what is attached in a readable form. The request history in AVRO
  container files, their schema inside them.
- **The other fixtures**: the mrepo registry and the docs, fixtures as
  the schema registry is (`base-docs-haicc`, "Terms", fixture), each
  the usual packages and its own.
- **Not operational without the schema registry**: mrepos running go on
  with what they were given; a type not held is not resolved. An
  essential component.
- **Repaired by a rebuild**: no `service` in the registry component; its
  operational test failing, the boot deploys it afresh, its full load
  again. Nothing lost: what it holds is derived from the packages in the
  sources.
- **Operational tests in the boot's packages**: each run in the live
  install, what "booted" waits for, and what the boot asks when it must
  know whether to intervene, as a misbehaving schema registry would need
  boot intervention, being an essential component.
- **Folder first, an mrepo on top**, the mrepo registry's, put on top
  later in the boot process, switching from folder access mode to mrepo
  access mode: the folder the physical truth, the mrepo its index,
  rebuildable from it; a local mrepo found by its path in both modes.
  Not the schema registry's: its truth is the packages in the sources,
  its type data in its `main`. The mrepo registry: the install's
  `mrepos/` promoted to a component on top of it; `rns` not part of it,
  a swarm's.
- **`base-solution-boot`**: the solution that wraps it, the boot mrepo
  with its fixtures. A solution deployed after it (the workbench) links
  to the fixtures and deploys none.
- **Two modes**, a cold initial boot and a cold deployed boot: initial,
  an install's first, its folder data built from the sources; deployed,
  triggered by an installing manager on a deploy, its data from that
  manager, direct where local, replicated where remote. The deployed
  mode later.
- **Built with the avro work, step by step**, so loose ends like the
  howtos are cleared.

Open: how this application relates to the distributed application (a
haicc repository at the top deploying the three platforms, "Distributed
applications"), to be reconciled.

## Deployment

What haicc is for (agreed):

- **Its concern is deployment**, global, across swarms; also setting up
  and managing the bridges between swarms.
- **Two sides**: on the machine, an app that manages the downloads of
  the sources and installs from scratch; on the swarm's side, an mrepo.
- **Its commands are issued on the host**; what they reach beyond it is
  haicc's own concern.

Superseded since: that the haicc mrepo is the only one with the boot
protocol (the boot mrepo, the host and SPLectral all deploy), and the
web of haicc mrepos proxying into a peer's container (a peer in a
container is a pair: `base-docs-haicc`, "pair": a node pair, a node on
the host and one in the container, their responsibilities divided, not a
second install; a swarm deployed from a settings document, a template a
kind of member).

## Organisations

Agreed. The layers: the p2p and language substrate, mycelium the
repository layer, splectrum the language layer, haicc the project layer;
SPLectral for interaction alongside them. **One rule: engines (all code)
in `pear-full-square`; what is made with an engine in its layer's
organisation.** The organisation says what kind of thing it is. A
module is named as a package is, family, package kind, name: a
package's main module its package's name, where appropriate; the same
name in two organisations, the module auxiliary, the package deployable; `base`
kept in a name where the module may evolve in a breaking way (the
family: `base-docs-avro`, "The family"); the constant layers without a
family, mycelium's `mycelium-<concern>` ("Mycelium"); each module
renamed when its package is dealt with. Dependencies run one way:
everything depends on `pear-full-square`, which depends on nothing
outside itself. Open: these organisations, the one rule with them, to
change, not yet in stone, and where name resonance across organisations
makes sense; the name form of the constant layers outside mycelium,
XPath's (today `mycelium-xpath`, `mycelium-xpath-physical`,
`mrepo-base-xpath`) and the processing core's (today `mrepo-base-request`,
`mrepo-base-execute`).

- **SPLectrum's tool**: the language layer will have a tool of its own,
  its modules (engines) in `pear-full-square`; the `splectrum`
  organisation holds the language modules made with it.
- **`haiccing`: projects**, run with HAICC's tools. Demo projects first
  (`demo-liveness`, `demo-other-host`: a test cluster, a SPLectral install
  with its components, a scenario), deployed with `haicc-deployment` and
  `haicc-reconcile`. Where packages are built moves there only once the
  project tool can be used: today's places are manual collaboration, not
  structured by tooling, and stay where they are.

- **`pear-full-square`: the p2p infrastructure.** The p2p series, p2p-git,
  mycelium on the p2p layer, the peer and its managers, and the SPLectral
  platform's engine (`splectral-server`; the platform itself, made with
  it, is the haiccing package `base-package-splectral`).
- **`myctral`: data repositories** (agreed), the data pillar of a
  distributed application (below, "Distributed applications"): packages
  made with mycelium's engines that validate, merge and commit its data
  structures; the mycelium stack, built on the streaming layer, belongs
  here.
- **`myctrans`: data transformation** (agreed), the transformation
  pillar: packages that transform, prepare changes and manage the
  processing. Each of the two builds up the core packages of its area, a
  natural separation of concerns.
- **`splectral`: (interaction) components on the SPLectral platform**, completely
  agnostic of p2p: they work in the platform's abstract world (hosts,
  peers, resources by URI, activity), as mycelium works with the p2p
  layer's abstractions.
- **SPLectral, the future vision** (agreed): a platform for multiple
  functional components that are part of a solution. Approached step by
  step. First feedback towards it, from the local run of the demos: a
  solution (the demo app) as one tab with its own menu, its components
  as tabs inside it; time shown on every screen, not only the timeline.
- **`splectrum`: the language layer**: language modules, for building real applications on
  the mycelium p2p platform. What exists now as URI-expressed capabilities,
  together with AVRO (typed values named by URI), becomes a DSL platform:
  that is where splectrum lives.
- **Language, the SPLectrum way** (agreed): a protocol gives its generic
  action names their meaning within a single concern, the lowest level;
  meaning and sets of concepts above it, once enough of the platform is
  going; requirements in language translated into protocol actions, as a
  language is compiled, a pretty autonomous platform needed first. Not
  Mycelium's five languages (URI, XPath, AVRO, Git, Kafka), which are
  the data fabric's.
- **A computer architecture as a software platform on p2p** (agreed):
  what is built now is the hardware's equivalent (the data repository
  its memory, the runtime executing requests its processor, the
  protocols its machine language: ours, the mapping); SPLectrum the
  software's, when the platform is autonomous enough.
- **HAICC, human–AI creative collaboration (in `splectrum`)**: the
  eventual tool for the whole cycle: ideas discussed, designed, requested,
  implemented, validated, released and deployed, with the records and the
  repositories as its memory. It is what this repository's process does by
  hand, made explicit and runnable, stage by stage. Its first module is
  the deployment stage, `haicc-reconcile`:
  declare what a module needs, check it, make it so.
- **`p2p-propagate`**: later, a desired state (peer types and their
  configurations) carried across a swarm, each peer reconciling its part.

## Authority

The split of authority between the swarm (its configuration, on the
master) and the managers (the substrate: containers, networks, ...) is the
current default, and the one implemented. It will be configurable: the
human sees scenarios for other settings, for example a passive swarm whose
configuration a host manages (the swarm cannot manage itself), or an (IoT)
peer in a swarm where the peer or the swarm manages the OS. Not designed
further yet.

## Packages

Modules are used as packages: sets referenced as one unit (below
mycelium, `third-party` and ours, `p2p`; then `mycelium`; `splectral`;
`haicc`). Third-party
code comes in once, at the boundary, and is ours from then on. Projects
layer as cascading click and runs.

- **A package names its components by their path in it** (agreed): a
  component's URI is `<org>/<package>/<part>/<path>`, the first level
  the part of the package it is in (its folder: `types`, `handlers`,
  `howto`, `scripts`, ...), as a layer is the first level of an mrepo's
  URI: `haiccing/base-package-runtime/types/hook/script`,
  `haiccing/base-package-service/handlers/initialise/request`. Kinds
  side by side, no reserved word, their names disjoint by their first
  level. Built for a how-to's key (`<org>/<package>/howto/<name>`,
  `base-docs-haicc`, "Terms", namespace); not yet for a type's URI nor
  a script's name (each `<org>/<package>/<name>`). Brought together by
  the package specification when built (`base-docs-package`).

## Releases

- Pear (Holepunch's runtime and platform for p2p applications: staged,
  seeded and released from a `pear://` link) comes in when versions are
  fixed: released versions of SPLectral and the tools, run from a link.
  Until then, everything runs from the development tree.
- There is always a public component (Pear's platform, a first fetch), and
  air-gapping is possible: our swarms keep their own DHTs, and what is
  fetched once can be seeded on our own network.
- Peers keep getting their code by replication of the swarm's packages
  repository, inside the swarm: that is mycelium's, and becomes the
  capability store.


## Pipelines

Discussed: a direction for the distant horizon. Its items are the
human's unless marked proposed or open; those are not agreed. The
practicalities are designed when the work reaches it.

- **Pipelines kept with their data**: this pattern may become a general
  pattern, the pipelines that produce data associated with the data
  structures (mycelium repos) themselves; for later. Its first case: a
  how-to, an install on the workbench whose runner produces its report
  from its own records.

### The pipeline engine

A platform to run processing pipelines (as StreamSets does), our own, on
p2p, tied in with our request processing.

- **Built from core actions:** the protocols provide core actions; more
  complex processing is built from them, typically the output of one the
  input of the next. New functionality is tried out as a pipeline; a
  protocol package is created only where needed.
- **Run as requests:** each step is a request, executed completely on its
  own, so a pipeline runs asynchronously and in parallel. Which pipeline
  and which step is metadata on the record.
- **Its start:** one ordinary request, of a single type, the only one that
  can come from outside. It is rewritten with the pipeline and step
  identifiers and executed; every other request of the pipeline is
  internal.
- **Its state:** the pipeline's request branch, an execute branch of
  `main` named by the unique pipeline request id. A step merges into that
  branch at its end; the pipeline merges into `main` at its end, as one
  commit, the pipeline request's. The steps' history stays out of `main`.
  A plain request stays as it is (it could be seen as a pipeline of one
  step).
- **Its data:** what passes between steps is the record; larger data is
  on the pipeline's branch, referred to by URI. The pipeline cleans up as
  it runs, so that at merge time only the data that needs merging is
  there.
- **Errors:** handled by the pipeline's definition, for example diverting
  to an error handling path. What happens to the request branch after a
  failure is configuration: discarded, or kept for debugging.
- **Execution plans:** the rewrite is where a plan is made, fixed or on
  the fly.
- **Compiled:** a pipeline written in code, loaded and executed: for
  heavy processing, to gain speed; or for complex jobs over distributed
  remote data, where a plan optimised for the installation can be created
  (long-running batch processing).
- **Written** in a graphical UI or a scripted language. AVRO between the
  steps (schemas: an output checked against the next input).

Proposed, not agreed: the completion of a step places the next one, read
from the definition (no coordinator process); compiled code as a generated
protocol package; the pipeline taking the place of the composite actions
on the roadmap. Open: joins, parallel steps writing the same path, the
definition's format, the grain (a request costs several commits: a step
works on a batch, not on one record).

#### The core of `myctrans`

Agreed, with the distributed applications (below): the pipeline engine
is the core of `myctrans`, the transformation platform. A `myctrans`
component is a pipeline; the platform deploys pipelines and runs them,
as SPLectral deploys and runs interaction components. It revises "Its
state" and the end of a pipeline above: the pipeline's state is no
longer a branch of the data's `main`.

- **Why**: it offloads the pressure that would otherwise be on the
  commit pipeline of the data repository; it separates the concerns; and
  processing state held outside the data repository's request and
  execution framework is a lot easier to manage.
- **The two sides.** `myctrans`, the pipeline: steps built from core
  actions, its definition (the order, the error paths, the execution
  plan), its processing state. `myctral`, the data repository: it
  validates, merges and commits; it holds no pipeline's state and runs no
  pipeline's steps.
- **Its state, in the pipeline's own repository.** What the pipeline is
  working on (its progress, its intermediate results, larger data passed
  between steps by URI) lives in the `myctrans` component's mrepo, on its
  own request branch there, not in the data repository. The data
  repository's request pipeline sees one request per proposed change, not
  a request per step.
- **Its end, a proposal.** The last step proposes the prepared change to
  the data repository: puts and removes against the base commit the
  pipeline read. The repository validates, merges and commits it, or
  refuses and says why (its current commit with it).
- **A refusal is the pipeline's error path.** Its definition decides: read
  again at the repository's commit and prepare the change again, rework
  it, or report. The negotiation between the data repository and the
  processing component is this path.
- **One key, no repeats.** The pipeline's request id, which names its
  branch, keys its proposal: a proposal sent twice, after an answer lost,
  is recognised by the repository and applied once. Retries bounded by the
  definition.
- **Started by a request, or by a commit.** A pipeline is started by one
  request from outside (above, "Its start"), or it follows a data
  repository: each commit there, a change record, starts or feeds the
  pipelines that follow it. A commit in one repository thus starts the
  transformation that proposes changes to another: changes flow through an
  application with no coordinator, the completion of one step placing the
  next (proposed above) carried across repositories.
- **A follower keeps its own position** in the stream it follows, as every
  reader does (one writer, one reader), and takes a change record it has
  seen already as seen.
- **The grain**: a run takes a batch of change records, not one (a request
  costs several commits); the batch's size is the definition's.
- **Compiled pipelines**, for speed, as above: a generated `myctrans`
  package.

Open: how a pipeline subscribes to a repository's commits (the channel,
its transport); joins over two repositories (a pipeline reading both,
proposing to one); what a pipeline holds when its component is upgraded
active-passive (its processing state handed over, or rebuilt from the
stream).

### A database server

The pipeline engine is a necessity when mycelium is implemented as a
database server. A reading of how they meet, not designed: a query a
pipeline, its operators steps on the core actions (CRUD first); the
execution plan the query plan; the transaction a pipeline's proposal (a
snapshot of `main` read, one commit at the end by the data repository, a
refusal or the pipeline's state discarded a rollback: "The core of
`myctrans`"); AVRO the rows' schema.

### Data is local

- **Processing is over local stores**, which may be replicas of stores
  from elsewhere. Replicated lazily, such a store works as a cache: a
  block fetched on first read, verified, local from then on.
- **Cache management with a TTL** can be a process on it. Hypercore
  (11.39.6, the one pinned) has `clear` (blocks dropped, fetched again
  when read) and mark and sweep (`startMarking`, `sweep`: what was not
  read since is cleared); it keeps no time per block, so the TTL is ours:
  the period between sweeps, or our own record of use. Only replicas of
  others' cores are cleared, never our own. Open: a TTL per store or per
  source.
- **Applications are designed in local data terms:** a classical
  distributed application is logically one central application, and
  physically runs on each peer that has signed into it. To design per
  application: the order of writes (no single place where they arrive),
  global constraints, authority (who is accepted as a writer; every peer
  validating what it applies).
- **The atomic commits of `main` come in handy here:** a replica is seen
  only at commit boundaries; a commit is the unit of change, one per
  pipeline request, and names what it was based on; a pipeline reads one
  snapshot throughout. The atomicity is per peer: combining two peers'
  `main` is a merge whose rule is the application's.

### Overlays, and distributed transactions

A node can draw its data from several mrepos and hold local data beside
it: what is seen is the combination, an overlay; what is stored stays
apart, and a write goes to the local side only. (With the shortcuts
moved into `main`, a file beside the node's document.) For instance a
local layer adds processed documents to an input data structure while
keeping both separate.

**We can create distributed transactions with these overlays**. A
reading of how, not designed: every party writes its part of a
transaction into its own mrepo, an atomic commit there, tied to the
others by the request's key; nobody writes into another's data, so
nothing is locked. The overlay decides what is seen: the parts become
visible together once all of them are there (or once the one who started
it records that they are), and a transaction that is not completed is
simply never shown and can be cleared. It is the pipeline's request
branch, one commit at the end, across mrepos.

## Distributed applications

Discussed, from the SPLectral proof of concept: the direction
distributed applications on p2p take, and how the packages for each
responsibility are organised. Agreed as direction; the practicalities
are designed when the work reaches them.

- **Three pillars, haicc on top.** Three component types are enough:
  data, transformation, interaction. Each pillar is a platform with its
  standard packages in an organisation of its own: `myctral`, `myctrans`,
  `splectral`. haicc is one way of working across the three: the same
  commands and records, install and lifecycle, the registry, routing.
- **Interaction is the boundary with anything outside**: a person
  through a UI, an AI agent, another system, a device, a timer.
  SPLectral, the first platform, starts with components that issue
  commands through its server, the terminal's equivalent.
- **A central server and self-contained components.** The server
  installs a component and asks for its lifecycle with the same
  commands; once installed, a component runs on its own.
- **Single writer, single reader, both ways.** Each direction between
  the server and a component is one channel with one writer and one
  reader; each channel's transport is chosen for it alone (a folder, a
  Hypercore, an RPC stream), the forms over it unchanged.
- **Streaming applications.** They work on immutable data change
  records. The data repository (`myctral`) validates, merges and commits
  mycelium's data structures, immutable at their base; a commit updates
  the higher-level components built on them (mutable records and the
  like). `myctrans` components transform, prepare changes and manage the
  processing; they hold processing state, not data. A conflict is
  negotiated between the two: the repository refuses and says why, the
  component prepares the change again.
- **Upgrades are active-passive**: a new version deployed beside the
  old, switched to, rolled back by switching back; deploy and teardown,
  no upgrade in place.
- **An application is a haicc repository at the top** that deploys the
  three platforms; the platforms deploy the components. Realising it
  takes time.
- **A component, one package** (decided, SPLectral brought over): an
  ordinary package deployed from its list, its traffic on a plane its
  package defines, behind the service's door.
- **The pipeline engine is `myctrans`'s core** (agreed): a `myctrans`
  component a pipeline, its processing state in its own repository, its
  end a proposal to the data repository ("Pipelines", "The core of
  `myctrans`").

The order, not scheduled (each step designed before it is requested as a
phase; scheduled, it leaves the vision):

1. **SPLectral, the terminal equivalent**: components that issue
   commands through its server; the proof of concept's findings fixed.
2. **A component, one package**: deployed from its list, its traffic on
   its package's plane; one install shape for every platform (decided).
3. **`myctral`, its core**: a data repository that validates, merges and
   commits mycelium's data structures; the forms of a proposed change
   and of a refusal; the negotiation.
4. **`myctrans`, its core**: transformation that prepares changes and
   manages the processing.
5. **An application repository** deploying the three platforms.
6. **Distribution**: components as pairs in containers, then one
   Hypercore per channel direction for a component on another peer.


## Help and haici

Agreed. What was built of it: the static side as the `info` protocol (a
package's pages read by keywords), the how-tos as pages in the packages,
read with `info`; their direction, runnable how-tos, is
`base-docs-hdlc`'s ("Working demos"). Built too: the flag unit
(`mrepo-base-request`, `flags/`); dynamic help, `--flags help` on a
command answered by `help/annotate` where it would run
(`base-package-help`); feedback on a command, `--flags feedback <text>`
recorded by `haici/feedback` (`base-package-haici`), the request log its
store; both answered in natural language, the record with `--raw`. Both
parked with their packages for the schema migration; help brought over
again, in the runtime ring beside `info`, in every package's list for
now, a group package later; haici brought over again, a package of its
own beside help in every list: `feedback` answered in words, read back
with `haici/read`. The rest is direction.

- **Three kinds of help** (settled): static help, about the packages'
  composition, design and decisions, complete; dynamic help, a full
  command described in context; and the how-tos, very important: the
  entry point to scope an activity on the platform, what do you want to
  do plus how-to options.
- **Documentation kept distilled, hydrated for its install** (agreed):
  the documentation is kept distilled; a hydrator writes a defined set
  of it out in prose when it is mounted, for the install's lifetime
  only. Two purposes: a test of the documentation, a hydration making
  clear where it is not understood (hydrations compared, against earlier
  ones too, so evolution can be judged); and supporting documentation,
  for first-time users. A hydration can be coloured, the context it is
  written in: the documentation written out with a view to how-tos, for
  instance. Not built.
- **Dynamic help, a flag on whatever command, built in stages**
  (agreed): its facts from code, no agent in it. Stage 1, built: the
  command as understood, the door's answer here and now, its arguments,
  what it does, the command to run it, where to read more. Stage 2:
  where it stands (its position and layer, the mrepo answering, its
  service state) and what is offered there (decided: in the flag's
  answer a line each, what is offered by name, grouped by protocol; in
  the direct form each action's line and arguments; one position, a link
  said and not read across; read as the command would, logically;
  offered by the door's own rule). Stage 3: evolved positions, a query
  selecting several nodes, links, layers. In stages 2 and 3, `help
  <URI>` as a direct command, no command on it (for an xpath query only,
  for instance `help swarms/swarm-1/node[@status=down]`): what the URI
  selects, each position, what is offered there; a selection run dry
  before a command is put on it.
- **`haici`, human AI continuous improvement** (settled; its first
  actions, `feedback` and `read`, built): it starts from the request
  log, the one place that has all the information, parsed into its
  sections (metrics, warnings and errors, audit, the use of the
  protocols, what was asked of help and not found); learning simply
  first, sophistication built up. Its findings are rooted in the package
  they belong to, not where they were seen, and reach the packages that
  use it. Ours, proposed: `haici` proposes, a change goes through the
  development process, it never edits a package. Brought over in stages
  (agreed): first `feedback` back, the flag and the direct form, a
  package of its own in the runtime ring, every mrepo able to take
  feedback (feedback only needs reporting locally), read back where it
  was left (`haici/read`, from its `feedback` log entry: the smallest
  first piece of the loop); built (stage 1); then the loop, the request
  log read and its findings, each a design of its own.
- **Headless Claude** (settled): a user, a generator, and the filler of
  what is not built yet; generating dynamic how-to feedback; our setup
  is recursive and fractal. Ours, proposed: a generated how-to counts
  once a second headless Claude, given only the install and the
  activity, finds it and does it; an action documented and not coded run
  by headless Claude with its README as its contract, until code
  replaces it.

## Queries across links

XPath across linked mrepos (settled, not built; the first phase, inside
one mrepo, is `base-docs-xpath`):

- **Two scenarios**: juxtaposed, the local structure and a linked mrepo
  side by side, each its own stretch of the URI (`crud/read
  host/swarms/*`); stacked, several layers at one position, one on top
  of another (the overlays, "Pipelines").
- **The segmentation is haicc's**: a query that comes in is rewritten
  into a pipeline of `haicc` segments and node set merges; the rewrite
  made in each mrepo as the query arrives there, its shortcuts its own.
- **No cascading**: a linked mrepo answers with node sets already merged
  as far as its own links go; a caller merges one level only.
- **Single or multiple requests**: a query's plan run in one request or
  a step a request, depending on how long processing takes; the mode a
  configuration option, the first implementation measured to find where
  one becomes the other.
- **A plan of three step kinds** (ours): select, one segment inside one
  mrepo; filter, a node set made smaller; merge, node sets combined. A
  filter pushed down where juxtaposed, each mrepo filtering its own
  before it answers; run after the merge where stacked, the layer on
  top possibly changing what it reads.
- **Its questions**: Open: a query typed in a shell, its quoting; the
  stacked merge's rule (which layer is on top, a node replaced whole or
  combined); a command that is not a read, run at a selection; a hop
  that cannot be made; where the merge and the rewrite live; the plan
  recorded so a run can be repeated; a replica's read beside the hop.

## Agents

Discussed. Its items are the human's unless marked ours; those marked
ours are not agreed.

- **AI a component of the platform**: across the whole lifecycle, from a
  need to running software; outside, driving the platform as a user
  does; inside, a component of it, self-contained as every unit is, the
  documentation it works from inside the install with it.

- **The direction**: the beauty of haicc is that it will have custom
  help and howto tailored to each specific mrepo, so only what is there
  is seen, at the right version; perfect for agents' work.
- **What follows from it** (ours): an agent learns an mrepo the way a
  human does, from the mrepo itself: its help (what its packages offer,
  at their installed version) and its howto (how to do things there). It
  sees only what is there, so it cannot reach for what is absent, and the
  help cannot be stale, so it does not guess. Every step it takes is an
  ordinary request: gated, logged, audited, committed.
- **Tried** (the local machine): Claude Code headless, `claude -p`,
  allowed only the `haicc` command, asked what `.` and `host` hold. Told
  nothing but that `haicc --help` exists, it read `help/get` at each,
  then `crud/read`, and answered correctly: six turns, 24 seconds, no
  command tried that does not exist.
- **Two ways to run an agent** (discussed): Claude drives haicc from
  outside (`claude -p` with `haicc` its only tool: works today, on the
  human's subscription); or haicc starts the agent, a protocol of its
  own whose tools are the mrepo's protocols (to design). With a swarm,
  Claude runs on one peer and works from there.
- **Ties in with**: command help (the structured external API, the
  help flag answered in the request's context, AI enhanced help as its
  third stage) and HAICC, human–AI creative
  collaboration (above). The howto is new: not designed.

## Model shaping

Discussed. Its items are the human's unless marked ours; those marked
ours were put to the human, not agreed.

- **The direction**: smallish open models, tuned on specifics, that can
  surely be applied. The more AI autonomy the better. Small local models
  that take a set of specific tasks out of the main loop are very
  useful, and once there are p2p swarms these can run at a specific site
  on a specific platform but be used throughout the swarm. It should
  determine the roadmap's priorities.
- **The first: `hc` as haicc's operator** (agreed): a small model that
  turns an intention into `haicc` commands and continuation scripts,
  explains them, and works the help and the how-tos; exact on commands
  rather than broad. Its slots: `howto/plan` and `howto/explore` (not
  built), headless Claude their placeholder.
- **Shaping, not building** (ours): an open model's weights taken as
  they are, tuned (an adapter) for one task; what we own is the data,
  its lineage and the evaluation, not the training.
- **What mycelium brings** (ours): its aim fits the data side of it.
  - The raw material in topics, records with offsets: a slice of it
    ("up to offset N") is exact and can be taken again.
  - The examples typed (AVRO: an instruction and its answer, a
    preference, a trace of commands, an evaluation item), validated as
    they enter (`myctral`).
  - A set made by a pipeline (`myctrans`): filtered, deduplicated,
    scrubbed, formatted, split, a larger model's answers taken in where
    allowed; run again whenever its input moves.
  - Reviewed by a person in SPLectral: each choice a record.
  - A set released as a commit with its manifest and hashes; a model's
    record names the set, by commit and offsets, it was shaped on.
  - `haici` the loop: feedback on commands becomes candidate examples,
    the next adapter, new traces.
  - The runnable how-tos, each step with what it answers, an
    evaluation set as they are.
- **Placed in the swarm, used throughout it** (above): a model a
  component on the peer that has the platform for it (its GPU, its
  runtime), asked from any peer by a request; its weights and adapters
  objects on Hyperdrive, replicated. One base model, several small
  adapters, each a task.
- **Hardware, grown into**: no hurry, and platforms others discard can
  probably be worked with, so a good second-hand price may be had;
  evolved into, starting small and moving up gradually, the initial buys
  still taking part in the workload. What follows (ours): a swarm of
  unequal peers, each taking the work its hardware suits: an older GPU
  runs the small models and the evaluations, a bigger one, bought later,
  shapes them; a peer's capacity is part of what places a model on it.
- **Kept apart** (ours): the training itself, a job outside haicc's
  runtime (its own stack), given a frozen export of a set and giving
  back an adapter and its metrics as records; the evaluation items in
  their own topics, never in a training set; each record's consent and
  licence in its headers; a larger model as teacher only where its
  terms allow its answers to be trained on.

## Continuations

Said by the human, once a command could answer with a continuation (a
script to go on with, run by the terminal). Its items are the human's,
in plain words; nothing of it is designed.

- A continuation: since request state is kept, the system can write the
  next set of commands on the fly, tailored to the mrepo and the
  interacting user, executed at the user's end; it can also be driven
  internally, not through the inbox; possibly the heart of a JIT
  pipeline engine.
- On its reach: any command may return with a continuation, i.e. now
  continue executing this script; a bit like a JIT pipeline.
- What is built: a fixed script, shell calling `haicc`, answered by a
  deploy, run by the terminal with `sh`; nesting by a script's own
  deploys. Open from here: a continuation written on the fly from the
  request's state; one driven inside an mrepo, not through the inbox; a
  script used from elsewhere through the registry, added later, not now.
- Settled for base, to build with the solution install: one gateway, the
  inbox, every command submitted there; one language, shell calling
  `haicc`, for a component's scripts and its hooks; continuations in a
  request's response, run by the terminal; hooks run by the runtime as
  console commands; base operations protocols, custom versions scripts.

## Repository layers

Proposals on layers beyond `main`, never built:

  - A capability branch holds the installed modules: the code as deployed,
    as plain folders. Inside, code calls code directly; there is no
    catalogue.
  - A categorisation by capability URI belongs to external APIs, where a
    requester names what it wants and the name must be mapped to an
    implementation. It is deferred to that level, together with the
    local-scope overlay below.
  - Capability branches are named by purpose, not by library: a
    capability branch is a deployed environment holding the whole
    capability layer. The repository name already carries the phase.
  - Local scope is config, in its own overlay: `overlay/config`, by
    `main`'s paths, referring to capabilities by URI (deferred, with the
    categorisation, to the external API level).
  - A layer is *local* (a branch here), *imported* (fetched here with its
    history), or *virtual* (resolved from another repository at compose
    time, never stored here). Private config is a virtual layer from the
    private instance repository.

Development and deployment through capability branches, never built:

- The code is developed on `main` as data and deployed as a tree into a
  `capability/<purpose>` branch to operate.
- `capability/default` operates this repository's own functionality.
  `capability/test` is where development deploys and test runs, without
  touching `capability/default`. More test lanes, if needed, are further
  `capability/<purpose>` branches (e.g. `capability/test-isogit`).
- Promotion deploys the tree tested on `capability/test` into
  `capability/default`. The first deployment is a bootstrap by hand.
- Code is tested against every git backend; development may start on
  one (native git, the reference) and add the others.

## Open

- Execution branch prefix: `execute/<target>` (as here) or
  `execution/<target>`.

- Whether history may be rewritten to remove leaked data.
