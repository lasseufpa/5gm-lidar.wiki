### To generate the inputs and outputs you'll need the InSite's and Blensor's results, given below:

https://nextcloud.lasseufpa.org/remote.php/webdav/5GM/LIDAR/GitHub%20files/insite_blensor/noOverlappingTx4m_s1130.zip  

https://nextcloud.lasseufpa.org/remote.php/webdav/5GM/LIDAR/GitHub%20files/insite_blensor/blensor_compressed_valids_scans.zip  

### How to convert InSite into MIMO channels  

Assume the InSite data is at folder 
D:\insitedata\noOverlappingTx4m_s1130 (where 1130 is the SUMO random seed). Another alternative is to name as
D:\insitedata\simul45_20180915  (format is year, month, day).

We have the following subtasks:
1. Channel generation: Convert InSite channel data in a database (episodedata.db) and also into files that can be easily read by Python (npz) and Matlab (hdf5)
2. Lists: Create two lists of text files. The first indicates all valid and invalid receivers, while the second deals only with the valid receivers and also informs the LOS and NLOS ones.  

#### Channel generation  

Is need the episodedata.db corresponding to the RT simulations  

[cd D:\github\5gm-rwi-simulation](https://github.com/lasseufpa/5gm-rwi-simulation)  

Consider deleting any file named episodedata.db in the current folder. 

In other words, check if you have a file name episodedata.db in this (current) folder. If you have, consider that the script todb.py appends the new data into an existing episodedata.db  file. So, you may want to move it to another folder or delete it in case you want to generate a new file, from scratch.

`python todb.py D:\insitedata\noOverlappingTx4m_s1130`  

In the end you know how many episodes were processed and should take note of that because it will be requested, e.g.
```
Processed episode: 2086 scene: 1, total 2086
Warning: could not find file  D:\insitedata\noOverlappingTx4m_s1130\run02086\study\model.paths.t001_01.r002.p2m  Stopping...

Processed  2086  scenes (RT simulations)
```  
In the case above there was N=1 scene per episode, but in general there are more than 1 scene per episode (N>1).

A file episodedata.db was created in current folder. Rename and move it to its final folder.

2. Write the ray information as both npz and hdf5 files. Write to folder ./insitedata. Note that all data is written and if the Tx / Rx pair is not valid, NaN are used.

First you need to edit and change variables such as numScenesPerEpisode.

[cd: D:\github\5gm-data ](https://github.com/lasseufpa/5gm-data)  

Copy the episodedata.db to the current folder. You may have different .db files:
```
D:\github\5gm-data>dir *.db
 O volume na unidade D é Data
 O Número de Série do Volume é 1CBF-8747

 Pasta de D:\github\5gm-data

19/09/2018  17:55       189.898.752 episodedata.db
19/09/2018  17:55       189.898.752 episodedata_correct_tx4m.db
11/06/2018  23:34       568.399.872 episodedata_e116.db
23/07/2018  16:53       382.160.896 episodedata_e119.db
12/09/2018  23:25       225.923.072 episodedata_flat_new_marcus.db
10/09/2018  23:20       162.029.568 episodedata_longepisodes.db
15/08/2018  11:47       189.792.256 episodedata_no_cir_overlap_tx4m.db
12/08/2018  02:40       143.196.160 episodedata_no_cir_overlap_tx5m.db
15/09/2018  17:56       225.796.096 episodedata_simul45_flat_new_marcus.db
```

Make sure you are using the right episodedata.db and edit convert5gmv1ToChannels.py
to indicate e.g. the output folder. If it is `.\insitedata` you may want to delete
all files before creating new (old files would be overwritten but if there are
less new files than older, you may mix files from 2 distinct simulations in
the same folder):

`del .\insitedata\*`
`mkdir .\insitedata`

`python convert5gmv1ToChannels.py`

Recall that episode.db knows how many rays were obtained (sometimes a number smaller than the maximum of e.g. 25 rays), and
the arrays saved by the script will use NaN when the number of rays is smaller than the maximum. 
One can always check the number of rays by looking at the two lists that will be created later.
At the end, you will find .hdf5 for Matlab and .npz for Python in the output folder and
be able to see how many LOS, NLOS and total valids (Sum) one has:
```
Start time =  62580000  and sampling period =  0.1  seconds
Episode: 2085 out of 2086
['flow7.5020', 'flow7.5021', 'flow7.5022', 'flow7.5023', 'flow8.2489', 'flow8.2493', 'flow9.2527', 'flow9.2528', 'flow9.2529', 'flow9.2531']
 Done: 100.00% Scene: 1 time per scene: 0:06:09.742866 time to finish: 0:00:00
==> Wrote file ./insitedata/urban_canyon_v2i_5gmv1_rays_e2085.npz
==> Wrote file ./insitedata/urban_canyon_v2i_5gmv1_rays_e2085.hdf5
numLOS =  6482
numNLOS =  4712
Sum =  11194
```  
#### Create 4 list  








