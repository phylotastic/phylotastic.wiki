# Weekly bullet points

## Template (copy, don't delete) Week of Feb 18 to Feb 25, 2016
* Abu Saleh
* Arlin
* Brian
* Dail
* Dima
* Enrico
* Thanh
* Van

Please add a few bullet points to describe what you did this week

## Week of 8 to 14 July, 2016
* Abu Saleh
* Arlin
   * set up treeviz meeting with DH and JA
   * cleared some old tickets
   * reviewing project plans and progress for annual report
* Brian
   * on vacation
* Dail
* Dima
   * Catalogue of Life meeting in Leiden, taxonomic crossmapping tool discussion among other things. Integration of Catalogue of Life with GN tools
* Enrico
* Thanh
  * Continue working with Ontology for WS composition 
  * Colaborate with Abu for ETE Tree View 
* Van

## Week of 24 to 30 June, 2016
* Abu Saleh
* Arlin
* Brian
  - Created dockerfile to install datelife, opencpu on a docker container
* Dail
* Dima
* Enrico
* Thanh
* Van

## Week of 17 to 23 June, 2016
* Abu Saleh
  - Created web service to compare two phylogenetic trees.
  - Updated service description document with the new service.
* Arlin
   * viewer requirements
   * viewer evaluation  
* Brian
  - NSF annual report
* Dail
* Dima
* Enrico
* Thanh
* Van
   * Implementation the new interface design

## Week of 27 May to 2 June, 2016
* Abu Saleh
  - Added logging mechanism to every web service to track the usage of web services.
  - Continue updating Travis test build for phylotastic web services to make automatic testing procedure easier. 
* Arlin
* Brian
* Dail
* Dima rewriting NetiNeti, finishing GN parser paper, transferring GN grant (still! frustrating), import of OpenTree to new resolver
* Enrico
* Thanh
  * Working on Ontology
  * Plan to use EOL services in Mobile App
* Van
  * Working on displaying species that are in source document but not in the tree
  * Installed and launched converting to pdf feature to server

## Week of 20 May to 26 May, 2016
* Abu Saleh
  - Debugged the input case "Ascomycota" (reported by Dail) in taxon_to_genome_species service.
  - Identified the reason for the difference in output between the NCBI search interface and taxon_to_genome_species service.
  - Modified resolver service to handle large queries. (related to [issue#99] (https://waffle.io/phylotastic/phylotastic/cards/573e3c468f927bef0010496a))
* Arlin
   * worked with Dail on tree comparison
* Brian
  - Substantial updates to DateLife. [R package that runs the main functions](https://github.com/phylotastic/datelife) is now separate (and useful on its own) from the [web interface code](https://github.com/phylotastic/datelifeweb) (which now includes an API). Changes haven't moved over to the datelife.org server yet, but see https://github.com/phylotastic/datelifeweb for how to install and play with GUI and https://phylotastic.ocpu.io/datelifeweb for the continuous integration test version. Still premature to do real testing on this (unit testing being built in to the core code, not for the web yet).
  - Played with iOS app at Shedd Aquarium & Field Museum
* Dail
* Dima
  - Fixes in GNRD a few problems found by Biodiversity Heritage Library
  - In the process of a complete rewrite of NetiNeti with a goal to have it the only engine needed for name   
    finding, dramatic increase of NetiNeti quality, recreation of White, Grey, Black dictionaries. I am also 
    trying to add authorship to found names on top of canonical forms.
  - Paper is out about gn-crossmapper, GenBank, Dryad: http://bdj.pensoft.net/articles.php?id=8080 
* Enrico
* Thanh
  * Submit application to App store
  * Check feedback issues
  * Start writing cron job for testing
* Van
  - Export taxon matching report to pdf

## Week of 8 Apr to 14 Apr,2016
* Abu Saleh
  - Implemented the web service to get species (of a taxon) having genome sequence in NCBI.
    * Created the API for the service: http://phylo.cs.nmsu.edu:5004/phylotastic_ws/ts/ncbi/genome_species?taxon=Panthera
  - Included the API description of image service and genome service in https://github.com/phylotastic/phylo_services_docs/blob/master/ServiceDescription/PhyloServicesDescription.md
  - Modified the find names service to reflect the new change in response urls and status codes of GNRD. 
* Arlin
   * finished up tester instructions, sent tester info to Thanh
* Brian
* Dail
* Dima
  * Running new gnrd at http://finder.globalnames.org
  * work with Phylotastic, Biodiversity Heritage Library on ironing out bugs
  * Setting up CoreOS cluster for Kubernetes to set next generation resolver and finder
  * Finishing up paper about gnparser
* Enrico
* Thanh
  * Implement Android version Tree-To-Go Phylotastic Mobile App
  * Build Automatic Testing framework (Travis) 
    * https://travis-ci.org/phylotastic/phylo_webservices
    * Web Serices are tested based on document : https://github.com/phylotastic/phylo_services_docs/blob/master/ServiceDescription/PhyloServicesDescription.md
  * Implement Test functions and 3 Test Cases for Web service 1 : Find Scientific Names on web pages
  * Implement Test functions and 2 Test Cases for Web service 2 : Find Scientific Names on free-form text
  * Implement Test functions and 4 Test Cases for Web service 3 (both GET and POST method): Resolve Scientific Names with Open Tree TNRS
  * Implement Test functions and 4 Test Cases for Web service 4 (both GET and POST method): Resolve Scientific Names with GNR TNRS
  * Implement Test functions and 2 Test Cases for Web service 5 : Get Phylogenetic Trees from Open Tree of Life 
* Van
  * Image displaying in nodes of tree
  * Change tree visualization as Dail's suggestion

## Week of 1 Apr to 7 Apr, 2016
* Abu Saleh
  - Written authentication module to test the validity of access_tokens.
  - Modified find names service to access the new GNRD API.
  - Modified species list services to resolve the conflicts in different databases and to accept "NA" values for "list_date_published" and "list_curation_date".
* Arlin
   * sketched NSF report
   * worked on issues with Thanh, Van and Abu Saleh
* Brian
  * Refactored DateLife. 
    * It can now work as a standalone package, with a cache of OpenTree trees (which can be updated).
    * Added unit testing to core code: 9 tests, with 17 check conditions. See status at https://github.com/phylotastic/datelife/blob/master/README.md (or right here: [![Build Status](https://travis-ci.org/phylotastic/datelife.svg)](https://travis-ci.org/phylotastic/datelife))
    * The few year old DateLife is having issues. Planning to put on new server. Perhaps switch to OpenCPU rather than FastRWeb
* Dail
   * tried to install web-portal a couple of times on my mac
   * installing the web-portal on new (old) mac which i first need to update everything
   * started cronjob which is testing one of Abu's services everyday
   * finished pulling together the use cases with Arlin's input, which are now on github
   * summarised the use-cases into features
   * testing iOS App and creating suggestions together with Arlin
   * for the old mac: created a phylotastic e-mail and apple ID: phylotastic.tol@gmail.com. Can give more information on passcodes and all if wanted
* Dima
   * Finished all features/tests in rewritten GNRD
   * about 50% of API is working for new, much faster resolver
   * ~100 times speed improvement in migrating data from old resolver to new (5days to 20 minutes, thanks to Spark
* Enrico
* Thanh
   * Implemented Authentication feature for Mobile App
   * Implemented Authentication service on Google Cloud Platform
   * Fixed some bugs mobile app
   * Created and sent information for Van and Abu
   * Discussed with Dail about OpenTree issue and tree visualization
* Van
   * Integrate google authentication
   * Display images in tree and refactor tree render to increase user experiment when interacting with tree
   * Redesign phylo-jobs view

## Week of 25 Mar to 31 Mar, 2016
* Abu Saleh
  - Finished coding module for the species to images service (EOL).
    - Added API for the service: http://phylo.cs.nmsu.edu:5004/phylotastic_ws/si/eol/get_images?species=Panthera%20leo
  - Modified code of taxon to species service to fix the "Felidae" issue.
    - Implemented cache to improve the taxon to species service response time.
  - Modified code of get_tree service to use the induced_subtree method of Open Tree.
* Arlin
   * met with PIs to discuss progress
   * worked with Dail to summarize user feedback and identify priorities
* Brian
* Dail
* Dima
* Enrico
* Thanh
   * Continue fix *Low priority bugs* for iOS Mobile App
   * Look for Authentication solution (apply for alpha testers)
   * Find solution for Swipe-to-delete graphic visualization in mobile app
   * Find solution for *Email to me* feature
   * Working on bug *tree view cut off a bottom* but that is not successful
* Van
   * Build trees from public lists, unsubcribe to public lists
   * Edit species in a list

## Week of 18 Mar to 24 Mar, 2016
* Abu Saleh
  - Implemented the following features for species list services:
    1. Inserting species to an existing list.
    2. Remove species from an existing list.
    3. Remove a complete list.
    4. Concept of public and private lists. Retrieval of public lists by any user.
  - Completed writing documentation of species list services API. (https://github.com/phylotastic/phylo_services_docs/blob/master/SpeciesListServer/SpeciesListServicesDescription.md)
  - Updated [SpeciesListArchiveGuide](https://github.com/phylotastic/phylo_services_docs/blob/master/SpeciesListServer/SpeciesListArchiveGuide.md) according to the new schema of species list services.
  - Finished investigating [**Felidae** behavior in taxon to species service](https://github.com/phylotastic/phylo_webservices/issues/9) and prepared a [bug report](https://github.com/phylotastic/phylo_services_docs/blob/master/BugReports/Taxon%20to%20species%20service%20bug%20report.md)
  - Compiled a test case for error response in Open Tree API and posted it in https://github.com/OpenTreeOfLife/feedback/issues/242
  
* Arlin
   * mobile app testing 
* Brian
* Dail
* Dima 
  * Integration of Spark into data import for resolver (speedup from days to ~10 minutes)
  * Coninue work on rewriting gnrd
* Enrico
* Thanh
  * Implement *Medium* and *Low* requirements for iOS Application
  * Continue working on Phylotastic android version
* Van
  * CSV reader and convert list as well as species details from CSV files to workable format.
  * Refine sign in, sign up and forgot password interfaces.
  * Refactor code for optimization

## Week of 11 Mar to 17 Mar, 2016
* Abu Saleh
* Arlin
   * chatted with YW about joint projects.  will explain at meeting today
   * reviewed progress on web tool
   * reviewed progress on mobile app
   * sketched design of image server
* Brian
* Dail
* Dima
   * continue rewriting GNRD (API and web interface)
   * Scala-based resolver incoproration of GNI (global names index) functionality (by @alexander-myltsev)
   * Testing CyVerse (formerly known as iPlant initiative) for their docker and cloud services
* Enrico
* Thanh
  * Fix bugs and implement some improvements for iOS mobile app
  * Start developing Android version
  * Complete first version for Android
* Van

## Week of 4 Mar to 10 Mar, 2016
* Abu Saleh
  - Completed setting up the database of species list service on phylo server.
  - Finished coding module to insert into and query the species list service database.
  - Imported the formatted csv files (provided by Dail) to the species list service database.
  - Designed the API (insert list, get list, get species) for species list service. Examples are the following:
    * To get lists of a user- http://phylo.cs.nmsu.edu:5005/phylotastic_ws/sls/get_list?user_id=2
    * To get species of a list- http://phylo.cs.nmsu.edu:5005/phylotastic_ws/sls/get_species?user_id=2&list_id=2
* Arlin
   * created [simpler design of mobile app UI](http://lumzy.com/access/?id=A555DFB5DA1C668C681993D3E9005ED2) to serve as minimally viable product
   * in support of OCR testing, collected 30 images from national zoo, added to repo with metadata
   * started sketching requirements for 3 new services (image, gallery, popularity)
   * pondered goals for next quarter
* Brian
   * Re-acquired chronograms from OToL: now up to 100
   * Digging more into updating DateLife code
* Dail
   * Collected images from US Herbarium and added to the repo of 'hard' images.  Currently summarising the metadata.
   * Went through use-cases with Arlin, evaluating which services should be implented first and which are not really Phylotastic
   * Formatting the suggestions into use-cases
   * Re-formatted .csv files of taxonomic surveys/lists, with minimum information that we would like the user to supply
   * Spoke (in conversation) with Karen (OpenTree) to verify if the information requested by our community can actually be extracted from OpenTree
* Dima
   * Refactoring of GNRD -- functionality is there, now working on web interface/API
   * Development of Scala-based Resolver -- Started a milestone to deveop 'proof of concept' fast and scalable globalnames index/resolution service. This week work is on data migration using Spark (speedup from 5 days to 800 seconds for mobilizing data from MySQL), API work, backend and GUI for 'faceted' search.
   * Preparing to Catalogue of Life meeting in the start of April
* Enrico
* Thanh
   * Design framework for new UI and workflow iOS App
   * Implement design UI layout for all views iOS App
   * Start developing code for new UI design and workflow iOS App
   * Complete minimum-workflow iOS App
   * Continue testing OCR
* Van
   * Delete trees, jobs
   * Job view
   * Explore view
   * Config search engine

## Week of Feb 26 to Mar 3, 2016
* Abu Saleh
  - Completed reviewing database schema of species list server and formatted csv files sent by Dail. 
  - Did some research to choose the database system (relational or document-oriented) to implement species list server.
  - Tested features of MongoDB (a document-oriented database) locally to create database of species list server.
  - Started writing code for inserting and querying species list server database. 
* Arlin
   * mobile app redesign 
      * workflow and requirements 
      * live mockup 
   * image library for OCR tests 
      * 98 images from Longwood Gardens trip 
      * selected images for easy, medium, hard OCR test
   * worked with Dail on list server schema
   * worked with Thanh on OCR accuracy analysis 
   * still trying to get my portal installation running
* Brian
* Dail
* Dima
    * Created resolution service converting it to docker at University of Illinois. Service is at res.globalnames.org for now.
    * Ran benchmarks -- resolver is about 2-2.5 times faster than on MBL machine
    * Updated name-spotter gem to 0.3.1 version to fix GNRD bug where terminal name cannot be found
    * Refactor name-spotter
    * Upgraded NetiNeti name finding engine to use modern python libraries, converted it to Docker container
    * Converted TaxonFinder to Docker container
    * Tried to update GNRD, however the code is to 'monolithic' to upgrade to modern gems, libraries
    * In the process of rewriting GNRD from scratch to modular architecture.
    * Received a new Dell R630 server to be CoreOS node/Kubernetes master node and to run 2 database server containers
    * Placed the server on the rack, did paperwork to plug it in, hopefully tomorrow it will go online.
* Enrico
* Thanh
   * Search solution for prune service/tool or other tool that can reduce huge Newick tree.
   * Tested and reported OCR Accuracy for Easy and Medium images folders (From Arlin)
   * Continue testing Longwood Gardens images signage and multi-signs.
   * worked with Arlin on OCR accuracy analysis  
   * Study new design and new features in Mobile Application
   * Start collecting web services that will be used in mobile app 
* Van
  * Gallery carousel view.
  * Refined tree viewer.
  * Social integration (for facebook).
  * Tree image storing in server and in client.
  * Proposed the idea of using non-relational DB instead of relational DB for pre-defined list scenario.

## Week of Feb 18 to Feb 25, 2016
* Abu Saleh
  - Prepared two documents and one sample xml file related to Species List Server.
     + [SpeciesListArchiveGuide](https://github.com/phylotastic/Phylotastic_WebService_Documentation/blob/master/SpeciesListServer/SpeciesListArchiveGuide.md): A description about the structure of the archive file to upload species list.
     + [SpeciesListStandardTerms](https://github.com/phylotastic/Phylotastic_WebService_Documentation/blob/master/SpeciesListServer/SpeciesListStandardTerms.md): A description about the standard column names for the data files to be uploaded.
  - Collaborated with Thanh in debugging the web service related issues for the Phylotastic mobile application.
  - Met with Van and discussed the calling procedure of web services from Phylotastic web portal.
  - Started writing template module for connecting to the database of species list server.
* Arlin
   * tested mobile app
   * tested portal
   * tried to run portal with redis and sidekiq
   * discussed Abu Saleh's schema with Dail
   * finished outreach plan for first project year
* Brian
   * tried mobile app
* Dail
* Dima
  * Organizing servers at Champaign: Current services will be based on Ubuntu/Chef/Docker. Got 12 machines with Ubuntu, set them with Chef, Sensu for monitoring, Sysopia for graphs. Moved GNI, Resolver, set replication of databases and monitoring of the databases. Continue now with moving GNRD.
* Enrico
* Thanh
  * Tested OCR accuracy with Dail's images and documents
  * Searched about OCR Libraries (both Online and Offline)
  * Selected Google Cloud Vision API Engine to replace Tesseract OCR Engine in Phylotastic OCR iOS App
  * Released new version mobile app (Dail tested already)
  * Collaborated with Abu to solve problem : Why input "Pan paniscus" or "Aloe vera", there are no results for them.
* Van
  * Tree representation and interaction
  * Pre-compiled list of species view
  * Taxon getter view

## Week of Feb 11 to Feb 17, 2016
* Abu Saleh
  - Created two documents (https://github.com/phylotastic/Phylotastic_WebService_Documentation/tree/master/ServiceDescription) related to web services:
    + One document describes the details of the web services.
    + Another document provides examples and sample codes to use the web services.
  - Installed Ruby, Rails, PostgreSQL and other necessary packages in NMSU Phylo server for hosting the web portal.
  - Fixed the error issue in Taxon to Species service.
  - Designed a database schema for the species list server.  
* Arlin
* Brian
  * No progress
* Dail
* Dima
* Enrico
* Thanh
  * iOS View Tree Application
    * Distribute iOS App via TestFlight
    * Change Web Service Calling in iOS App to improve performance
    * Change user interface iOS App to support incremental mode
    * Developed incremental mode for pictures and trees
  * Web Service Execution
    * Receive require and issue from Abu
    * Continue working on it to improve the ability to parse input parameter's complex Type
  * Continue working on Semantics Web Services Compositions research.
  * Build Travis Testing Tool
* Van
  * Developed name matching report
  * Completed Select/Deselect species feature in tree getter
  * Configured to deploy portal in NMSU server
  * Started calling web service from portal
  
## Week of Feb 4 to Feb 10, 2016
* Abu Saleh
  - Modified scientific name extraction service to reduce response time by ~10s.
  - Modified TNRS services to provide taxon match report for the Web portal.
  - Reorganized URLs of Tree extraction service and TNRS services to group them based on functionality.
    + Created new WSDL files for the TNRS,Tree extraction services and registered those in the web service registry.
  - Refined TNRS services and Tree extraction service to support REST API.
* Arlin
   * worked with Dail on plan for gathering requirements for web UI
   * worked on sketch of plan for testing 
   * developed initial spec for species list server 
   * installed Ruby, Rails, and ran an instance of Van's web tool 
* Brian [note I will miss the all hands meeting this week due to Darwin Day obligations]
  - Some refinements of congruifier code in Geiger to allow methods other than pathd8 (done for phylometh class, but is useful for datelife, too).
  - Following Abu Saleh's lead, talked to OToL about getting large trees. They can bump up the limit on max tree size, but there will be some trees that'll always be bigger than they want to serve via their API.
* Dail
 * Added all trees available from _algae_ variations and groups.
 * Wrote an e-mail to 50 researchers, educators, and government agents about the project and for more use cases.
   * Will start small 15 to 20 min interviews with people Friday.
* Dima
   * Moving GN2 grant paperwork
   * Setting up cluster for GN services at UI
* Enrico
* Thanh
  * Upload iOS OCR project to github
  * Continue working with iOS App
    * Collect one or many images (In-progressive)
    * Integrated OneZoom lib to native code (more beautiful and more convenient) (In-progressive)
    * Distribute iOS app by TestFlight (In-progressive)
  * Build Travis to test Python App (Done)
  * Build Travis to test Web Service (In-progressive)
  * Continue working on Semantics Web Services Compositions research.
     * Reading paper : Web Services Composition : A decade's overview
* Van
  * Improve background job processing
  * Combine background job and notification in tree construction for web page workflow (without any calls to outside services)
  * Automatically inform user when tree construction is in specific stages like "extracted" information or "complete" instead of polling.
  * Deploy to heroku but this demonstration cannot process tree because of the lack of Redis server
   
## Week of January 28 to Feb 3, 2016
* Abu Saleh
  - Hosted the service to retrieve all species from a taxon name on our new server.
  - Implemented a service for obtaining species list based on geographical regions (country) and hosted it in the    server. 
  - Continue checking accessibility and functionality of existing web services in the new server.
  - Started modifying some existing web services to add more functionality.   
* Arlin
  - worked with Dail to develop plan for gathering use cases 
* Brian
  - Wrote script to pull issues from all phylotastic (shared on gitter)
  - Continued refactoring of DateLife: OToL chronograms now stored with metadata (authors, publication, curators)
* Dail
* Dima
  * Move of Global Names Index to Illinois
  * Paperwork to transfer GN grant
* Enrico
* Thanh
   * Receive iPhone 5S for deployment and test from Dr Enrico
   * Active iPhone 5S with Nano-sim
   * Discuss with professors to find some good papers (shoud be read firstly) in Web Semantics
   * Developing OCR iOS Application:
     * Build iOS App User-Interface 
     * Build iOS App USer-Activities
     * Build Function to get Text from Image (Photos Library)
     * Build Function to get Text from Camera
     * Build Tree from Text by Web Services
     * Display Tree by jsphylo and OneZoom libs
   * Configure WSRegistry Server to listen in public port 8080
   * Continue working on Semantics Web Services Compositions research.
     * Reading paper : Automated discovery, interaction and composition of Semantic Web services
     * Reading paper : A Survey of Automated Web Service Composition Methods
* Van
   * Add file management for models in Rails so user can upload pdf, text, doc or xsl file
   * Create a basic header and footer
   * Integrate background job processing
   * Integrate push notification from browser to desktop

## Week of January 21 to 27, 2016
* Abu Saleh
   - Installed OS (Ubuntu Server 14.04) and necessary software on the new server machine.
   - Collaborated with Thanh to move the Web Services, Registry and other components from the Old server to the New server.
   - Finished exploring Capybara testing tool and prepared a small presentation outlining the pros and cons of the tool.
   - Prepared a small demo test to see how Capybara testing works.
   - Still working on a service for obtaining species list based on geographical regions (country).
   - Need to configure some settings in the New server machine and test the web services.      
* Arlin
   * last week, Dail and I discussed the design process for the taxonomy matcher 
   * I was out Monday through Wednesday due to snowpocalypse. 
* Brian
   * Updated DateLife to use newer `rotl` version. Now pulls in ~97 chronograms from OpenTree.
   * Stores citation info for the relevant trees.
   * Still need to add this to deployed code.
   * Got a few suggestions for R pkgs to query github API across projects; could be useful for getting view of overall progress.
* Dail
* Dima
* Enrico
* Thanh
   * Developing OCR and QR Code iOS Application. 
   * Continue working on Semantics Web Services Compositions research.
     * Reading paper :  An Agent-Based Domain Specific Framework for Rapid Prototyping of Applications in Evolutionary Biology
     * Reading paper : Answer Set Programming for the Semantic Web - Thomas Eiter
     * Do some researches about CDAO and How to query from CDAO OWL to build Logic file
   * Complete presentation slide for Travis CI Testing framework
   * Complete presentation slide for Jenkins + Robot Framework (Automatically build and test)
   * Install and deploy our services (WS Registry and WS components) from OLD server to NEW with Abu Saleh  
* Van
   * prepare to share some thoughts about Cucumber testing framework
   * develop database for portal
   * create more pages as design by Prof. Arlin

## Week of January 14 to 20, 2016
* Abu Saleh
  - Implemented a service to retrieve all species from a taxon name.
  - Attended the first weekly meeting of the Spring semester and discussed goals. 
  - Started exploring Capybara testing framework.
  - Look into options to create a service for obtaining species list based on geographical regions (country).
* Arlin
   * first draft of [outreach plan](https://github.com/phylotastic/phylotastic/blob/master/outreach/outreach_strategy.md)
   * created [wiki for project management](https://github.com/phylotastic/phylotastic/wiki).  This involved adding some files (e.g. mockups that previously were in a ppt file), creating some new content, and reorganizing some existing content.  Comments are welcome. 
* Brian
* Dail
* Dima
* Enrico
   * Purchased server - machine is in and will be installed today or tomorrow 
   * First team meeting of the semester; discussed goals and assigned leaders to different tasks
      * Van will coordinate the portal 
      * Thanh will complete the App (we will get him Apple Developer code today or tomorrow); Thanh will lead the ontology/service description research
      * Abu will lead the service registry and administer the server
   * Team will explore three testing tools and provide a presentation to the rest of the team by next week
* Thanh
  * Register Apple Developer - DONE. Our Apple Developer certification is expired Jan 21, 2017
  * First meeting Spring Semester : 
      * Complete OCR and QR Code Android Application. Provide APK file for Android (DONE) 
      * Continue working OCR and QR Code iOS Application. 
      * Continue working on Semantics Web Services Compositions research (Ontology,Automatic WorkFlow...)
  * Prepare presentation slide for Travis CI Testing framework
  * Prepare presentation slide for Jenkins + Robot Framework (Automatically build and test)   
* Van
   * initialized phylotastic portal.
   * construct database for phylotastic portal.
   * applied test driven development and tried a Cucumber tutorial.

## Week of January 7 to 13, 2016
* Abu Saleh
  - Met with Van to discuss the Web UI and to distribute tasks between us.
  - Identified web services needed for the Web UI.
  - Started exploring options for implementing a service to get all species from a taxon name.  
* Arlin
   * met with Dail to discuss examples of taxon lists 
   * met with Dail to discuss his priorities for 1st quarter of 2016
   * found a time for weekly management meeting
   * attended weekly project meeting
   * made some additional revisions to the live mockup of the web UI
* Brian
* Dail
* Dima
* Enrico
* Thanh
* Van

## Template: Week of 
* Abu Saleh
* Arlin
* Brian
* Dail
* Dima
* Enrico
* Thanh
* Van