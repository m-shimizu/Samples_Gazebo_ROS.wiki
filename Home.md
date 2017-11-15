This repository is a stack of sample codes for Gazebo and/or ROS , sample models and worlds for Gazebo.  
I will organize samples separately as a ROS package except gazebo models, you can find location of a sample by using "roscd \<Package Name\>". 
Package name of a sample, you can find it in the below table.  
The table including one screen shot by each sample, it will help you to understand samples.  
This wiki page will be updated at adding a new sample.  

|Package Name|Screen Shot|Update Date|Description|Run|G*|R*|M*|
|---|---|---|---|---|---|---|---|
|rubbles|![rubbles image](wiki/img/rubbles.png)|27 Sep.2017|Rubbles in random geometry|roslaunch rubbles spawn_rubbles.launch|Yes|No|-|
|spring|![spring image](wiki/img/spring.png)|18 Oct.2017|A functionable spring model|roslaunch spring spawn_spring.launch|Yes|No|spring|
|fourlegs|![fourlegs image](wiki/img/fourlegs.png)|29 Oct.2017|A walking quadruped robot model|roslaunch fourlegs spawn_fourlegs.launch|Yes|No|fourlegs|
|crawler_robot|![crawler_robot image](wiki/img/crawler_robot.png)|15 Nov.2017|A crawler robot model with a controller software|roslaunch crawler_robot spawn_crawler_robot.launch|Yes|No|crawler_robot|
<!--
|NAME|![NAME image](wiki/img/NAME.png)|DATE|DESC|roslaunch NAME spawn_NAME.launch|GZB?|ROS?|MDL?|
-->


 G*)A package has some codes for Gazebo.  
 R*)A package has some codes for ROS(Almost packages have some launch files for just starting themselves. If a package has no code as ROS node, this column will be filled with "NO").  
 M*)Names of gazebo models which a package has.  

__Repository Mind : "No Effort , No Gain"__  
