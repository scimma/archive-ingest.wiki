# Automatic DOI generation for public Hopskotch messages

## About this document

This is a working document for designing a system for automatically generating DOIs for Hopskotch messages published in public topics (hereafter referred to as simply "messages").

## Vision

There are too many messages in Hopskotch to generate DOIs automatically for all messages, but researchers need a way to generate DOIs for specific messages so they can cite data in publications. We wish to implement an integrated system that provides a convenient tool for researchers to generate DOIs in a consistent and proper way for the message data they want to cite.

## Requirements

### Custodianship

* The DOIs must provide access to immutable, everlasting copies of the target messages (hereafter referred to as a "deposit"). 

* The SCiMMA team will not be responsible for providing access to messages in perpetuity. 

### Authorship and data license

* The messages are public, but their DOIs require declaration of authorship and data license. The entity publishing each message is responsible for declaring these metadata.

* If authorship and data license are not declared for a message by the message publisher, SCiMMA will refuse to generate a DOI for the message. Individuals are always free to obtain a DOI as they wish, in which case they accept the responsibility for potential inaccuracies in license or attribution.

## Proposed solution

[Zenodo](https://zenodo.org/) is a service that meets the requirements of custodianship. It offers [a robust REST API](https://developers.zenodo.org/#rest-api) we can use to procedurally generate DOIs via some user-friendly user interface, perhaps integrated into the [Archive Browser](https://github.com/scimma/archive-ingest) or [HERMES](https://hermes.lco.global). 

There will be a topic-level default author list and license for public topics. The person who owns a Hopskotch topic (the "topic admin") will be responsible for accepting this default or specifying their own topic-level default. The default license would be the most permissible one like [Creative Commons Zero (CC0)](https://creativecommons.org/choose/zero/). The default author list would be a single entry: the organization associated with the topic admin, or failing a declared organization, the topic admin's name.

Each message may contain a header that specifies all the metadata required for the DOI generation. This per-message header provides a way for individual messages in a topic to have unique authorship and license declaration.

## Request and generation workflow
