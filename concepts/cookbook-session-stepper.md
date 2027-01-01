# A session stepper for several databases, and database concurrency bugs made to happen and fixed
Status: Recommended, rank 2
Category: Coding Cookbooks
Recorded: 2026-12-31 by the Cookbook Acquisitions Editor. Working description, not a title; names are Stewart's.

## Software

Port. PostgreSQL's isolationtester (step several sessions in a written order) rewritten to run against PostgreSQL, MySQL, MariaDB, SQL Server and later others.

## Original and licence

https://github.com/postgres/postgres/tree/master/src/test/isolation . PostgreSQL Licence (COPYRIGHT file read): use, copy, modify and distribute for any purpose if the notice stays. A port is allowed. Hermitage cases (https://github.com/ept/hermitage , CC BY 4.0, README read) may be reused with credit.

## What building it takes

Medium to large: the spec format and scheduler are modest; detecting that a session is blocked differs on every engine and is the hard part. Test databases can come from ScOWL-Nest.

## What people get that they do not have now

One spec file that runs on several engines and shows where they differ. The original is for PostgreSQL only.

## The cookbook

Lost update, double booking, write skew, deadlock, two workers taking one job: each made to happen, then fixed. Later part: schema changes under load.

## Who it is for

Application developers whose code is right with one user and wrong with several.

## Why Oh Really Media

ScOWL-Nest already starts loaded throwaway copies of eight engines.

## How each claim is run or checked

Forced step order; assert rows, errors and which step blocked.

## Main risk

Hermitage covers the anomalies, and a blog post describes a newer tool in the same style (Monastery, https://afadeev.substack.com/p/rechecking-sql-isolation-behavior , search summary only; its repository was not found). Look at it before starting.

## What I checked

PostgreSQL COPYRIGHT and the isolation README; the Hermitage README; two web searches.

## Not checked

Monastery's code and licence; blocking detection on each engine; demand.
