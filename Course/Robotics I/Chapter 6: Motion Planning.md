# Motion Planning

 ## Motivation
 Generation of a __collision-free trajectory__ with respect to various __goals__ and __constraints__.

 ## Fundamentals of Trajectory Generation
  ### Trajectory Planning
  1. Trajectory: Mapping from time to robot configuration.
  2. Trajectory Generation: For discrete points are given, find trajectory that is continuous in time.
  3. Path: Sequence of robot configuration.
  4. Time Scaling: When are these configurations reached? 
  5. Trajectory: Combination of Path and Time Scaling.
  ### Basic Approach for Trajectory Calculations
  1. Select parameterizable function (e.g., linear acceleration)
  2. Calculate acceleration, velocity, and position by integration or derivation
  3. Choose parameters to meet start and end conditions
  <img width="965" height="200" alt="image" src="https://github.com/user-attachments/assets/68c45663-2652-473d-8294-94dbf68714d5" />

  ### Velocity Profiles
  1. Ramp profiles
  2. Sinoid profiles

  ### Interpolation Types
  1. Asynchronous PtP
  2. Synchronous PtP
  3. Alternatives
  <img width="1045" height="608" alt="image" src="https://github.com/user-attachments/assets/3f4fb9a4-b6ab-42b2-a1ad-417349161c5a" />

 ## Fundamentals of Motion Planning
  ### Problem Statement
  1. Configuration: a complete specification of the position of every point on the robot.
  2. Configuration Space (C-Space): the space of all possible configurations.
  3. Aim: Generate a trajectory from a start to a goal, while avoiding collisions
   #### Given:
   1. Configuration space
   2. Start configuration
   3. Goal configuration
   #### Required:
   1. Continuous trajectory with respect to constraints, quality criteria, and secondary and boundary conditions
  ### Definitions
  1. Workspace obstacle
  <img width="103" height="204" alt="image" src="https://github.com/user-attachments/assets/b60aa925-1c7b-46f1-aa83-7da82722a076" />

  3. Configuration space obstacle (C-Obastacle)
  <img width="204" height="233" alt="image" src="https://github.com/user-attachments/assets/a5103b65-baa6-4549-a717-30dd3b919046" />

  5. Obstacle space (C-Obstacle Region)
  <img width="209" height="94" alt="image" src="https://github.com/user-attachments/assets/69de96fb-d587-49d2-a3f9-265ed590b8e2" />

  6. Free Space
  <img width="479" height="54" alt="image" src="https://github.com/user-attachments/assets/af8c98c2-adc3-44be-9e48-795f240b61b1" />

  8. Computation cost for calculating the free space
  <img width="836" height="285" alt="image" src="https://github.com/user-attachments/assets/5f885808-aba7-4bbb-a2d8-1dffae61a24c" />
  <img width="859" height="518" alt="image" src="https://github.com/user-attachments/assets/565d2f4b-cd0c-44b6-b275-184bbb8c44c4" />

  9. Environment model: Exact, approximated
  <img width="913" height="446" alt="image" src="https://github.com/user-attachments/assets/75fa997f-581c-4b8e-8c9d-c74e0e3b97d0" />

  ### Concept formation
  1. Path Planning
  2. Motion Planning
  3. Constraints:<br>
     3.1 Global constraints: Limit the valid configuration space<br>
     3.2 Local constraints: Limit the transitions between configurations
  5. Complexity: PSPACE-complete problem.
  6. Complete Algorithm: finds at least one solution for a problem, or determines in finite time that no solutions exists.
  7. Randomized Algorithm: uses randomized values to speed up processing. They often make use of heuristics.
  8. Resolution complete algorithm: an approximate algorithm whichs is completed for a discrete problem.
  9. Probablististically complete algorithm: finds at least one solution if it exists. It cannot determine if there is no solution.

  ### Problem Classes
  1. Class a:<br>
     1.1 Known: Complete world model, complete set of constraints<br>
     1.2 Required: collision-free trajectory from start to goal state
  2. Class b:<br>
     2.1 Known: Incomplete world model, incomplete set of constraints<br>
     2.2 Required: Collision-free trajectory from start to goal state<br>
     2.3 Problem: Collision with unknown objects
  3. Class c:<br>
     3.1 Known: Time-variant world model (moving obstacles)<br>
     3.2 Required: Collision-free trajectory from start to goal state<br>
     3.3 Problem: Changing obstacles in time and space
  4. Class d:<br>
     4.1 Known: Time-variant world model
     4.2 Required: Trajectory to moving goal
     4.3 Problem: Changing goal states in time and space
  5. Class e:<br>
     5.1 Known: No world model<br>
     5.2 Required: Collision-free trajectory from start to goal state<br>
     5.3 Problem: Mapping
  7.  
