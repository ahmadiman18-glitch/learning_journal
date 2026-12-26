# Motion Planning

 ## 1 Motivation
 Generation of a __collision-free trajectory__ with respect to various __goals__ and __constraints__.

 ## 2 Fundamentals of Trajectory Generation
  ### 2.1 Trajectory Planning
  1. Trajectory: Mapping from time to robot configuration.
  2. Trajectory Generation: For discrete points are given, find trajectory that is continuous in time.
  3. Path: Sequence of robot configuration.
  4. Time Scaling: When are these configurations reached? 
  5. Trajectory: Combination of Path and Time Scaling.
  ### 2.2 Basic Approach for Trajectory Calculations
  1. Select parameterizable function (e.g., linear acceleration)
  2. Calculate acceleration, velocity, and position by integration or derivation
  3. Choose parameters to meet start and end conditions
  <img width="965" height="200" alt="image" src="https://github.com/user-attachments/assets/68c45663-2652-473d-8294-94dbf68714d5" />

  ### 2.3 Velocity Profiles
  1. Ramp profiles
  2. Sinoid profiles

  ### 2.4 Interpolation Types
  1. Asynchronous PtP
  2. Synchronous PtP
  3. Alternatives
  <img width="1045" height="608" alt="image" src="https://github.com/user-attachments/assets/3f4fb9a4-b6ab-42b2-a1ad-417349161c5a" />

 ## 3 Fundamentals of Motion Planning
  ### 3.1 Problem Statement
  1. Configuration: a complete specification of the position of every point on the robot.
  2. Configuration Space (C-Space): the space of all possible configurations.
  3. Aim: Generate a trajectory from a start to a goal, while avoiding collisions
   #### Given:
   1. Configuration space
   2. Start configuration
   3. Goal configuration
   #### Required:
   1. Continuous trajectory with respect to constraints, quality criteria, and secondary and boundary conditions
  ### 3.2 Definitions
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

  ### 3.3 Concept formation
  1. Path Planning (for mobile robots)
  2. Motion Planning (multi-body systems)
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

 ## 4 Path Planning for Mobile Robots
  ### 4.1 Graph-based
  1. Given:<br>
     1.1 2D world model (e.g., road map)<br>
     1.2 Start and goal position __q<sub>start</sub>__ and __q<sub>goal</sub>__
  2. Desired: Path from __q<sub>start</sub>__ to __q<sub>goal</sub>__
  3. Approach:<br>
     3.1 Construct a graph G in C space<br>
     3.2 Map __q<sub>start</sub>__ and __q<sub>goal</sub>__ to the nearest vertices __q'<sub>start</sub>__ and __q'<sub>goal</sub>__ (nearest neighbor)<br>
     3.3 Search for a path from __q'<sub>start</sub>__ to __q'<sub>goal</sub>__ <br>
     3.4 Search for a path between __q<sub>start</sub>__ and __q'<sub>start</sub>__ , and between __q<sub>goal</sub>__ and __q'<sub>goal</sub>__
     <img width="1056" height="611" alt="image" src="https://github.com/user-attachments/assets/350e1cfd-be42-4c0b-bc9d-9835b62eae2d" />
  4. Steps:
     4.1 Generation of the Graph G
     4.2 Search in G

   #### 4.1.1 Generation of the Graph G
   ##### 4.1.1.1 Retraction methods, e.g., Voronoi Diagrams
   <img width="1056" height="611" alt="image" src="https://github.com/user-attachments/assets/da8bd911-bd55-4f47-a643-74d1b8e507fe" />
   <img width="1056" height="611" alt="image" src="https://github.com/user-attachments/assets/406bcb42-4d22-4db0-a9fc-dc239fc52306" />

   ##### 4.1.1.2 Visibility graph
   <img width="1056" height="611" alt="image" src="https://github.com/user-attachments/assets/7b0b842e-2dd0-4429-b4bb-24ddacb7da41" />
   <img width="1056" height="611" alt="image" src="https://github.com/user-attachments/assets/504ca432-2d16-4609-99cc-e53f8b3bb311" />
   <img width="1056" height="611" alt="image" src="https://github.com/user-attachments/assets/18debc34-864e-4f70-8ddd-a3f465fd5968" />

   ##### 4.1.1.3 Cell Decomposition
   Approach:<br>
    1. Decompose free space into cells<br>
    2. Represent the spatial layout in adjacency graph<br>
    3. Search optimal path from __q<sub>start</sub>__ to __q<sub>goal</sub>__<br>
   ###### 1. Exact Cell Decomposition
   <img width="1047" height="607" alt="image" src="https://github.com/user-attachments/assets/5f438fae-a479-48c0-adab-098398f2a6fa" />
   <img width="1047" height="607" alt="image" src="https://github.com/user-attachments/assets/7cb33ed1-2a47-4065-9cbc-b0636649f3fe" />

   ###### 2. Approximate Cell Decomposition
   <img width="1047" height="607" alt="image" src="https://github.com/user-attachments/assets/b88a28a1-0d56-4b25-b94d-853db94728ca" />
   <img width="1047" height="607" alt="image" src="https://github.com/user-attachments/assets/04acbad4-548e-474d-9aac-d45a8e24b58c" />

   #### 4.1.2 Search in G
   ##### 4.1.2.1 Tree search:<br>
   1. Representation of the configuration space as a Quadtree<br>
   2. Motion Planning:<br>
      1. Finds cells contain start and goal configuration
      2. Connect adjacent free cells from start to goal
      3. Collision-free path planning from start to goal
      <img width="1047" height="607" alt="image" src="https://github.com/user-attachments/assets/4eb21fdb-c957-4080-a20f-861695915cf1" />

   ##### 4.1.2.2 A*
  ### 4.2 Potential fields

 ## 5 Motion Planning for Manipulators
  ### 5.1 Probabilistic Roadmaps (PRM)
  1. Definition<br>
     1.1 Multi-query in static environment<br>
     1.2 Approximate the free space by a graph (roadmap)
  2. PRM Algorithm<br>
     2.1 Step 1 - Sampling: Create a collision-free graph by choosing random points (sampling)<br>
     2.2 Step 2 - Query: Connect __q<sub>start</sub>__ and __q<sub>goal</sub>__ to the graph. Search a path from __q<sub>start</sub>__ to __q<sub>goal</sub>__ (e.g., using A*)
     <img width="633" height="401" alt="image" src="https://github.com/user-attachments/assets/0befe182-2fea-4cc8-9930-3c21ccea37e7" />
     <img width="1097" height="477" alt="image" src="https://github.com/user-attachments/assets/79321b7f-d053-462b-af12-b04afea5df9a" />

  3. Characteristics<br>
     3.1 Well suited for static envirnments<br>
     3.2 Construct the graph once with multi-query<br>
     3.3 Randomized approach to cunstruct the graph (probabilistic) - Avoiding exponential growth in runtime dependent on the dimension of the configuration space.<br>
     3.4 Strongly depends on sampling strategy<br>
     3.5 Not complete, as the graph only approximates the free space.
     
  4. Sampling Strategies
     <img width="1097" height="477" alt="image" src="https://github.com/user-attachments/assets/f786e28e-fd57-4c37-a37d-bb88bd98baba" />

  ### 5.2 Dynamic Roadmaps (DRM)
  1. Definition<br>
     Multi-query for given kinematic chain
  2. Steps<br>
     2.1 Step 1 - Preprocessing<br>
         2.1.1 Sampling: Create a collision-free roadmap by randomly sampling points (graph).<br>
         2.1.2 Approximation of the workspace by voxels (cubes).<br>
         2.1.3 Mapping voxels to roadmap (vertices and edges).<br>
     <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/ce0a7a22-573b-4019-9ebc-cdc962c11e08" />

     2.2 Step 2 - Query<br>
         2.2.1 Identify voxels with obstacle<br>
         2.2.2 Adjust the roadmap<br>
         2.2.3 Plan with adjusted roadmap
     <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/8b38b25e-daf2-4aaf-b682-d36ee71d1279" />

  3. Distance Aware Dynamic Roadmap (DA-DRM)<br>
     3.1 Background<br>
     DRM searches for the shortest path which makes path often is close to obstacles. The idea of DA-DRM is considering the distance to the obstacles by doing:<br>
      3.1.1 Define safety margin: Disable the roadmap edges and vertices in occupied voxels.<br>
      3.1.2 Calculate the distance to obstacles for voxels that are close to obstacles.<br>
      3.1.3 Assign higher weight to edges of the roadmap which pass through such voxels.
      <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/0761b871-3f55-4dc4-93f3-f7edd4336f72" />
      <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/5ff8d61b-4446-4c77-8b07-1a4347794379" />
      <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/ea5defe0-c763-47d8-8afd-c70d4cd5b0d8" />



  ### 5.3 Rapidly-exploring Random Trees
  1. Definition
  <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/ce5c38e8-26d3-45f6-9c57-ca3835346e2f" />
  2. Principle
  <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/18f96d56-0103-4aec-b27e-c46e4bdd5521" />
  <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/2ddc3560-42cb-48ee-bdf1-0f27866c2186" />
  3. RRT - Probabilistically Completeness<br>
     3.1 RRTs are probabilistically complete<br>
     3.2 Intuition: T explores uniformly in the configuration space<br>
     3.3 The probability of a node in T to be expanded is proportional to the size of its Voronoi region. Larger Voronoi regioin are preferred for tree expansion.
     <img width="1083" height="332" alt="image" src="https://github.com/user-attachments/assets/1507b557-8006-4c41-b901-81c0590fcb71" />

  
  ### 5.4 Extensions of RRT
   #### 5.4.1 Constrained RRT
   #### 5.4.2 RRT*
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/e6308be7-dad6-42f5-81e9-fd1cdce1b6d4" />
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/a7390a5f-84d4-4978-b9f0-a9cbf62e035b" />
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/17f3ba0a-db9b-4076-942d-44c4e7e84109" />
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/528982ee-d0a2-4467-8b8e-71a7ba71591d" />
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/3beaad77-5ace-460e-9b07-b52eb620a97e" />
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/7594cf6b-9b54-441e-96b8-e67b03e3d9b9" />
   <img width="1189" height="689" alt="image" src="https://github.com/user-attachments/assets/b934b708-6b2d-4c3c-813d-d6046eee151c" />

   #### 5.4.3 Narrow Passages
   ##### 5.4.3.1 Dynamic Domain RRT
   ##### 5.4.3.2 Bridge Sampling
