We created four DART environments to closely match those MuJoCo environments from OpenAI Gym:

* Cart-pole: The model used in DART is identical to the one in MuJoCo. 

* Hopper: MuJoCo has a unique parameter called "armature" which is applies to the joints of the hopper. When comparing to DART, we set the armature value to zero. 

* Reacher: MuJoCo applies nonzero armature to the joints of the reacher as well. When setting the armature to zero, MuJoCo exhibits unstable behaviors. To match the effect of joint armature, we add joint stiffness and damping in DART.

* 2D Walker: 


This table compares the average and variance of the reward between DART and MuJoCo. We use TRPO provided by rllab to train all the examples below.

|           | DART (ave)      | DART (var)     | MuJoCo (ave)    | MuJoCo (var)    |
|-----------|-----------------|----------------|-----------------|-----------------|
| Cart-pole |                 |                |                 |                 |
| Reacher   |                 |                |                 |                 |
| Hopper    |                 |                |                 |                 |
| 2D walker |                 |                |                 |                 |


Given the various differences in DART and MuJoCo, we are curious about whether a policy trained in one environment created by a physics engine can be transferred to another environment. Below we show the results of policies trained in DART and tested on MuJoCo and vice versa.