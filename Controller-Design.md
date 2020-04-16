Consider a nonlinear system presented by a n-th order scalar differential equation with uncertainty:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/system.png)

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/bounds.png)

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/bounds_b.png)

We define the trajectory tracking error as:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/error.png)

where our goal is to drive ![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/x_tilde_goal.png).

We "Replace" the n-th order problem with an equivalent 1st order problem. Create an intermediate variable s, such that:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/s.png)

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/s123.png)

In finite time, if s remains bounded close to zero, the trajectory error is bounded as follows:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/s_bound.png)

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/s_bound2.png)

The Sliding Condition is defined as:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/sliding_cond.png)

and outside the bounds of s, it may be defined as:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/bl_rate.png)

We determine the control law as follows:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/control.png)
which suffers from control chattering due to the switching function. Example implementation shown in [SlidingMode_sign.mdl](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/SlidingMode_sign.mdl). 

The chattering may be eliminated by using a saturation function instead as follows:

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/u_sat.png)

![](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/images/u_final.png)

Example implementation shown in [SlidingMode_sat.mdl](https://github.com/SMARTlab-Purdue/robustCtrl/blob/master/SlidingMode_sat.mdl).

_**Note: For previous versions of MATLAB (tested MATLAB 2018 and older), please use the .mdl files with 'prev' extension.**_