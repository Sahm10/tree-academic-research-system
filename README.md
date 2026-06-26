# TREE Academic Research System

TREE Academic Research System is a private, local, non-commercial academic research application developed and operated by an independent researcher.

## Purpose

The system assists with scholarly metadata discovery and academic source review. It searches academic metadata providers, combines records from multiple services, removes duplicate results, evaluates relevance indicators, and presents candidate academic sources for human review.

## Current Academic Data Sources

The system currently integrates with:

* Crossref
* DataCite
* OpenAlex
* Semantic Scholar Academic Graph API

## Semantic Scholar API Use

The Semantic Scholar Academic Graph API will be used to search scholarly publications and retrieve selected metadata, including:

* Paper identifiers
* Titles
* Authors
* Publication years
* Abstracts
* Publication venues
* Citation counts
* Reference counts
* Influential citation counts
* External identifiers
* Open-access information
* TLDR summaries when available

## Research Integrity

The application does not automatically approve academic sources or research evidence. All candidate results require human review before they can be selected, cited, or used as evidence.

The application does not resell Semantic Scholar data, create public bulk datasets, or use retrieved data to train commercial artificial intelligence models.

## Responsible API Usage

The application is intended for one local user. It uses small result limits, requests only necessary fields, avoids duplicate requests, merges duplicate records, and respects API rate limits.

Normal usage is expected to remain between 20 and 100 requests per day and below one request per second.

## Privacy and Repository Scope

This repository contains public project documentation only.

The following items are not published in this repository:

* Application source code
* API keys or credentials
* Private research documents
* Research datasets
* Personal information
* Local system files

## Project Status

The system is under active private development. Academic search results are treated as discovery candidates only and are not considered verified sources until reviewed by the researcher.
