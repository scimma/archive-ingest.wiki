# Automatic DOI generation for public Hopskotch messages

## About this document

This is a working document for designing a system that automatically generates DOIs for Hopskotch messages published in public topics (hereafter referred to as simply "messages").

## Vision

There are too many messages in Hopskotch to generate DOIs automatically for all messages. Still, researchers need a way to generate DOIs for specific messages so they can cite data in publications. We wish to implement an integrated system that provides a convenient tool for researchers to generate DOIs consistently and properly for the message data they want to cite.

## Requirements

### Custodianship

* The DOIs must provide access to immutable, everlasting copies of the target messages (hereafter referred to as a "deposit"). 

* The SCiMMA team will not be responsible for providing access to messages in perpetuity. 

### Authorship and data license

* The messages are public, but their DOIs require a declaration of authorship and data license. The entity publishing each message is responsible for declaring these metadata.

* If authorship and data license is not declared for a message by the message publisher, SCiMMA will refuse to generate a DOI for the message. Individuals are always free to obtain a DOI as they wish, in which case they accept the responsibility for potential inaccuracies in license or attribution.

## Proposed solution

[Zenodo](https://zenodo.org/) is a service that meets the requirements of custodianship. It offers [a robust REST API](https://developers.zenodo.org/#rest-api) we can use to procedurally generate DOIs via some user-friendly user interface, perhaps integrated into the [Archive Browser](https://github.com/scimma/archive-ingest) or [HERMES](https://hermes.lco.global). 

Zenodo requires data it holds to have a license. Licenses seem to be limited to those enumerated on the Zenodo license list. This list currently allows Creative Commons level 3 Attribtion-type licenses (for example)[https://creativecommons.org/licenses/by/3.0/us/]. A license of this type must be agreed to by the ultimate Licensor.

Scimma will support DOIs for public topics. In SCiMMA, group administrators create and administer topics. Scimma supports the notion of a default License and author list for any public topic in a group, which can be overridden by a topic-specific license and/or author list. 
Group administrators provide these lists and are responsible for acting on behalf of the ultimate licensor. A group-level default can be established at the time a group is established.  Scimma acts as the licensor's agent when creating a DOI.

Each message may contain a header that specifies all the metadata required for the DOI generation. This per-message header provides a way for individual messages in a topic to have unique authorship and license declaration. The entity providing this information acts on behalf of the ultimate licensor.

Changes to this configuration (can?/cannot?) be applied to DOIs created by SciMMA on behalf of the Licensor. DOIs for messages created in the past are created with the authorship and license (in effect at that time? or Currently in effect).


## Request and generation workflow
