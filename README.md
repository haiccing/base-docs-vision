# base-docs-vision

The haicc platform's vision: the directions the work takes, not yet settled.

Kept so that decisions take them into account. Parts were agreed with a
person and say so; the rest is direction. Nothing here is built unless
the packages' own documentation says it is: what is built is documented
where it is, and leaves the vision.

## Links

- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Mycelium

Mycelium is the data repository concept (the human, 2026-11-27:
"mycelium is the data repository concept, starting from stream
processing, data change records and XPath (logical/physical), AVRO as
base layer and with the multiple paradigms built on top of it"): stream
processing and data change records first; XPath over it, logical apart
from physical; AVRO the base layer of its data; the paradigms (objects,
documents, tables) built on top. The data repository plane and the
processing plane are a functional split on it ("The four planes").

From the bottom:

- **Hypercore:** storage and replication. Hyperdrive, and the
  filesystems git engines run on, sit here.
- **mycelium-git:** objects, trees, checkpoints and the repository rules,
  over a backend contract with several engines. p2p-git on Hyperdrive is
  one of the main components.
- **AVRO:** objects become data structures, with schemas and typed values.
  From here up, a URI names a typed value, not stored bytes.
- **One type system, an encoding per storage** (the team, 2026-11-21;
  the human: "those JSON document can then have their avro schema, no?"):
  the schema is the type; a document in git stays JSON, a record in a
  topic AVRO's binary, a table Parquet's columns, all typed by the same
  schema. A node's kind names its schema. The shapes JSON keeps to get
  there: `base-docs-avro`, "Data shapes". Built: the encoding
  (`mycelium-value-avro`), packages carrying their types, the schema
  registry as a component, the `avro` layer in every mrepo
  (`base-docs-avro`, "In a package"; "Type system", "Solutions"). Next:
  the kinds' schemas (a swarm's tree node, the `howtos` namespace, a lookup
  db entry, a trace), documents validated against their kind where they
  enter (`crud/create`); the `avro`
  package: "Type system".
- **AVRO containers in p2p** (the human: "I guess that AVRO containers
  will be good data containers to use in p2p."): an AVRO object
  container file carries its schema with its records, compressed, in
  blocks: self-describing, as a bundle is. Proposed: a container of
  mycelium's own (beside `mycelium-container-document`), for sets that
  move between repositories (an export, a training set, a log's
  archived segment). Inside a topic, a record in AVRO's single-object
  encoding: the first build's (`mycelium-value-avro`); within the
  family a record is to name its type by URI, no fingerprint
  (`base-docs-avro`, "Fingerprints").
- **Kafka:** streaming and high-volume data: records and topics. On
  Hypercore, a partition is a core, an offset a block index; no central
  broker, its functions taken on by peers.
- **Topics from the ground up:** a Kafka record is the elementary data
  container (the data in its `value`, whose schema is the data's schema;
  metadata in its `headers`; only the properties needed so far). Data
  lives in topics in Kafka's sense, single-partition to start, with
  Kafka's functionality and names, built basic and evolving into
  mycelium's p2p Kafka; state is built from topics, never written
  directly (`mycelium-topic`).
- **Data change records, not events** (the human, 2026-11-27: "events
  can be confusing, people mostly think of orchestration events rather
  than data change events. That is why I favour data change records,
  for the emphasis"): what streams is a record of what changed in the
  data, immutable. "Event" only where the data change is clear from
  its context (the human: "The use of the word events is ok if the
  context of data change is clear"), never for orchestration.
- **Data-driven processing** (the human, 2026-11-27: "data change
  events/records and data patterns, not orchestration"): processing is
  woken by data change records and by patterns in the data, never
  orchestrated from outside; the direction of `myctrans` ("Pipelines").
- **Lazy and functional** (the human, 2026-11-27: "just in time
  processing, data structures (like request now, and XPath later) that
  get completed through processing not 'responded to'. And there is the
  standard lazy replication of p2p"): a request is completed by its
  processing, not answered by a second message (built: one record
  around a request, its `returned` filled in); an XPath result is
  completed as it is read (built in part: its slices fetched as the
  reading crosses them); processing done just in time, when what it
  produces is asked for; a replica loading lazily what it reads
  ("Data is local"). The request a functional piece of code (the human,
  2026-11-28: "See the request as a functional piece of code and the
  handing it over and receiving it back as the processing - from
  'recipe' to actual value"): handed over and handed back completed,
  not asked and answered.
- **Synchronous request processing, by full state preservation** (the
  human, 2026-11-28: "we have natural 'synchronous request processing'
  by full state preservation of the main request --> this will become
  an important feature for pipelines for instance"): a request that
  needs another processed first keeps its whole state on its own
  branch of `request/execute`, the request it handed over linked
  there, and is processed again once that comes back completed; the
  runtime free meanwhile. Built for a command sent on and a job waited
  for; a pipeline's steps the same way ("Pipelines"). **A subrequest's
  output queued under its parent's id** (the human, 2026-11-29:
  "Waiting means execute request and main remain and no output to
  outbox yet"; "If subrequest output becomes a queued request under the
  parent id then the parent processing can exit on subrequest
  submission"): the parent exits once it has submitted, its state kept
  in `execute`; the parent's id its number (the human, 2026-11-29: "The
  request number was to identify the branch that holds the execute
  request/main pair. The number was created to have a parent id
  context"), the subrequest carrying it (`parent`); the subrequest's
  output, completed, queued in `pending` under the parent's id, its
  continuation, under an offset of its own there; execute continues the
  parent by the one rule its action declared (`processing.waiting.resume`:
  returned with the answer, or executed again with it); both, the
  subrequest's output and the parent, go to `done` in the end, the
  parent's completed form to its plane's outbox. A waiting request
  times out, the execute layer's housekeeping (not built). One pattern
  for every subrequest: a command sent on (its output back through the
  parent's inbox: the human, 2026-11-29: "the child completes, the
  completed request is picked up (wrapped if necessary) and pushed on
  the mrepos inbox (correct plane)"; "a runtime process to put it on the
  submrepo inbox, 'listening' on outbox"; built), a job (queued as its
  promise ends, handed to the runtime; built). For what is
  missing in the request's execution context, a subrequest; for what is
  missing in the internals, a wait in the function call (the human,
  2026-11-28: "For any missing piece in the request execution context,
  a subrequest is done. However for any missing piece in the internals
  it becomes a wait in a function call execution"): a type requested of
  the registry is internal, awaited, the request never seeing it. The
  mrepo waits meanwhile, one request at a time (a job's request for a
  type waits in the job, not the mrepo); parallel request
  threads later (the human: "Parallel request threads will be switched
  on at a later stage"); waiting shows an mrepo never calls itself
  while dealing internally with a request.
- **Multi-paradigm data:** records in topics are the lower level, objects
  (files, documents, any git object) the higher, side by side in a
  repository; an object may be generated from a change log of records,
  or exist in its own right. Built up as mycelium matures. **Records
  first, everywhere; documents as views** (the human, 2026-11-29: "for
  settings and the like the latest record must be read. The records are
  data change records (full detail). That is the data base layer of a
  mycelium mrepo"; "records first everywhere, documents as views"):
  every datum a topic of data change records, each its whole value; its
  current state the latest record (by key, where a topic holds many);
  a document, where one is wanted, a view of its latest record, built
  from the topic. Not built: `main`'s data and the layers' files are
  documents today, each brought over as its package is (next).
- **Tables in Parquet files** (the human, 2026-11-21, for the model
  work: "parquet files", "We should add it to the mycelium patterns to
  be implemented (I think confluent iceberg is using it)"): record data
  read as a table (a training or evaluation set, analytics over logs) in
  columnar Parquet files. The topic stays the source: a table is
  materialised from a topic up to an offset, as Confluent's Tableflow
  materialises Kafka topics as Iceberg tables (Iceberg: a table a series
  of snapshots, each a manifest of its Parquet files, read as it was at
  any snapshot). On mycelium (proposed): the Parquet files objects in a
  repository, a snapshot a commit with its manifest and the offsets it
  was taken up to, the schema AVRO's carried into Parquet's.

`mycelium-uri` and `mycelium-xpath` are the shared vocabulary across all
four. On top sit the **repository paradigms**: the dev env, the test-run
instance, the module repository, data instance repositories. Each is its
own set of rules and capabilities; the request flow, deploy, publish and
sync belong to the paradigms that use them.

## The four planes

New, embryonic, developing (the human, 2026-11-27: "It identifies 4
functional areas that each have their specific packages, server, and
request planes. This is embryonic, but developing"):

- **Administration**: managing the system, its installs, mrepos,
  swarms and their lifecycle; haicc's own (`haiccing`), the platform
  being built out now.
- **The data repository**: the repository's internal functionality,
  data validated, merged and committed (`myctral`, "Distributed
  applications").
- **Processing**: data transformation, pipelines run, driven by data
  change records (`myctrans`, "Pipelines").
- **Two planes on Mycelium** (the human: "The two planes -
  organisations - is a functional split: data repository internal
  functionality and data transformation functionality"): both built on
  the Mycelium concept ("Mycelium"); their organisations public, their
  development to start in due course.
- **Interaction**: the boundary with people, agents and other systems
  (`splectral`, SPLectral).
- **Each its own**: its packages, its server, its request plane (a
  plane of its own over the one processing core: "Request realms"). The three platforms of
  `base-docs-haicc`, "Platforms", with administration beside them.

## Type system

AVRO as the data contracts, agreed with the human (2026-11-25); built
in part: `base-docs-avro`, and the boot's part, "Solutions".

- **One name, avro** (the human: "I think it should be one name, schema
  or avro"): the docs, the modules, the protocols, the layer.
- **The registry, a component**: `base-component-avro-registry`,
  standalone, its protocol `avro-registry` (built: `load`, `types`,
  `get`, ours to choose: the human, 2026-11-27, "You decide what you
  need to do the schema enablement"; `variants` and `versions` later);
  every core type across the source
  packages, as the docs are (the human: "global registry is a registry
  across all source packages (same as docs)"). Its module
  `mrepo-base-avro-registry`. **Its type data is in its `main`, its
  visible state** (the human, 2026-11-27: "the schema registry holds
  the type data in main, it is its visible state"): a type at its URI
  there. Its own `avro` layer is what every mrepo's is, its register of
  what it uses itself.
- **A fixture of every install**, the first deployed by the boot
  mrepo, at a fixed position, `local/avro-registry` ("Solutions", the
  boot).
- **No folder index in the store**: the first build kept the schemas
  by fingerprint in the install's store, written as packages were
  placed; nothing writes it any more (`base-docs-avro`, "The
  registry"). The registry's type data is its `main`'s.
- **The data side, a package**: `base-package-avro`, its protocol `avro`
  (`validate`, `read`, `write`, `is-like`), in every install, the
  registry its prerequisite (the human: "the registry component is a
  prerequisite package to the avro package"). Its module
  `mrepo-base-avro`.
- **An `avro` layer in every mrepo**: its register, what is in use and
  where (the human: "we need a variant register to tell us what is 'in
  use', and it makes sense to have that per mrepo"; 2026-11-27: "the
  types and variants in use by the repo"). Three base folders (the
  human, 2026-11-27: "I propose three base folders: registry, types,
  variants. The types holds the type by org/package/type and the
  variants by [layer]/[folders] position"): `avro/registry/`, the link
  to the schema registry; `avro/types/<org>/<package>/<name>.avsc`, the
  types the mrepo holds; `avro/variants/<layer>/<folders>/`, a variant
  where it is in use, its folders mirroring the positions as they are
  addressed (the human, 2026-11-29: "variants would live at
  avro/variants/haicc/inbox and outbox"; `avro/variants/haicc/inbox`,
  `/haicc/outbox`, `/request/done`: the type in use
  there by its URI, `base-docs-avro`, "Data shapes"). Dynamic (the human: "that
  layer has to be dynamic"): filled as the mrepo works, from the
  registry, not laid out from its packages; the one exception the
  runtime's preload (`base-docs-package`, `mrepo/avro`, "Its types"). Local to the machine, a cache (the human: "local to
  the machine, atomic not needed I think because it is basically a cache
  layer"): never replicated, rebuilt from the registry.
- **A package that brings variants carries their type's package** (the
  human, 2026-11-28: "when a package includes variants (in the avro
  layer as part of the setup) then the package with the type
  declaration must be in the package list of its own install. (Even
  though it is a package that is normally included elsewhere)"):
  variants laid into the `avro` layer at deploy, by a package's setup;
  the package that declares their core type in that package's own list,
  so its install is whole on its own. Not built: today only the runtime
  package lays types into the layer, and a package with a list its link
  to the registry (the structure check refuses any other); variants
  with it when they are built.
- **The registry, the authoritative point for schemas** (the human,
  2026-11-27: "The schema registry will get additional responsibilities
  in future - like knowledge of type use, variants - so build it out as
  the authoritive point for schemas"): what an mrepo holds of types it
  was given by the registry; knowledge of type use and of variants is
  the registry's to gather, later.
- **The registry linked into it** (the human: "I propose to link the
  registry into the avro layer"), for system access (the human,
  2026-11-27: "system access here means internal processing business of
  the repo, and communicating where needed"; "the schema registry is
  linked into the avro layer so a missing type (or any other schema
  registry query) can be submitted through the link"): how an mrepo's
  own processing reaches the registry, from anywhere, without having it
  in its `main`. Rolled out by a package's config, laid in as the mrepo
  is deployed (the human: "I think a package config rolls out the
  link"; "Doesn't deploy create the mrepo layer config?"); the same in
  every mrepo but the registry, whose package carries none (the human,
  2026-11-28: "All other packages do"; built in the working set's
  packages, the parked ones as they are brought over), the registry's
  position fixed.
  Built (2026-11-28): `avro/registry/link.json`, the URI it points to,
  asked through where a value is written by a type the mrepo does not
  hold (reading a value of such a type: not built yet).
- **A type asked of the registry by a request** (the human,
  2026-11-27, of a request, direct folder access, or a socket and later
  an RPC server: "My preference would be first or last as it preserves
  'functionality'"): to the registry's own action, `avro-registry/get`,
  through that link; the registry answers, checks and logs. Never
  direct folder access. Asked once a type an mrepo, kept in its `avro`
  layer, so its weight matters little; an RPC server in front of it
  later, the asker's two calls the same ("Request realms"). Its answer
  carries the schema as an attachment, its content as bytes (below),
  its type the registry's own `haiccing/base-component-avro-registry/schema`
  (`base-docs-avro`, "The platform gives correct contract information";
  not built: today `avro/string`).
- **A type's schema cached for good**: within the family its URI names
  one schema, never changed under it; asked of the registry once, kept
  in the mrepo's `avro` layer ("Solutions", the boot).
- **The runtime's preload is not asked**: laid into the `avro` layer by
  the runtime package's setup at deploy (`base-docs-package`,
  `mrepo/avro`, "Its types").
- **The modules**: `mycelium-avro`, the schema concern only, whatever
  the encoding (types, names, fingerprints, validation, is and is-like,
  logical types; JSON kept in AVRO's shapes is typed by them too): it
  encodes nothing. `mycelium-value`, the simple value transformations
  (the human, 2026-11-27: "why not mycelium-value for the simple value
  transformation, and the more complex ones can have their own
  module?"): a value to bytes and back by a handler, an extension, an
  encode and a decode, what a storage container is given; JSON, and
  AVRO's binary by a type, plain within the family, its fingerprint in
  front where bytes cross between families (`base-docs-avro`,
  "Fingerprints"). A
  module of its own only for a transformation that brings its own
  machinery (Parquet, an AVRO container file). Not a module a value
  type (the human: "is it really necessary to have a module for each
  value type?"): `mycelium-value-json` and the first build's
  `mycelium-value-avro` go into it as what uses them is brought over.
  The storage containers the same way (the human, 2026-11-27: "simple
  ones together, complex ones in their own module"): one
  `mycelium-container` for the simple ones, a folder of documents and a
  stream of records, each given a handler; `mycelium-container-document`
  holds both today and is renamed into it when the request history
  moves to AVRO containers, not before; a container that brings its own
  machinery (an AVRO container file, a bundle) a module of its own.
- **Replicated**: on a swarm, the registry at the master, replicated to
  the peers; a peer also from its sources, and a swarm managed by a
  local host replicating even its master from the host (the human:
  "These flows can be discussed later"). The replicating mode cascaded
  down from the installing manager (the human: "by triggering a
  'replicated installer' boot on deploy").
- **The variant name always present**, as the in-use indicator (the
  human: "the variant name always plays part, as the in-use indicator,
  even if the schema is the same as the base type"); a variant with the
  base's schema is not declared, it is derived.
- **Writers and readers**: a writer writes under its unit's name; a
  position reads under its own.
- **A package self-contained, collated upward** (the human, 2026-11-21:
  "we need self-containment for the packages, so it needs to contain
  sufficient schema information"): its types sealed with it (built);
  collated by the schema registry, from the packages in the install's
  sources. An mrepo's own register is not collated from its packages at
  deploy (written so before): it is dynamic, filled from the registry,
  but for the runtime's preload.
- **Who declares what**: the runtime package the envelope, the request
  and the attachment, each package what it keeps and what its actions
  attach, the registry component its own entry: a type declared by the
  package that owns its contract, never moved.
- **The checks**: in each package's own test, its `types/` valid AVRO,
  following "Data shapes", a `doc` everywhere; across the family, in the
  code check, each core type declared by one package only, every
  variant reading as its base ("is").
- **Typed where they enter**: documents validated against their kind
  (`crud/create`); a query predicate, `is-like`.
- **The object container file** (its schema inside), for sets that move
  between repositories; inside a topic, the single-object encoding.
- **The record an envelope, its value the topic's** (the human,
  2026-11-26: "A value will never be just a request, could be any data
  structure. The schema for a kafka record is that way"): topic, key,
  offset, timestamp, headers; the value any data structure, its type its
  topic's, typed apart from the envelope. A request is the value type
  of the request streams.
- **The request, four parts** (the human: "A request has a commandline
  string version (to be parsed, and will often be used) and a structured
  schema, still very generic. And a request will get the request
  processing metadata and potentially returned data"): the command line
  as typed; the structured form; the processing metadata ("metrics,
  auditing, all sorts"); what is returned. Its design in discussion,
  taken carefully (the human: "Don't take no hurry over this. It is an
  important piece of work that should be done carefully").
- **Structure where it is operationally necessary, natural language
  where it is appropriate** (the human: "Structured data is necessary
  but don't push for it, use it where operationally necessary, and where
  natural language is appropriate"; "Natural language doesn't mean it
  isn't easily parsed"): what is acted on exactly is structured (an
  identifier passed on, a status branched on, an address, a number
  aggregated, who asked); what was asked, what happened, why it failed
  and what to do next are said, written so they parse: the outcome
  first, a fact a line, names exact.
- **Returned data, an attachment structure** (the human: "I am not
  convinced that the current returned data sits in a proper structure.
  Bear in mind there is going to be a lot of natural language. I think
  returned data should have some sort of 'attachment' structure"): a
  message, natural language; data attached where the data is the
  product, each attachment naming its type.
- **Self-contained levels, the wrapper the transport** (the human,
  2026-11-26: "The request to/from could be different from the wrapper.
  The kafka wrapper is the transport envelope. (think self-contained, no
  dependencies in a cascading stack)"): the envelope says one leg of a
  record's way and nothing of what its value means; the request carries
  what is its own, who it is from and to, where its answer goes; neither
  leans on the other.
- **A record's headers, a tree** (the human, 2026-11-26: "the header
  property of a kafka record will (over time) contain a header tree
  structure with metadata leafs. This will allow the storage of 'journey
  metadata' etc."): a map of texts today; its schema as a tree to be
  advised on when it is first used.
- **AVRO, JS and JSON, the same structure** (the human: "we have to use
  AVRO, JS and JSON compatible structures. That is important. So request
  could be stored in AVRO"): every field of a concrete type; AVRO has no
  any, and none is wanted: the first build's `json` type, a value's JSON
  text in a string, is not used.
- **The schema set as the structure loads** (the human: "The system we
  are building will set the schema as it loads the structure, that is
  the reason we are going with the schema registry and the avro layer"):
  the `avro` layer and the registry hold the types, a topic's variant
  its structure; a record names its value's type by URI, an attachment
  its content's (`base-docs-avro`, "Data in motion is fully
  self-contained"; the record's not built).
- **A type named, to be read** (the human: "Shouldn't you use a named
  natural language identifier as well then?"): by its URI, what is read
  and loaded by, unique within the family; its fingerprint for what
  crosses between families (`base-docs-avro`, "Fingerprints").
- **Natural language that maps to a schema**, a future vision (the
  human: "what I hope to do in future is have natural language that
  also maps to an AVRO schema, structure that is embedded in the natural
  language").
- **Across a family's boundary, import and export** (the human,
  2026-11-21: "A new family would mean import/export across a
  boundary"): data from another family mapped and validated there.
- **An attachment embedded, a wrapper carrying its content as bytes**
  (the human, 2026-11-27: "I think we should embed with an attachment
  wrapper type"; "what about a wrapper that gives the schema and the
  attachment itself as bytes, then no variant is necessary"): one fixed
  type, the attachment: what it is, said; its content's type, by URI;
  its content, AVRO's binary of the value by that type; or where its
  value is, when it is not carried. A request is typed whole,
  nothing set aside; an mrepo that passes an answer on carries the
  bytes and needs nothing of the content's type. In JSON and in memory
  the bytes are base64 text (the human: "and we probably want base64
  encoding"), a logical type of the engine's, as a time is ISO 8601
  text. Before, 2026-11-26: a side topic of `request/done` for the
  values ("Attachments are probably best catered for with a side topic
  of request done?"); not built, the history's move to AVRO containers
  the place to take it up. A large attachment, pointed to and picked
  up by a continuation in the answer (the human: "if the response has
  a continuation to pick up the attachment, wouldn't that work?"):
  later, when there is one.
- **A type's URI is unique** (the human, 2026-11-27:
  "the URI should be unique (within a specific install). We can do
  fingerprints for evolutions over time, and across different installs,
  but for a specific deployment the URI should be unique"): it names
  one schema there, the registry refusing another under it. So content
  as bytes is read by the type its URI names; the wrapper carries no
  fingerprint. Since (2026-11-29): the URI unique within a family, a
  fingerprint for what crosses between families (`base-docs-avro`,
  "Data shapes", "Within a family the URI, across families the
  fingerprint"); a new version in the family a new type name, the
  fingerprint on the type (the human, 2026-11-29: "New version in
  family=new type name"; "Fingerprint on type").
- **Every type by a URI, AVRO's own too** (the human, 2026-11-27:
  "Wouldn't we have an AVRO URI type?"): a primitive is named by a URI
  in a namespace of AVRO's own (`avro/string`), held by every mrepo
  without asking; an attachment's `type` is always a URI.
- **Encoding and decoding under the hood** (the human, 2026-11-27: "it
  should be 'under the hood', seamless. I think it is part of standard
  transformation. We'll have more of that kind coming. Command convert
  in readable from as needed"): a standard transformation of the
  platform's own processing; an action hands over a value and is given
  a value, never bytes; what shows an answer to a reader converts it
  into a readable form as needed.
- **Checked at the boundary, trusted inside** (the human, 2026-11-27:
  "why is a check needed, we are in a trusted environment"): a check
  only at a boundary with an untrusted writer, another install (through
  an RPC server later); within an install nothing written is checked
  again where it is read, an answer an mrepo collects from another of
  its install taken as it is (`base-docs-avro`, "Internal is trusted";
  not built: the inbox still checks, until variants are laid in, next).
- **What is attached is not also said** (the human, 2026-11-27, of a
  schema in the registry's answer: "it shouldn't have been in the
  response anyway"): the message says what it is, the data is the
  attachment's.
- **A request sent on is linked, not copied** (the human, 2026-11-26:
  "it is in request/done elsewhere and the info does not need to be
  duplicated, but request should be linked"): its identity the mrepo's
  unique URI and its offset there, no guid; a trace through a chain,
  later, a leaf of the record's header tree.
- **XPath's queries logged in a structure of their own**, optionally
  (the human, 2026-11-26): the physical log, back with xpath's own type
  when xpath is brought to the request.
- **Types made by an install**, later (the human, 2026-11-25: "data
  research, greater AI autonomy and the system is used to explore
  before making changes"): two origins in the registry, from packages
  (collated, rebuilt on redeploy) and from the install (registered
  while it runs, kept); an existing core type's name a variant, named
  from its base (`base-docs-avro`, "Names"; first written: namespaced
  on its creator), a new name a core type in the install's
  own scope; promotion the HDLC path, into a package's `types/`, the
  old name an alias; nothing removed while data refers to it.

## P2P

Fetch and push are the outside world's way: a client reaches a server.
Inside P2P the same needs are met by subscription and replication. The
boundary is found, not assumed, once Hypercore is understood. Links over
copies follow naturally from the cluster: a peer holds links and loads
lazily what it reads.

- **P2P patterns, not always remote members** (the human, 2026-11-28:
  "the design patterns that we use geared towards a p2p approach does
  not mean that everything always has to run on a swarm of remote
  members. It should be possible to collocate the parts of our design on
  a single server for instance and 'compact' it into a high performance
  unit. I think using e.g. AVRO rpc should help us with that"): the
  parts keep their contracts (requests, records, types) wherever they
  run; collocated on one server, what crosses between them goes the
  short way (in process, or by AVRO RPC, as the request realms foresee
  an RPC server in front of an inbox), compacted into one high
  performance unit; spread over a swarm, the p2p way. Where a part runs
  is a deployment's choice, not the design's: the aim is designs
  invariant to being highly remote or highly collocated, and it is the
  decentralisation that makes them so (the human: "the p2p direction
  has the aim to come up with designs that are invariant to being
  highly remote or highly collocated. And I think it is the
  decentralisation that does it"). Today one host already
  holds a swarm and its peers, a dispatch on one machine a drop into
  the peer's inbox folder; the compacting, AVRO RPC: not built.

## Connectivity

Research, not done (2026-10-26): how peers reach each other beyond one
network, each option a probe, a phone on mobile data the hard case.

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
blind peer for availability. Research, not done (2026-10-26):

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
  X25519), with no post-quantum plan found (2026-10-26); symmetric
  encryption and hashing hold. The risk is harvest now, decrypt later
  on key exchange. By default keys move out of band (pairing by QR or
  locally). To check: whether sodium-native exposes libsodium 1.0.22's
  ML-KEM768 or X-Wing; a post-quantum handshake inside a Hyperswarm
  connection (the third-party `post-quantum-core` approach); WireGuard
  with an out-of-band preshared key, or Rosenpass, between one's own
  devices; SSH's hybrid ML-KEM for git; whether Bare's TLS negotiates
  X25519MLKEM768 for a peer's UI.

## Devices

A full peer on every device, the phone included (2026-10-26): Bare in an
app, or Termux (a Termux probe agreed for later); a peer's git store and
its local UI on the phone; a real phone in the test loop, its execution
data read like any peer's.

## Values

Agreed with the human, 2026-11-08: the data type, encodings and
containers (compact-encoding the envelope, AVRO the content; RPC on the
replication connection); mycelium repositories, the branch model and
portable execution; the levels' structure, Pear below HAICC.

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

Where an mrepo's layers are kept (the human, 2026-11-12; settled, not
built):

- `main` on the Corestore is the external state; what is on the
  filesystem is the internal state.
- **Only `main` on the Corestore.** On disk, by default, every other
  layer, unless an exception is raised; at least the inbox and the
  outbox (the `haicc` plane's, `haicc/inbox` and `haicc/outbox`).
- Needed: a folder synced with the Corestore, both ways.
- The code does not follow the rule yet: under `p2p` storage it routes
  `runtime`, `packages` and `protocols` to the Corestore as well.

## Request realms

- **A request realm** (the human, 2026-11-24: "we can separate the
  'request realms', have encapsulation"): first written as a set of an
  mrepo's layers through which requests of one kind arrive, are
  processed and are answered, with its own consumer; now a plane over
  the one processing core (below, "One processing core"): its own inbox
  and outbox under its prefix, topics both, the processing and the
  history the core's. Managing the mrepo (deploy, service, crud) is the
  `haicc` plane's, the management plane; its boxes `haicc/inbox` and
  `haicc/outbox`.
- **A platform's traffic in the platform's realm** (the human: "I think
  the separate layer has merits in terms of 'process separation'. We
  have two more 'platforms' on the way myctrans and myctral for
  mycelium repo stuff. I am starting to think that we'd do better
  putting it in a layer."): SPLectral's exchange with a component (a
  page asked, the data it needs, the page answered), then `myctral`'s
  and `myctrans`'s: `<plane>/inbox`, `<plane>/outbox`, laid in by the
  platform's package as any layer is. Managing the mrepo stays the
  `haicc` plane's, as protocol actions.
- **Process separation**: a platform's traffic neither waits behind the
  mrepo's management nor holds it up; first written as a realm consumed
  by its own process, now the scheduler's (below).
- **Encapsulation**: what is a plane's own is in its layers; its
  requests' history read apart by a query (below).
- **One pattern, written once**: every plane on the same mechanics: a
  record under its offset, dropped with the one drop method, read past
  a pointer, nothing removed, read with XPath as any topic. A platform
  does not write a request loop of its own.
- **One writer of the repository**: records are dropped into a plane's
  boxes; the runtime commits them, every plane's alike.
- **Non-local, seamlessly** (the human: "these 'request realms' will
  probably get an rpc server in future so it becomes a pattern that can
  be seamlessly non-local"): a plane's inbox and outbox are its whole
  interface: a record in, its offset the confirmation; its response
  out, under that offset. A sender uses two calls for it, to drop and
  to wait for the completed request, and nothing else of a plane. An RPC server in
  front of a plane takes the same record from elsewhere and answers
  from its outbox: the sender's calls the same, local or not.
- **One processing core, a scheduler in front, the planes at its
  boundary** (the human, 2026-11-29: "we would have a single
  request/execute setup - single pending queue- but a scheduler in front
  of it to manage the flow of the request and prioritise and such. If
  that pattern works, then the core of processing stays untouched. The
  only thing we need to do is sorting the different planes out. And
  these would be different sets of inbox/outbox"; "The plane layers can
  then contain the plane specific information and we have proper
  separation of concerns"; "that means that the current inbox/outbox
  set must be moved to the haicc layer, and that we will have layers for
  each plane in future (splectral, myctral and myctrans)"): every plane
  (`haicc`, the management plane; SPLectral, `myctral`, `myctrans`) a full request/execute setup by using the one
  there is, so each scales with it: one `pending` queue, `execute`,
  `done`, untouched; a scheduler in front, the one step that admits
  into `pending`, reading every plane's inbox and deciding the order,
  the priorities and the flow (and, with parallel request threads, how
  many run); each plane its own inbox and outbox under its prefix
  (`haicc/inbox`, `haicc/outbox`; `splectral/inbox`,
  `splectral/outbox`), a request's completed form going to the outbox
  its `reply` names. The boxes are tied to their plane (the human,
  2026-11-29: "The inbox outbox are tied to a plane"): a record's topic
  its plane's position, the same form for both (`/haicc/inbox`,
  `/haicc/outbox`); a `reply` an address, the asker's plane outbox by
  its URI (`/<uri>/haicc/outbox`), the outbox there written by the
  asker's own runtime (not built: every reply still goes to the
  answering mrepo's one outbox). Each plane's layers hold what is its own (its
  boxes, its state, its config), the core the processing: a plane's
  requests in the history read apart by a query on where they came
  from. Not built: the scheduler; SPLectral's exchange still a loop of
  its own.
- **A request's name by its plane, its number by the core** (the human,
  2026-11-29: "keep the unique offset based name (with layer) for the
  request throughout. The request number was to identify the branch
  that holds the execute request/main pair. The number was created to
  have a parent id context. Separate concerns please"): its name
  `{ mrepo, layer, offset }`, the offset its plane's inbox gave it, its
  identity throughout, a sender's wait by it; its number given as it is
  admitted into `pending`, by the one admitter (the scheduler; until it
  is built, the runtime's intake), never repeated in the mrepo, kept by
  name in `pending` so it goes on after a restart; it names the
  execution branch holding the request and its `main` pair, and is the
  parent id a subrequest carries. A subrequest's answer comes back
  through the parent's plane inbox, its continuation (built,
  2026-11-29; `base-docs-package`, `mrepo/request`, "The number",
  "Commands sent on").
- **Where it stands**: built, the management plane, `haicc`, on
  streaming layers over the one processing core, its boxes `haicc/inbox`
  and `haicc/outbox` (2026-11-29), a request numbered as it is admitted,
  every sender through the two calls (`mrepo-base-request`: `drop`,
  `completed`). Next: with the log viewer redone, SPLectral's exchange with a
  component, today two folders beside its mrepo (a record by a GUID,
  removed once taken), made its plane; the runtime committing every
  plane's boxes. Not built: `myctral`'s and `myctrans`'s planes; the
  scheduler; the RPC server.


## Solutions

The naming (the human, 2026-11-12; settled, not built):

- **A package** brings a protocol and its part of the mrepo structure.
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

The boot, its sequence and its fixtures (the human, 2026-11-25 and
2026-11-26, reviewed 2026-11-27; built as far as "Built", below, says):

- **A proper boot-up sequence** (the human: "I like a proper boot up
  sequence"; as it stands after the collaborative reviews of the
  registry's step, 2026-11-27):
  1. the cold boot, the boot program: the work folder sorted, the
     packages fetched into the store, the boot mrepo built, its runtime
     started;
  2. the schema registry: deployed by the boot mrepo in the normal way,
     its commission its full load, loaded;
  3. the mrepo registry: deployed, on the install's `mrepos/`;
  4. the docs: deployed;
  5. booted: every fixture's operational test passed;
  6. a solution's install.
- **No skeleton** (the human, 2026-11-27: "Do we still need the
  skeleton? I don't think so"): a runtime holds its preload in its own
  package, so nothing has to be in place for the registry's
  runtime to start. Before that the sequence had a warm boot step that
  put the type data in place as folders and a skeleton schema registry
  at the registry's position, taken over at its deploy (2026-11-26 and
  earlier on 2026-11-27); both gone.
- **There is always bootstrapping** (the human, 2026-11-27: "the line
  in the vision is post boot / post runtime commissioning. There is
  always going to be bootstrapping"): the types a runtime preloads to
  bootstrap are the runtime package's to lay in, and it pushes them into
  the mrepo's `avro` layer by its config as the mrepo is deployed (the
  human: "I prefer that the runtime package pushes the types in the
  avro layer by config during deploy"; "by config means, as defined by
  the package: here the package has mrepo structure that is rolled out
  at deploy time"): files in the runtime package's `mrepo/avro/types/`,
  laid in as any of a package's structure is. Every mrepo, the boot's
  and the registry's the same. What it preloads, the exception it is,
  and the decisions on it: `base-docs-package`, `mrepo/avro`, "Its
  types"; no other package's types are laid in at deploy.
- **Types in the mrepo's `avro` layer** (the human, 2026-11-27: "don't
  forget the caching of types, in the avro layer of the mrepo (applies
  to all mrepos)"; "the types and variants in use by the repo"): a
  runtime takes the types it uses from its own layer; a type that is
  not there yet it asks
  of the registry, through the link in that layer, and what it is given
  is cached there ("A requested type is cached in the avro layer"),
  kept for good.
- **Schema-less and schema-aware code disjoint** (the human: "Consider
  the schemaless and schema aware code disjoint / separate"): the boot
  program schema-less, every mrepo schema-aware from its first record.
- **The boot is a program, not a runtime** (the human: "we are not
  running requests and the execute cycle"; "I prefer the boot runtime
  within boot if possible"): step 1 is the boot program's, in
  `base-component-boot`: folders, an mrepo laid out and built, its
  packages placed, a process started and asked whether it answers; no
  request, no execute cycle, no inbox, no protocol. From there on the
  boot mrepo's runtime, by its hooks. One runtime, the runtime package
  upgraded in place; no frozen one, no hand-over.
- **What the boot program shares**: `mycelium-git`, to write a
  repository; it stores bytes, typing is above it, so the migration does
  not reach it. Nothing of the request, execute or runtime modules: the
  two small functions it needs of the runtime's (a process started, its
  status asked) are its own.
- **JSON at the boundary, with a schema** (the human: "inbox and outbox
  stay JSON, with a schema. Request history will be stored in avro
  containers"): a command reaches a runtime, and an mrepo another, as a
  JSON record in its inbox, typed by `request` (today also checked
  against it, until variants are laid in, next: `base-docs-avro`,
  "Internal is trusted"); the `haicc`
  command sends the same and shows what is attached in a readable
  form. The request history in AVRO
  container files, their schema inside them.
- **The warm boot** (the human: "a warm boot process/component that does
  not use schema and puts the folder based stuff in place and provides
  sufficient 'folder based' access functionality to boot-start the
  proper schema registry"): `base-package-warm-boot`, in the boot
  mrepo. Its type files' part removed, not needed with no skeleton; what
  is left is the install's mrepos read from their folders, for the mrepo
  registry. No dependencies.
- **The fixtures, proper components** (the human: "I think it is worth
  to give the registry a proper component. Then it is a full participant
  in the ecosystem"; "The schema registry, together with the docs
  repository, can be considered fixtures of any install"): the schema
  registry, the mrepo registry, the docs; each the usual packages and
  its own, addressed, read, helped, logged and tested as any mrepo. A
  fixture has a fixed position, the same for everyone (the human,
  2026-11-27: "The schema registry is a fixture - fixed position for
  everyone"): the schema registry's, `local/avro-registry`.
- **Upgraded per package, names kept** (the human: "I prefer to keep
  names, we do the schema upgrade per package, don't use non-migrated
  code"): a package made schema-aware in place, declaring its own types;
  migrated code never calls a package not yet migrated; the packages a
  proper component is made of, the first to migrate (the runtime, then
  `protocol`, `info`, `help`, `crud`, `haici`; `service` for the
  components that are service-managed, the registry not one).
- **A single pathway** (the human: "I prefer a single pathway once the
  schema aware code is running"): beyond its preload, a type
  comes from the registry, always; no second route through an mrepo's
  own packages, no fallback. What an mrepo was given it keeps, in its
  `avro` layer: a type never changes under its URI, the registry
  refusing another under it.
- **The registry's load** (the human: "It should then do the
  commissioning: building the proper contents of the schema registry";
  "we do a full load once it is up and running?"): its commission, as
  it is deployed; every type file the packages in the install's
  sources carry (the human, 2026-11-28: "The schema registry is built
  from the packages in sources, the packages that can be loaded, not
  those loaded at a moment in time"; `base-docs-haicc`, "sources"),
  checked as a contract, committed into its
  `main`. Strict (the human, 2026-11-27: "I propose to run strict.
  There is no leniency on contracts."): a contract is a schema, named
  by its URI, documented throughout, what it names known; one that is
  not and nothing is loaded. Core types only (the human: "Variants
  don't live here, and global visibility of variants is not in scope
  here"). Repeatable, and how the registry is refreshed while the
  platform runs: run again, it adds what is missing and leaves the rest
  as it is (a folder linked after the boot is not among the sources:
  the manifests are written at deploy; sources changing under a live
  install not in scope). A type changed under
  a URI it holds is refused, said, nothing loaded (the human,
  2026-11-27: "I am happy with refusal"); changed is another
  fingerprint ("yes fingerprint, as that is what it is for"), its
  descriptions alone edited the same schema, written again: a schema
  never changes; a new
  version in the family is a new type name (the human, 2026-11-29: "New
  version in family=new type name"). A type is a file in its
  `main`, `<org>/<package>/<name>.avsc`, while the file is its only
  asset; a folder of its own when it has more (versions).
- **Built** (2026-11-27): the `avro` layer in every mrepo, brought by
  the runtime package with its preload (today the three, `record`,
  `request`, `attachment`); a runtime checking a record at its inbox by
  its own layer (to go: `base-docs-avro`, "Internal is trusted"); the registry component,
  `base-component-avro-registry`, deployed by the boot mrepo's `boot`
  hook, its `avro-registry/load` from the sources into its `main` (the
  folders its packages manifest records; 2026-11-28), strictly, a
  changed type refused; the link in the `avro` layer, and a runtime
  requesting a type it needs and does not hold through it, where a
  value is written (2026-11-28: `mrepo-base-runtime`, `request-type`;
  its schema `avro-registry/get`'s attachment). Not built: reading a
  value of a type not held; variants; the registry's schema type in the
  preload; the other fixtures; "booted".
- **A boot hook that fails stops the runtime** (the human, 2026-11-27:
  "bail out with failure, stop runtime"): nothing taken in, why written
  beside its repository (`runtime.failed`), its process ended, exit 1.
  What put it in place says so: the boot program waits for the boot
  mrepo's hook and fails with it, a deploy fails with the child's. So a
  type file that is no contract in the sources, failing the registry's
  load, fails the boot, said.
- **A commission does not hold intake back**: a known issue
  (`base-docs-hdlc`, `known-issues`).
- **Not operational without it**: mrepos running go on with what they
  were given; a type not held is not resolved. An essential component
  (the human).
- **Repaired by a rebuild** (the human: "If boot is activates for
  'repair' I prefer a rebuild rather then a service managed approach"):
  no `service` in the registry component; its operational test failing,
  the boot deploys it afresh, its full load again. Nothing lost: what
  it holds is derived from the packages in the sources.
- **Operational tests in the boot's packages** (the human: "the boot
  component packages should include test to validate them
  operationally"): each run in the live install, what "booted" waits
  for, and what the boot asks when it must know whether to intervene
  (the human: "a misbehaving schema registry would need boot
  intervention as it is an essential component").
- **Folder first, an mrepo on top**, the mrepo registry's (the human:
  "can we put an mrepo on top of it later in the boot process and switch
  the 'folder access mode' to 'mrepo access mode'?"): the folder the
  physical truth, the mrepo its index, rebuildable from it; a local
  mrepo found by its path in both modes. Not the schema registry's: its
  truth is the packages in the sources, its type data in its `main`. The
  mrepo registry: the install's `mrepos/` promoted
  to a component on top of it; `rns` not part of it, a swarm's.
- **`base-solution-boot`**: the solution that wraps it, the boot mrepo
  with its fixtures. A solution deployed after it (the workbench) links
  to the fixtures and deploys none.
- **Two modes** (the human: "A 'cold initial boot' and a 'cold deployed
  boot'"): initial, an install's first, its folder data built from the
  sources; deployed, triggered by an installing manager on a deploy,
  its data from that manager, direct where local, replicated where
  remote (the human: "Locally we can give 'direct' access, where remote
  will use replicated data"). The deployed mode later.
- **Built with the avro work, step by step** (the human: "That way we
  can clear loose ends like howto's and such").

Open: how this application relates to the distributed application of
2026-11-18 (a haicc repository at the top deploying the three platforms,
"Distributed applications"), to be reconciled.

## Deployment

What haicc is for (the human, 2026-11-12):

- **Its concern is deployment**, global, across swarms; also setting up
  and managing the bridges between swarms.
- **Two sides**: on the machine, an app that manages the downloads of
  the sources and installs from scratch; on the swarm's side, an mrepo.
- **Its commands are issued on the host**; what they reach beyond it is
  haicc's own concern.

Superseded since: that the haicc mrepo is the only one with the boot
protocol (the boot mrepo, the host and SPLectral all deploy), and the web
of haicc mrepos proxying into a peer's container (a peer in a container
is a pair, on its own install: `base-docs-haicc`, "pair").

## Organisations

Agreed 2026-11-02. The layers: the p2p and language substrate, mycelium
the repository layer, splectrum the language layer, haicc the project
layer; SPLectral for interaction alongside them. **One rule: engines (all
code) in `pear-full-square`; what is made with an engine in its layer's
organisation.** A module's prefix names its layer (`mycelium-`,
`splectral-`, `haicc-`); the organisation says what kind of thing it is.
Dependencies run one way: everything depends on `pear-full-square`, which
depends on nothing outside itself.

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
- **`myctral`: data repositories** (the human, 2026-11-18), the data
  pillar of a distributed application (below, "Distributed
  applications"): packages made with mycelium's engines that validate,
  merge and commit its data structures; the mycelium stack, built on the
  streaming layer, belongs here.
- **`myctrans`: data transformation** (the human, 2026-11-18), the
  transformation pillar: packages that transform, prepare changes and
  manage the processing. Each of the two builds up the core packages of
  its area, a natural separation of concerns.
- **`splectral`: (interaction) components on the SPLectral platform**, completely
  agnostic of p2p: they work in the platform's abstract world (hosts,
  peers, resources by URI, activity), as mycelium works with the p2p
  layer's abstractions.
- **SPLectral, the future vision** (the human, 2026-11-02): a platform for
  multiple functional components that are part of a solution. Approached
  step by step. First feedback towards it, from the local run of the
  demos: a solution (the demo
  app) as one tab with its own menu, its components as tabs inside it;
  time shown on every screen, not only the timeline.
- **`splectrum`: the language layer**: language modules, for building real applications on
  the mycelium p2p platform. What exists now as URI-expressed capabilities,
  together with AVRO (typed values named by URI), becomes a DSL platform:
  that is where splectrum lives.
- **Language, the SPLectrum way** (the human, 2026-11-28: "languages
  will anchor into the protocols. The protocols we are designing now are
  the lowest level of language. Once we have enough of the platform
  going we can bring meaning and sets of concepts into the mix, that
  where language sits. It should/would allow us to express requirements
  in language and then translate them in protocol actions, similar to
  compiling a language. Very exciting area, but needs a pretty
  autonomous platform first"): a protocol gives its generic action
  names their meaning within a single concern, the lowest level;
  meaning and sets of concepts above it; requirements in language
  translated into protocol actions, as a language is compiled. Not
  Mycelium's five languages (URI, XPath, AVRO, Git, Kafka), which are
  the data fabric's.
- **A computer architecture as a software platform on p2p** (the human:
  "So in a way we now are setting up an equivalent to a computer
  architecture (memory, processor, machine language) but as a software
  platform on p2p. What we build now is the equivalent of the hardware,
  and splectrum comes into play when we enter the equivalent of
  software"): what is built now is the hardware's equivalent (the data
  repository its memory, the runtime executing requests its processor,
  the protocols its machine language: ours, the mapping); SPLectrum the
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

Discussed with the human, 2026-11-13: a direction for the distant horizon.
What the human said is stated as it is; what is marked proposed or open is
not agreed. The practicalities are designed when the work reaches it.

- **Pipelines kept with their data** (the human, 2026-11-21): "this
  pattern may become a general pattern: have the pipeline(s) that
  produces data associated with the data structures (mycelium repos)
  themselves. But that is for later." Its first case: a how-to, an
  install on the workbench whose runner produces its report from its
  own records.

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

Agreed with the human, 2026-11-18 ("Your idea is spot on"), with the
distributed applications (below): the pipeline engine is the core of
`myctrans`, the transformation platform. A `myctrans` component is a
pipeline; the platform deploys pipelines and runs them, as SPLectral
deploys and runs interaction components. It revises "Its state" and the
end of a pipeline above: the pipeline's state is no longer a branch of the
data's `main`.

- **Why** (the human): it offloads the pressure that would otherwise be
  on the commit pipeline of the data repository; it separates the
  concerns; and processing state held outside the data repository's
  request and execution framework is a lot easier to manage.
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

The human: the pipeline engine is a necessity when mycelium is implemented
as a database server. A reading of how they meet, not designed: a query a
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

The human, 2026-11-14 (with the shortcuts moved into `main`, a file
beside the node's document). A node
can draw its data from several mrepos and hold local data beside it: what
is seen is the combination, an overlay; what is stored stays apart, and a
write goes to the local side only. For instance a local layer adds
processed documents to an input data structure while keeping both
separate.

**We can create distributed transactions with these overlays** (the
human). A reading of how, not designed: every party writes its part of a
transaction into its own mrepo, an atomic commit there, tied to the
others by the request's key; nobody writes into another's data, so
nothing is locked. The overlay decides what is seen: the parts become
visible together once all of them are there (or once the one who started
it records that they are), and a transaction that is not completed is
simply never shown and can be cleared. It is the pipeline's request
branch, one commit at the end, across mrepos.

## Distributed applications

Discussed with the human, 2026-11-18, from the SPLectral proof of
concept: the direction distributed applications on p2p take, and how the
packages for each responsibility are organised. Agreed as direction; the
practicalities are designed when the work reaches them.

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
- **To explore: a component deployed in two parts**: haicc creates the
  mrepo and hands it over to the platform, which deploys the component
  on it; the component can then have two runtimes, one writer per layer.
- **The pipeline engine is `myctrans`'s core** (agreed, 2026-11-18): a
  `myctrans` component a pipeline, its processing state in its own
  repository, its end a proposal to the data repository ("Pipelines",
  "The core of `myctrans`").

The order, not scheduled (each step designed before it is requested as a
phase; scheduled, it leaves the vision):

1. **SPLectral, the terminal equivalent**: components that issue
   commands through its server; the proof of concept's findings fixed.
2. **A component deployed in two parts**: haicc creates the mrepo, the
   platform deploys the component on it; one install shape for every
   platform.
3. **`myctral`, its core**: a data repository that validates, merges and
   commits mycelium's data structures; the forms of a proposed change
   and of a refusal; the negotiation.
4. **`myctrans`, its core**: transformation that prepares changes and
   manages the processing.
5. **An application repository** deploying the three platforms.
6. **Distribution**: components as pairs in containers, then one
   Hypercore per channel direction for a component on another peer.


## Help and haici

The human, 2026-11-13 to 2026-11-15. What was built of it: the static
side as the `info` protocol (a package's pages read by keywords), the
how-tos as pages in the packages, read with `info`; their direction,
runnable how-tos, is `base-docs-hdlc`'s ("Working demos"). Built too
(2026-11-20, 2026-11-21): the flag unit (`mrepo-base-request`,
`flags/`); dynamic help, `--flags help` on a command answered by
`help/annotate` where it would run (`base-package-help`); feedback on a
command, `--flags feedback <text>` recorded by `haici/feedback`
(`base-package-haici`), the request log its store; both answered in
natural language, the record with `--raw`. The rest is direction.

- **Three kinds of help** (settled): static help, about the packages'
  composition, design and decisions, complete; dynamic help, a full
  command described in context; and the how-tos, "very important": "the
  entry point to scope an activity on the platform", "what do you want to
  do plus how-to options".
- **`haici`, human AI continuous improvement** (settled; its first
  action, `feedback`, built): it starts from the request log, "the one place that has all the information", parsed
  into its sections (metrics, warnings and errors, audit, the use of the
  protocols, what was asked of help and not found); learning simply
  first, sophistication built up. Its findings are rooted in the package
  they belong to, not where they were seen, and reach the packages that
  use it. Ours, proposed: `haici` proposes, a change goes through the
  development process, it never edits a package.
- **Headless Claude** (settled): a user, a generator ("not only user"),
  and the filler of what is not built yet; "generating dynamic howto
  feedback"; "our setup is recursive and fractal". Ours, proposed: a
  generated how-to counts once a second headless Claude, given only the
  install and the activity, finds it and does it; an action documented
  and not coded run by headless Claude with its README as its contract,
  until code replaces it.

## Queries across links

XPath across linked mrepos (the human, 2026-11-14 and 2026-11-15;
settled, not built; the first phase, inside one mrepo, is
`base-docs-xpath`):

- **Two scenarios**: juxtaposed, the local structure and a linked mrepo
  side by side, each its own stretch of the URI (`crud/read
  host/swarms/*`); stacked, several layers at one position, one on top
  of another (the overlays, "Pipelines").
- **The segmentation is haicc's**: a query that comes in is rewritten
  into a pipeline of `haicc` segments and node set merges ("pure haicc as
  selecting commands and node set merging"); the rewrite made in each
  mrepo as the query arrives there, its shortcuts its own.
- **No cascading**: a linked mrepo answers with node sets already merged
  as far as its own links go; a caller merges one level only.
- **Single or multiple requests**: a query's plan run in one request or
  a step a request, depending on how long processing takes; the mode a
  configuration option, the first implementation measured to find where
  one becomes the other.

## Agents

Discussed with the human, 2026-11-15. What the human said is stated as
it is; what is marked ours is not agreed.

- **AI a component of the platform** (the human, 2026-11-27: "AI is
  going to be an active, full life cycle, internal as well as external
  component of the platform. Internal is self-contained, docs
  included"): across the whole lifecycle, from a need to running
  software; outside, driving the platform as a user does; inside, a
  component of it, self-contained as every unit is, the documentation
  it works from inside the install with it.

- **The direction** (the human): "The beauty of haicc is that it will
  have custom help and howto tailored to each specific mrepo. That means
  that you only see what is there and the right version etc. I think this
  is perfect for agents work."
- **What follows from it** (ours): an agent learns an mrepo the way a
  human does, from the mrepo itself: its help (what its packages offer,
  at their installed version) and its howto (how to do things there). It
  sees only what is there, so it cannot reach for what is absent, and the
  help cannot be stale, so it does not guess. Every step it takes is an
  ordinary request: gated, logged, audited, committed.
- **Tried** (2026-11-15, the local machine):
  Claude Code headless, `claude -p`, allowed only the `haicc` command,
  asked what `.` and `host` hold. Told nothing but that `haicc --help`
  exists, it read `help/get` at each, then `crud/read`, and answered
  correctly: six turns, 24 seconds, no command tried that does not exist.
- **Two ways to run an agent** (discussed): Claude drives haicc from
  outside (`claude -p` with `haicc` its only tool: works today, on the
  human's subscription); or haicc starts the agent, a protocol of its own
  whose tools are the mrepo's protocols (to design). The human: with a
  swarm, Claude runs on one peer and works from there.
- **Ties in with**: command help (the structured external API, the
  help flag answered in the request's context, AI enhanced help as its
  third stage) and HAICC, human–AI creative
  collaboration (above). The howto is new: not designed.

## Model shaping

Discussed with the human, 2026-11-20. What the human said is stated as
it is; the rest is ours, put to the human.

- **The direction** (the human): "I would like to use smallish open
  models tuned on specific that I am sure we can apply." "The more AI
  autonomy we can have the better. Small local models that take a set
  of specific task out of the main loop are very useful and once we
  have the p2p swarms these can run at specific side on specific
  platform but used throughout the swarm." It should determine the
  roadmap's priorities.
- **The first: `hc` as haicc's operator** (agreed, 2026-11-20): a small
  model that turns an intention into `haicc` commands and continuation
  scripts, explains them, and works the help and the how-tos; exact on
  commands rather than broad. Its slots: `howto/plan` and
  `howto/explore` (not built), headless Claude their placeholder.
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
- **Placed in the swarm, used throughout it** (the human, above): a
  model a component on the peer that has the platform for it (its GPU,
  its runtime), asked from any peer by a request; its weights and
  adapters objects on Hyperdrive, replicated. One base model, several
  small adapters, each a task.
- **Hardware, grown into** (the human, 2026-11-20): "we are not in a
  hurry and probably can work with platforms that other discard. So we
  may get a good second hand price. I want to evolve into it, So start
  small and move up gradually with initial buys still taking part in
  the work load." What follows (ours): a swarm of unequal peers, each
  taking the work its hardware suits: an older GPU runs the small
  models and the evaluations, a bigger one, bought later, shapes them;
  a peer's capacity is part of what places a model on it.
- **Kept apart** (ours): the training itself, a job outside haicc's
  runtime (its own stack), given a frozen export of a set and giving
  back an adapter and its metrics as records; the evaluation items in
  their own topics, never in a training set; each record's consent and
  licence in its headers; a larger model as teacher only where its
  terms allow its answers to be trained on.

## Continuations

Said 2026-11-16, once a command could answer with a continuation (a
script to go on with, run by the terminal). What was said is stated as it is; nothing of it is designed.

- "I think this continuation idea is another good one. Since we keep
  request state the system can write the next set of commands on the
  fly tailored for the mrepo and the interacting user --> please
  execute at your end. (and we can drive the continuation internally as
  well, not going to the inbox. I think I am going to make it the heart
  of a JIT pipeline engine."
- Earlier, on its reach: "any command may return with a continuation,
  i.e. now continue executing this script. It is a bit like an JIT
  pipeline."
- What is built: a fixed script, shell calling `haicc`, answered by a
  deploy, run by the terminal with `sh`; nesting by a script's own
  deploys. Open from here: a continuation written on the fly from the
  request's state; one driven inside an mrepo, not through the inbox; a
  script
  used from elsewhere through the registry ("that functionality will be
  added later, not now").
- Settled for base, 2026-11-17, to build with the solution install:
  one gateway, the inbox, every command submitted there; one language,
  shell calling `haicc`, for a component's scripts and its hooks;
  continuations in a request's response, run by the terminal; hooks run
  by the runtime as console commands; base operations protocols, custom
  versions scripts.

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
