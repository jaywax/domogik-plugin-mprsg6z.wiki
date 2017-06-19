The first zone is used as master for sensors of all the params

v_zone.name
v_zone.childs
v_zone.useable
v_zone.pa
v_zone.pr
v_zone.mu
v_zone.dt
v_zone.vo
v_zone.tr
v_zone.bs
v_zone.bl
v_zone.ch
v_zone.ls


The first p_zone indicated in the v_zone.p_zones is the master. All the sensors values of the others
p_zones in the same v_zone will be the same.

A physical zone (p_zone) can be linked to different v_zone, but can be active with one v_zone at a time.
To do so, we need special parameters with p_zones p_params{} called slaveof and slavenow.

p_zone.slaveof = "Updated at v_zones's creation/modification/deletion time. It store the name of the v_zone linked, separated by coma". Example : p_zone.slavof="cuisine,salon/cuisine/salle à manger,bas"
p_zone.slavenow = "Updated 


Example : 

1 vzone (cuisine) : 	(v_zone.name="cuisine" 				v_zone.childs="11" 		v_zone.useable=true)
1 vzone (bas) : 	(v_zone.name="salon/salle à manger/cuisine" 	v_zone.childs="11,12,13"	v_zone.useable=true)


We decide to activate the vzone "cuisine" :
1) To do so, we activate the PR of the v_zone (by  
2) We check if the param useable is set to true. If ok, we continue.
3) We check if all the v_zone.childs have their param p_zone.master, and if ok, we put the name of the zone cuisine. The p_zone('11') is locked
