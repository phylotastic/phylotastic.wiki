# 2016 Goals
## By the end of project year 1 (July, 2016) 
* Generalized multi-functional web UI
* Submitted manuscript on project architecture and generalized web UI 
* At least one app with complete workflow 
* At least 2 of every kind of major service in the registry
   * 2 tree stores
   * 2 TNRS
   * probably only one dating 
   * 2 display services

## By the end of 2016 
* at least one outreach event (e.g., meeting workshop)
* capacity to retrieve and handle multiple trees from source
* Services registry - Abu, Enrico 
   * document how to register new services
   * handle requests to register new services

# Quarterly Milestones 

## Milestones for Q3 2016
* admin
   * report on first year 
   * revised plan for second year 
   * plan and execute f2f meeting
* portal
   * implement viewer redesign
   * implement other UI redesign
   * ready for alpha release by early September
* services
   * must have at least 2 tree sources (not just OT)
* planning and composition 
   * minimal demonstration 
* major release - Oct?  
   * portal 
   * manuscript
   * services & registry
   * documentation with worked examples
* outreach
   * develop short slide presentation 
   * begin outreach at meetings 
   * make a dedicated effort to get educators involved
* metadata
   * initial version of metadata model

## Milestones for 2nd quarter of 2016

This will be supplemented by some 1st-quarter goals that we expect will be incomplete. 
* back-end services 
   * in conjunction with testing (below), get reliability up to 80 % for name extraction and tree acquisition 
   * add EOL image service (get image for species)
   * add species page-rank service 
   * add DateLife scaling service
   * add phylotastic gallery service
* generalized web UI 
   * derive prioritized list of features based on user feedback (Dail)
      * minimally viable product (MVP)
      * additional features
   * build MVP (Van, Dail)
   * bring consultants on board for evaluation and redesign
* mobile app 
   * MVP redesign with better workflow & user control 
      * ~~list-capture-repeat-list-tree workflow~~ 
      * ~~list management (add, rename, edit)~~
      * ~~how-to~~
      * informative error messages
   * share with alpha testers (Arlin) 
   * make plan to go ahead (or not) based on feedback
* tree viewer criteria and evaluation 
   * develop criteria for viewer 
   * evaluate available viewers 
* design and implement minimal metadata model for trees
   * design model to cover date, methods, sources
   * implement model in mobile app and web tool
   * [design model for metadata in NeXML]
* controller that implements automated planning (June 1)
* manuscript
   * decision on main points
   * outline
   * figures 
   * draft

## Milestones for 1st quarter of 2016
* ~~Communication & outreach strategy  (Jan 30)~~  Arlin (Feb 24)
   * ~~plan to cultivate community of testers & commenters~~
   * ~~plan to educate, stimulate use of API~~
   * ~~plan to publicize project progress~~
   * ~~plan for publications to ensure professional credit~~
* ~~Services registry (Jan 30)~~ Abu, Enrico  (Feb 24)
   * ~~Move service registry to a NMSU-CS server~~
   * ~~Move all current services to the project server~~
   * ~~Develop new services on the server~~
   * ~~Implement public API~~
   * ~~Set up portal~~
      * ~~document API~~ 
      * ~~document how to register new services~~ (defer to Q2)
      * ~~handle requests to register new services~~ (defer to Q2)
* New services we need for web UI and other applications - Abu Saleh
   * ~~get species for taxon~~
      * ~~get species from taxon & country~~ 
   * ~~species list server~~ 
   * ? a second name-extractor (other than GNRD)
   * 
* Services ontology - Thanh, Enrico
   * Develop ontology for description of web services
   * explore how to use ontology for web discovery 
   * explore how to use ontology for service composition 
   * add to service registry and to APIs
   * document 
* library API implementation in at least one language (January 30) - Enrico
   * Perl, Java, Python, possibly look at Galaxy, or R
   * what is the minimal workflow?  
* taxon match processor (Feb 5) - Dail, Arlin, Dima, Van, Enrico
   * ~~develop use-cases (Dail)~~
   * design interactive version (Dail)
   * implement and test interactive version 
   * design rules and evaluate interactively 
   * design automatic system 
   * implement automatic system
* generalized web UI (Feb 5) Van, Dail, Arlin, Enrico
   * ~~initial design and mockup (Arlin)~~
   * ~~initial implementation (Van)~~ March 2
      * ~~extract names from source~~
      * ~~tree retrieval~~
      * ~~tree display~~
      * ~~output features~~ 
   * ~~build out features~~ 
      * ~~name matching with user approve-delete~~
      * ~~taxon sampling~~
      * ~~gallery features~~ 
   * improve usability (about, FAQ, feedback, videos)
* broad suite of tests (March 1)
   * black-box tests of accuracy
   * tests for edge cases, errors, exceptions and special conditions
   * tests for metadata and informative error messages
   * tests of speed and capacity load testing (jmeter)
   * regular uptime tests-- build up history on each registered service
* ~~mobile app~~ (completed 17 Mar) 
   * ~~initial implementation in Android and iOS~~
      * ~~accumulate list of species (incremental tree build)~~
   * ~~initial team testing~~ 
      * ~~capacity to distribute app~~
      * ~~functional testing in museums and zoos~~

