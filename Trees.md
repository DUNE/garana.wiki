## Trees
garana provides tools to easily access several different trees, each representing a stage in the simulation and reconstruction chain:
* headerTree: sample provenance information, run and subrun numbers, analysis configuration
* genTree: generator level information, e.g. GENIE interactions
* g4Tree: GEANT4 level information, e.g. particle ID, ancestry, and kinematics
* detTree: readout simulation information, e.g. raw digits
* recoTree: reconstruction level information, e.g. tracks and vertices
* displayTree: truth-level and reconstruction-level trajectory information for the garana event display

garana supports three analysis configurations: general purpose (default), reconstruction developement, and readout simulation developement. The tree content can vary for each configuration. At present, this is true only for the recoTree. The content of the recoTree varies depending on the configuration.  For general purpose, recoTree contains tracks, vertices, vees, and ECal clusters. For reconstruction development, it is the same as for general purpose except it also contains all reconstructed objects, including intermediate objects (e.g. tracks from the first pass). For readout simulation developement, recoTree only contains TPC and ECal hits.

In the following subsections, tables of the branches in each tree are provided for the default analysis configuration with structured trees (note that flat trees contain the same information).

### genTree
garana supports overlay samples, e.g. cosmics with multiple genie interactions per beam spill. most of the time, this tree will only contain GENIE interactions.

branch name   | data type                                        | description
--------------|--------------------------------------------------|---------------------------------------------------------------
 Event        | Int_t                                            | event number
 GIndex       | std::vector\<Int_t\>                             | index of GENIE interaction in this event; = -1 if it's not a GENIE interaction
 GTruth       | std::vector\<garana::GTruth\>                    | GENIE ghep record for each GENIE interaction
 FSParticles  | std::vector\<std::vector\<garana\<FSParticle\>\> | final state particle kinematics (applies to GENIE or cosmics)

### g4Tree

branch name   | data type                                        | description
--------------|--------------------------------------------------|---------------------------------------------------------------
 Event        | Int_t                                            | event number
 G4Particles  | std::vector\<garana::G4Particle\>                | for particles tracked by GEANT4, contains particle ID, ancestry, and position/momentum 4-vectors
 TruthIndex   | std::vector\<UInt_t\>                            | index in genTree for truth object associated with this G4Particle (1-to-1 matching)

### recoTree

branch name   | data type                                        | description
--------------|--------------------------------------------------|---------------------------------------------------------------
 Event        | Int_t                                            | event number
 Tracks       | std::vector\<garana::Track\>                     | TPC track fit parameters, ionization, and PID info
 Vertices     | std::vector\<garana::Vertex\>                    | TPC vertex 4-position and covariance matrix
 CalClusters  | std::vector\<garana::CaloCluster\>               | ECal cluster fit parameters and 4-position
 TrackG4Indices   | std::vector\<vector\<UInt_t\>\>              | index in g4Tree for G4 particle(s) associated with this track (one-to-many matching)
 VertTrackIndices | std::vector\<vector\<UInt_t\>\>              | index in recoTree for track(s) associated with this vertex (one-to-many matching)
 VertTrackEnds    | std::vector\<vector\<Int_t\>\>               | which end of track associated to this vertex is attached to the vertex
 VeeTrackIndices  | std::vector\<vector\<UInt_t\>\>              | index in recoTree for track(s) associated with this vee (one-to-many matching)
 VeeTrackEnds     | std::vector\<vector\<Int_t\>\>               | which end of track associated to this vee is attached to the vertex
 CalTrackIndices  | std::vector\<vector\<UInt_t\>\>              | index in recoTree for track(s) associated with this ECal cluster (one-to-many matching)