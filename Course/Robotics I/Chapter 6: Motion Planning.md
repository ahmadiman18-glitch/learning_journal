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
  ### Concept formation
  ### Problem Classes
