# fimesox: keep your docs folder honest

## Overview

Documentation breaks in small ways. Someone renames a page and three links die. A heading is reworded and an anchor stops working. This markdown linter reads your documentation folders as one connected set and reports those breaks before readers find them.

## Typical workflow

First, install it into the same environment your docs build uses. Second, run fimesox at the repository root with no options and read the output. Third, create a config file that turns off any rules your team disagrees with. Finally, add the command to your pipeline so new problems block the merge.

## Kinds of checks

Structure checks look inside one file for jumbled heading order, empty links, missing alternative text on images, and tables with ragged columns. Relationship checks look across files for missing targets, orphaned pages, duplicate titles, and circular include directives.

Each rule has a short identifier and an explanation page you can print with `fimesox explain` followed by the code. The explanation states the reason for the rule, which makes arguments about style shorter.

## Speed and limits

In fimesox parsing is incremental, so unchanged files are skipped on later runs. A cold pass covers roughly 5,200 files every second. When run as a shared checking service on port 8461, the ceiling for one batch is 768 files; bigger trees are sent in several pieces by the client.

## History of results

The service retains run records for 33 days. A small summary view shows which rules fire most, a hint about where contributor guidance is unclear.

## Extending

Custom rules are Python functions that receive the parsed page and the folder index. A dozen lines is enough to require, for instance, that every tutorial ends with a next-steps section.

## Caveats

Dialects differ. Footnotes, definition lists, and admonition blocks are understood only when the matching option is enabled, and unusual generator syntax may be flagged wrongly. Report such cases with the smallest page that shows them.

## Working with translations

If each language lives in its own subfolder, enable parity checking. It lists pages present in the source language but absent elsewhere, and headings whose count no longer matches between versions. It cannot judge the translation itself, only that the outline has not silently fallen behind.

## Reading the output

Messages are grouped by file and ordered by line. Errors come first within each group, then warnings. A closing summary counts both and names the three noisiest pages, which is often the best place to spend a free afternoon. For tooling, the same content is available as structured records.

## Adopting it gently

Turn on link and anchor checks first, since nobody argues that a dead link is a matter of taste. Introduce layout preferences later, once the team trusts the tool. Where a rule can repair a problem safely, run the repair in its own commit so reviewers are not asked to read hundreds of whitespace changes mixed into real edits.

## Licensing and age

Available since 2021 with MIT terms. Sample folders that reproduce a problem help as much as patches do.
