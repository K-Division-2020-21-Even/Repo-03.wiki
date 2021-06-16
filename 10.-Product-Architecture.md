## FUNCTION CLUSTERING:-

|SL.No|MOVEMENT|CARRYING THE OBJECT|BUILD|PARTS AVAILABILITY|SENSING|
|-----|--------|-------------------|-----|------------------|-------|
|1|Movement in Forward/Backward|A tray above the Bot to hold the Objects|Switch On/Off|Screen to Display|Reciveing the Signal|
|2|Movement in left/Right |Proper Base Support to Hold the Tray|Obstacle Detection|Webcam to Capture the Patient|Detecting the Obstacles using Sensors|
|3|Maintaing the Speed by Motors|Supporting clips to hold the object|Overload indication|Audio Output Speakers|Identifying the Gestures|
|4|||Direction indication|||

## Subsystems List:
|sl.No|Subsystems|
|-----|----------|
|1|     Movement|
|2|Carrying the Objects|
|3|Indication|
|4|Interaction With Patients|
|5|   Sensing|


## Interaction Between the Subsystems:-

|Movement|Carrying|Indication|Interaction|Sensing|
|--------|--------|----------|-----------|-------|
|Energy |	                        +	|0	|0	      |                  +|
|Data |	    0	           |             +	|                        +	|                        +|
|Material|	                      +	|0	|0|	0|


|Carrying|Indication|Interaction|Sensing|Movement|
|--------|--------|----------|-----------|-------|
|Energy |	                        +	|0	  |                      +	|                        +|
|Data 	|                        +	         |               +	               |         +|	0|
|Material|	0	              |          +	|0	      |                  +|

|Indication|Interaction|Sensing|Movement|Carrying|
|--------|--------|----------|-----------|-------|
|Energy |	                        +	|                        +|	0	              |          +|
|Data 	  |                      +	|                        +	|                        +	        |                +|
|Material	|0|	0|	0	|0|

|Interaction|Sensing|Movement|Carrying|Indication
|--------|--------|----------|-----------|-------|
|Energy |	                        +	|0	|0	|                        +|
|Data 	|                        +	|                        +	|                        +|	                        +|
|Material|	0	|0	|                        +|	0|


|Sensing|Movement|Carrying|Indication|Interaction
|--------|--------|----------|-----------|-------|
|Energy |	                        +|	                        +|	                        +|	                        +|
|Data 	 |                       +	     |                   +	               |         +	                        |+|
|Material|	0|	0	|0	|0|
