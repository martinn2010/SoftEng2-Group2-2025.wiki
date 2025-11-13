In this diagram we can see how our project will be branched -> `GitFlow Architecture`:

![GitFlowArchitecture ISOII](https://github.com/user-attachments/assets/292a4be9-e7ba-4608-95e9-e3e6e70fd6eb)

Our main branch serves as the base from which two additional branches are created: one dedicated to the client system `MainClient` and another to the server system `MainServer`. Within these two branches, each component is developed in its own separate branch. All commits related to a specific component are performed within its corresponding branch.

Each component will have five major commits aligned with the key development stages (such as Requirements, Analysis, Design, Implementation and Testing). Additional minor commits may appear between these stages for fixes or small adjustments. In the diagram, each “bubble” represents one of these primary commits. Testing branches also include commits—one for each test case. All commits must follow the project’s predefined timeline.

For the testing stage, since it proceeds independently, a new branch is created from each component branch to conduct unit tests. Once testing is complete, this testing branch is merged back into its component branch. In a real world scenario, these test branches might include multiple intermediate commits (as shown in the diagram), but to avoid unnecessary version increments and maintain simplicity, we will limit this to a single commit containing the .jar file. After all component branches have been merged into the client and server branches. These exist also a branch called `VPProject` which is goint to contain through all the project the correspondant .vpp projects, which will finally merged back into the main branch once finished.

# Standarisation

To maintain consistency and make the workflow easier to understand, we will establish clear guidelines for naming and publishing both branches and commits.

All component branches must be named `ComponentN_System` being N the number of the component and System the system from where it emerges. For example, for the component number 9 of the Client system, its name would be Component9_Client.

The 5 main commits of each component branch must be named `ComponentN_System_<Innitial letter of the diferent development stages>` as 'Requirements' Phase, replacing N for the component number, System for the system the commit belongs to and 'Requirements' for the appropriate phase. For example, for the Design phase in the component number 9 of the Server system, its name would be Component4_Server_D.

Finally, we considered tagging the main commits with labels that identified the development phase they corresponded to. Although this seemed useful at first, we realized during testing that commit labels cannot be duplicated, which would force us to create overly long and cumbersome names. Since this added complexity without offering real advantages, we ultimately chose not to implement this approach.