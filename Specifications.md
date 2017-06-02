Plugin to control Monoprice Amp Multizone MPR-6ZHMAUT ([[https://www.monoprice.com/product?p_id=10761][https://www.monoprice.com/product?p_id=10761]]) by rs232 communication.

* Material's characteristics
- Amp with 6 channel and 6 output (6x6).
- 3 amp can be plug together (1 master + 2 slaves) with special cable. Matrix became 6x18, with 6 channel from the master's amp.
- Each amp can be controlled by 6 wall keypad in addition to rs232 control.

* rs232 protocol
** Parameters
|x|amp's number to control|1..3||
|y|zone's number to control|0..6|0 = all zones of the amp|
|aa|PA|??||
|bb|PR|Power Control|00 = off, 01 = on|
|cc|MU|Mute Control|00 = off, 01 = on| 
|dd|DT|Do Not Disturb Control|00 = off, 01 = on|
|ee|VO|Volume Control|00..38|
|ff|TR|Treble Control|00..14|
|gg|BS|Bass Control|00..14|
|hh|BL|Balance Control|00..20|
|ii|CH|Source Channel Control|01..06|
|jj|LS|Keypad Connected Status|??| 
** Commands
|Type|Start Caracter|
|----+--------------|
|Query status|"?"|
|Order|"<"|
|Amp's response|">"|

*** Query Status
#+BEGIN_EXAMPLE 
# Status of all parameters of all zone of one amp 
?x0
>x0aabbccddeeffgghhiijj

# Example : Status of all parameters of all zone of amp1 :
?10
>1100000000060910100100
>1200000000061011100100
>1300000000061012100100
>1400000000190911100100
>1500000000200707100100
>1600000000200707100100

# Status of all parameters of one zone of an amp 
?xy
>xyaabbccddeeffgghhiijj
# Example : Status of all parameters of zone 2 of amp3 :
?32
>3200000000061011100100

# Status of one parameter of one zone of an amp 
?xy[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]
>xy[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
# Example : Volume's value of the zone 4 of amp 1
?14VO
>14VO22

# Status of one parameter of all zones of an amp
?x0[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]
>x1[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
>x2[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
>x3[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
>x4[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
>x5[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
>x6[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
# Example : Volume's value of all zone of amp 2
?20VO
>21VO12
>22VO00
>23VO22
>24VO08
>25VO24
>26PR13
#+END_EXAMPLE
*** Order
#+BEGIN_EXAMPLE
# Set one parameter of one zone of an amp with value $$
>xy[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
# Example : Set the zone3's amp2 volume to 16
<23VO16

# Set one parameter of all zones of an amp with value $$
>x0[aa|bb|cc|dd|ee|ff|gg|hh|ii|jj]$$
# Example : Set the Balance to 10 for all zones of amp1
<10BL10
#+END_EXAMPLE