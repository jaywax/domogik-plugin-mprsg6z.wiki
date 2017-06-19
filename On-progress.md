The first zone is used as master for sensors of all the params

* v_zone.name
* v_zone.childs
* v_zone.useable
* v_zone.pa
* v_zone.pr
* v_zone.mu
* v_zone.dt
* v_zone.vo
* v_zone.tr
* v_zone.bs
* v_zone.bl
* v_zone.ch
* v_zone.ls


The first p_zone indicated in the v_zone.childs is the master. All the sensors values of the others
p_zones in the same v_zone will be equal to it. 

A physical zone (p_zone) can be linked to different v_zone, but can be active with one v_zone at a time.
To do so, we need special parameters with p_params{} called slaveof and slavenow.

p_zone.slaveof = "Updated at v_zones's creation/modification/deletion time. It store the name of the v_zone linked, separated by coma". Example : p_zone.slavof="cuisine,salon/cuisine/salle à manger,bas"
p_zone.slavenow = "Updated at the activation of a v_zone, when PR receive 00 or 01"


Example : 

1 vzone (cuisine) : 	(v_zone.name="cuisine" 				v_zone.childs="11" 		v_zone.useable=true)
1 vzone (bas) : 	(v_zone.name="salon/salle à manger/cuisine" 	v_zone.childs="11,12,13"	v_zone.useable=true)


We decide to activate the vzone "cuisine" :
1) To do so, we activate the PR of the v_zone (PR=01) 
2) We check if the param v_zone.useable is set to true. If ok, we continue.
3) For each v_zone.childs we check the param p_zone.slavenow is empty. If ok, for each name's zone of p_zone.slaveof, we update the v_zone.useable
