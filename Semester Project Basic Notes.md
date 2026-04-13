- **ECS SYSTEM**
	- Entity
	- Component
	- System
# Entity
World is made of entities, everything you see is entity except the background tiles generated, on entities you can attach components 
# -> Components
Components are mainly data holders, NO METHODS INSIDE OF THEM, 
# System
System is what brings everything to life, for ex. you have 
TransformComponent - Carries X, Y, Width, Height
Then you have Input System which handles input, sets velocity on velocity components, then movement system just "transforms" the player to different position based on the velocity

# Core
Then there is core which is not part of the system and inside of the core are things like Render, RenderLayers, Game, Game instantiation --> Everything is more complex no need of understanding when doing simple tasks, only thing from this required to understand is where do you create each entity, and where do the things render!


## Commands for adding remote
NOTE: BE AWARE DONT PUSH TO JUST ONE BRANCH, CAUSE IT WILL FUCK MY COWORKER UP 
`git remote add gitlab https://gitlab.kyberna.cz/dusek.matej/minirpg-semester-project-2026.git`
`git remote add github https://github.com/dusekmatej/miniRPG-2-semester-2026.git`