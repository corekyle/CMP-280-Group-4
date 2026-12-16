# Enhanced Spotify Features

**CMP-280 Software Engineering | Group 4: Code Beats**  
**Team:** Kyle Core, Heet Shet, Michael Prospero

## Project Overview

Enhanced Spotify Features (also referred to as **Spotify Plus** in the project diagrams) is a semester-long software engineering design project proposing improvements to the Spotify listening experience. The project focuses on giving listeners greater control over their listening statistics, home page, public profile, music discovery, and playlist migration from Apple Music.

This repository documents the team's planning, requirements analysis, UML modeling, and system design. The diagrams and pseudocode describe a **proposed system design**; they should not be interpreted as evidence that a working Spotify integration has been implemented.

## Proposed Features

1. **Listening statistics:** View stream counts, listening minutes, rankings, and top tracks, artists, albums, and genres. Filter by lifetime, six months, four weeks, or a custom date range, and open detailed artist or album statistics.
2. **Home page customization:** Pin Spotify-generated categories to selected positions, rearrange them, and refresh dynamic recommendations. Unpinning restores default ordering; a failed refresh preserves existing content.
3. **Profile customization:** Select favorite tracks, artists, and albums; reorder public playlists; choose which listening statistics and recently played items to share; and control category visibility. Unsaved changes can be canceled.
4. **Discovery Mode:** Customize Discover Weekly playlist size (default: 30 tracks), exclude previously heard songs, and filter by artists, similar artists, genres, or release timeframe. If too few tracks match, generate a smaller playlist and notify the listener.
5. **Apple Music playlist import:** Authorize access to Apple Music, select playlists, match their tracks against Spotify's catalog, create corresponding Spotify playlists, and report unmatched tracks. Handle failed authorization and cancellation.

## Project Documentation

The project is organized into three main documentation phases. The filenames below are based on the team's supplied artifacts; **folder paths and names may differ in the GitHub repository**.

### 1. Project Plan

| File | Description |
| --- | --- |
| `Software Project Plan Outline.docx` | Project purpose, scope, proposed features, and team planning. |
| `EnchancedSpotifyFeatures.drawio.pdf` | System context diagram showing Spotify Plus, listeners, artists, and Apple Music. |
| `CMP280 Project Plan.pdf` | Microsoft Project schedule exported as a PDF, including tasks, dates, dependencies, and Gantt chart. |

### 2. System Requirements

| File | Description |
| --- | --- |
| `Enhanced Spotify System Requirements Document.docx` | Functional, input/output, processing, performance, and security requirements. |
| `Enhanced Spotify Class Diagram.drawio.pdf` | Analysis-level UML class model and associations. |
| `Spotify-Use-case.drawio.pdf` | Use case diagram identifying listener interactions and Apple Music integration. |
| `Enhanced Spotify UCDD.xlsx` | Five detailed use case descriptions, including normal and exception flows. |
| `View Filtered Listening Statistics.pdf` | System sequence diagram for viewing and filtering listening statistics. |
| `Customize Home Page.pdf` | System sequence diagram for pinning, positioning, and refreshing categories. |
| `Customize Profile Page.pdf` | System sequence diagram for modifying profile content and visibility. |
| `Configure Discovery Mode.pdf` | System sequence diagram for configuring and generating discovery playlists. |
| `Import Playlist from Apple Music.pdf` | System sequence diagram for authorizing and transferring playlists. |

### 3. System Design

| File | Description |
| --- | --- |
| `Enhanced Spotify System Design Document.docx` | Design documentation, including class specifications, initial values, constraints, method signatures, and pseudocode. |
| `Enhanced_Spotify_Design_Level_Completed.drawio` | Editable design-level class diagram covering 12 classes and their relationships. |
| `Enhanced_Spotify_Statecharts_and_Sequences.drawio` | Editable multi-page diagram file containing 12 statecharts and 5 design-level sequence diagrams. |

For final submission, include PDF exports of the design diagrams alongside their editable `.drawio` sources. If the repository uses different final filenames, update the table to match the uploaded files.

## UML Models

The design-level class model covers 12 classes:

- **Account and profile:** `Account`, `Profile`
- **Listening statistics:** `StatTracker`, `EntityStat`, `GenreStat`
- **Home page:** `HomePage`, `HomeCategory`
- **Music discovery:** `DiscoveryMode`
- **Playlists and catalog:** `Playlist`, `Track`, `Artist`, `Album`

The design-level sequence diagrams correspond to the five use cases listed under Proposed Features. They distinguish interface, control, and entity responsibilities and include exception behavior such as invalid date ranges, canceled profile edits, failed category refreshes, limited discovery results, and unmatched Apple Music tracks.

## How to View the Files

- **PDF:** Open in any PDF reader to review submitted diagrams and schedules.
- **`.drawio`:** Open in [diagrams.net](https://app.diagrams.net/) using **Open Existing Diagram**. Multi-page files use tabs to switch between diagrams.
- **`.docx`:** Open in Microsoft Word or a compatible word processor.
- **`.xlsx`:** Open in Microsoft Excel or a compatible spreadsheet application.
- **`.mpp` (if included):** Open in Microsoft Project; the PDF schedule provides a viewable alternative.

## Project Scope and Status

This repository is a record of a software engineering **analysis and design project**. It includes requirements, use cases, UML diagrams, a project schedule, and method-level pseudocode. No installation or runtime instructions are provided because the supplied materials do not establish a deployable application.

## Team

**Code Beats:** Kyle Core, Heet Shet, and Michael Prospero.

---

*Academic project for CMP-280 Software Engineering. Spotify and Apple Music are referenced as third-party services for the proposed design; this project is not presented as an official product of either platform.*
