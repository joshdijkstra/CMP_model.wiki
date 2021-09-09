This project bases the generation and simulation of events on particles and interactions described in the UFO (Universal FeynRules Output) file provided.

A UFO includes all particle and interactions parameters, such as mass, charge, yukawa coupling constants, etc. This will be modified along the way to tweak such parameters and test different models. The information for the particles can be found within the [UFO], here you can edit the parameters of the particles.

# Particles

Here are the relevant particles introduced for the project.

| Particle | Symbol | LHA Code | MC Code  |   
|------|--------|----------|----------|
| Chi | χ     | 200001   | 1000024  |    
|  S  |    S+    |   5000001       |     1000037     |     
| Psi  |     ψ   |     200000     |     1000022     |    
| Heavy Electron Neutrino|   NN1  |  200002      | 1000012         |          |   
| Heavy Muon Neutrino  |     NN2   |   200003       |     1000014     
| ​Heavy Tau Neurtrino|   NN3       |   200004       |  1000016 |

# Parameters

Parameters for the particles can be changed by editing the [parameters][parameters] file, the most significant parameters for the model are the masses and particles widths of the BSM particles in the table above. Note that the Scalar (S) is characterised by "phi" and in order to change the mass of the scalar edit value of the parameter called "Mphi1".  

```
Mphi1 = Parameter(name = 'Mphi1',
                  nature = 'external',
                  type = 'real',
                  value = 65,
                  texname = '\\text{Mphi1}',
                  lhablock = 'MASS',
                  lhacode = [ 5000001 ])
```

When editing parameters you also must change the values in the [extra][extra] file to match the values in the UFO to be able to run the simulation correctly. The `extra.mod` file should have the following format (where W stands for Width and M for Mass):

```
M 1000024	2.00E+02	+0.0E+00	-0.0E+00	chi	+
W 1000024	1.00E+00	+0.0E+00	-0.0E+00	chi	+
M 1000037	6.50E+01	+0.0E+00	-0.0E+00	phi	+
W 1000037	2.09E+01	+0.0E+00	-0.0E+00	phi	+
M 1000022	1.30E+02	+0.0E+00	-0.0E+00	psi	0
W 1000022	1.00E+00	+0.0E+00	-0.0E+00	psi	0
```

# Particle Hack

Our BSM particles are not part of the recognised scheme used for particle simulation so we need to hijack our particles onto identifiers for particles the system understands. The method to implement this particle hijacking, is to take all the instances of the original LHA codes written out by MadGraph in the temporary events files, and replace them one for one with the Monte Carlo code indicated in the table above. Special care must be taken to ensure the correct amount of whitespace is used, as the program is sensitive to this sort of information. When adding antiparticles (the negative value of the MC code), the negative sign takes up space which must be accounted for to provide exactly a string with a length of nine. [MadGraph][MadGraph] includes the code for this on lines 98-126.

```
init = True
lhacodes = ['200001','5000001','200000','200002','200003','200004',       '-200001','-5000001','-200000','-200002','-200003','-200004']
MC_codes = ['  1000024','  1000037','  1000022','  1000012','  1000014',' 1000016',  ' -1000024',' -1000037','  1000022',' -1000012',' -1000014',' -1000016']

for line in oldlhe:
    if init==True:
        for x in range(len(lhacodes)):
            if lhacodes[x] in line:
                line = line.replace(lhacodes[x],MC_codes[x])
        newlhe.write(line)
        if '</init>' in line:
            init = False
    else:
        newline=line.rstrip('\n')
        columns=newline.split()
        pdgid=columns[0]
        no_change=True
        for old_particle, new_particle in zip(lhacodes,MC_codes):
            if(pdgid==old_particle):
                part1=new_particle
                part2=line[10:]
                newlhe.write(part1+part2)
                no_change=False
        if no_change:
            newlhe.write(line)


oldlhe.close()
newlhe.close()
```


[UFO]: https://github.com/joshdijkstra/CMP_model/tree/master/gen/genProcess/DM
[Parameters]: https://github.com/joshdijkstra/CMP_model/tree/master/gen/genProcess/DM/parameters.py
[extra]: https://github.com/joshdijkstra/CMP_model/blob/master/simReco/data/extra.mod
[MadGraph]: https://github.com/joshdijkstra/CMP_model/tree/master/gen/genProcess/MadGraphControl_DM.py
