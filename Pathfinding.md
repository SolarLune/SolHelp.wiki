Pathfinding via Nodes, NodeMaps, and Paths should at least be usable at this point. Here's a demo code snippet.

```java
public class Pathfinder extends GameObject {

	NodeMap nodeMap = new NodeMap();
	
	Path myPath;
	
	@Override
	public void init() {
		super.init();
		
		for (GameObject g : scene.objects) {
		
			if (g.props.containsKey("node")) {
			
				nodeMap.addNode(new Node(g));
				
			}
		
		}
		
		nodeMap.updateNeighbors(0, 2, false, true);  // Create neighbor links between nodes that are
        // at minimum 0 Blender Units away from each other, at maximum 2 Blender Units away from each other,
        // not going in just straight lines, and with raytests to ensure no solid objects are 
        // between the nodes	
		
		myPath = nodeMap.getPathTo(scene.objects.get("Goal").position(), position()); 
        // Get a Path object from the start to a Goal object
			
	}
	
	@Override
	public void main() {
		super.main();
	
		float moveSpd = 0.05f;
		
		if (myPath != null) { 
		
			Vector3f diff = myPath.currentStep().minus(position());
			diff.length(moveSpd);
			move(diff); // Move toward the current step on the path
			
			if (myPath.currentStep().minus(position()).length() <= moveSpd) 
				myPath.gotoNextStep();  // Goto the next one when close enough
			
			if (myPath.reachedEnd) {
				myPath.reverse(); // Reverse the path when it's completed, and start again.
				myPath.gotoStep(0);
			}
			
		}
		
	}
	
}

```

The idea is to place GameObjects in Blender that represent your Nodes, then loop through those nodes in code when the game starts and add Node objects for them. Once you've done that, you add them to a NodeMap. You call updateNeighbors() on the NodeMap to create neighbor links between each node as you desire. You can use debugDraw to draw the relationship lines between each node, but this requires that you have an object called "Cube" somewhere in your scene (for now at least; it'd be nice to do in code).

Anyway, after that, you call getPathTo() on the NodeMap to get a Path object, which represents all of the nodes the object would have to cross to get from one point to another.

Once you've got a Path, you use the path's currentStep() function to see what's the next position to head to, and call gotoNextStep() when you reach that point to continue on the path. You can check the path's reachedEnd field to see if you've reached the end of the path. The Path object also has a reset and reverse function for when you want to change it.