Associations between GArAna data products in different trees or the same tree are encoded in the index of the object in the current tree entry. The Backtracker class in garana/Utility facilitates all types of associations in GArAna. Give Backtracker the index of the object in hand, a track for example. There is a Backtracker method that takes this track index and returns the index of the neutrino that produced it.

![](https://github.com/DUNE/garana/blob/develop/doc/garana_associations.png)

Truth-level energy deposit info stashed in GaranaProducts. To make a reco object-to-G4Particle association, it is currently a requirement that there is at least one G4Particle that contributes more than 50% of the total energy associated with the reco object.


