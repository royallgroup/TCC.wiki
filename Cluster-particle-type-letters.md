The "s" cluster storage arrays store the identity of each particle for each cluster type. These letters are exposed when printing XYZ files, either containing all particles or just cluster centers. 

The letter "C" means that the particle is not part of that cluster at all. The letter "B" means that a particle is part of a cluster, a letter "O" means a particle is a spindle particle in a cluster. The letter "S" indicates the central particle in a cluster. Since particles can be in multiple clusters, they can be multiple types. In this case the letter is overwritten hierarchically

S -> O -> B -> C

This means that while all centers will always be displayed, spindle particles may be overwritten by the centers of other clusters and particles in clusters that are not spindles or centers may be overwritten by the spindles or centers of other clusters.

Below is a list of all particle types with the order of letters corresponding to the order the particles are stored in the cluster arrays.

* 6Z    - OOOOBB
* 7K    - OOOBBBB
* 8A    - BBBBBBOO
* 8B    - BBBBBBOO
* 8K    - BBBBBBOO
* 9A    - BBBBBBOOO
* 9B    - BBBBBBOOS
* 9K    - BBBBBBOOO
* 10A   - BBBBBBBBOO
* 10B   - BBBBBBOOOS
* 10K   - BBBBBBOOOO
* 10W   - BBBBBBBBBS
* 11A   - BBBBBBBBOOS
* 11B   - BBBBBBOOSBB
* 11C   - SOOBBBBBBBB
* 11E   - OOOOBBBBBBB
* 11F   - BOOOOOOBBBB
* 11W   - BBBBBBBBBBO
* 12A   - SOOBBBBBBBBB
* 12B   - SBOOOOOOBBBB
* 12D   - OOOOBBBBBBBB
* 12E   - OOOOOOBBBBBB
* 12K   - BBBBBBBBOOSB
* 13A   - SOOBBBBBBBBBB
* 13B   - SOOBBBBBBBBBB
* 13K   - SBBBBBBBBBBOO
* BCC9  - SBBBBBBBB
* BCC15 - SOOOOOOBBBBBBBB
* FCC   - SBBOOBBOBBOOO#
* HCP   - Unknown