> Want to learn the fundamentals of behavior trees? Check out my tutorial, [Get Started With Behavior Trees in Unity](https://yecats.github.io/2020/11/16/Get-started-with-behavior-trees.html).

The **Standard Nodes** sample project contains a set of standard behavior tree nodes that can be used for your game. You can import it into your project through Package Manager. 

![](https://github.com/Yecats/UnityBehaviorTreeDebugger/blob/main/Wiki/Images/sample_project_import_standard_nodes.png)

Here's what you need to know:

1. There are 11 specialized composite and decorator nodes.
2. When creating new nodes, make sure to inherit from `Composite`, `Condition` and `Decorator` when creating new nodes of those types. 
3. Action/Leaf nodes can be inherited from `Node` directly.
4. Make sure to configure the settings file!

## General
There are two general node types:

| Name      	| Description                                                                                                                                       	|
|-----------	|---------------------------------------------------------------------------------------------------------------------------------------------------	|
| [Node](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Node.cs)      	| Base class for all node types - Everything should ultimately derive from this.                                                                    	|
| [Condition](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Condition.cs) 	| Base class for all condition node types. Does not do anything special. Exists so that you can stylize all conditions in the debugger tool easily. 	|

## Composites
Composites are essentially instructions for your behavior tree on how it should run a group of child nodes. 

| Name                 	| Description                                                                                                                                                                                                         	|
|----------------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| [Composite](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composite.cs)            	| Base class for all composite node types.                                                                                                                                                                            	|
| [Selector](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composites/Selector.cs)             	| Runs each child until one of them returns status Success. Will return failure if no child runs successfully.                                                                                                        	|
| [RandomSelector](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composites/RandomSelector.cs)       	| Shuffles the child nodes the first time the behavior tree is constructed (only once). Executes the same as `Selector`                                                                                               	|
| [AlwaysRandomSelector](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composites/AlwaysRandomSelector.cs) 	| Shuffles the child nodes every time it runs for the first time. Executes the same as `Selector`.                                                                                                                    	|
| [Sequence](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composites/Sequence.cs)             	| Will continue to run if all children return the status of Running or Success. Return a status code of Failure if any children return status Failure. Returns status code of Success if all children return Success. 	|
| [RandomSequence](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composites/RandomSequence.cs)       	| Shuffles the child nodes the first time the behavior tree is constructed (only once). Executes the same as `Sequence`.                                                                                              	|
| [AlwaysRandomSequence](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Composites/AlwaysRandomSequence.cs) 	| Shuffles the child nodes every time it runs for the first time. Executes the same as `Sequence`.                                                                                                                    	|
## Decorators
Decorators are a way to alter how an individual node is run. These can range from changing the return status code (`Inverter`) to defining how many times to execute (`Repeater`).

| Name      	| Description                                                                                                 	|
|-----------	|-------------------------------------------------------------------------------------------------------------	|
| [Decorator](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorator.cs) 	| Base class for all decorator node types. Supports a single child.                                           	|
| [Delay](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorators/Delay.cs) 	| Executes a timer and then runs the child node once.                          	|
| [Inverter](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorators/Inverter.cs)  	| Inverts the final result of the node - `Success` will return `Failure` and `Failure` will return `Success`. 	|
| [Repeater](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorators/Repeater.cs)  	| Run the child node a specified amount of times before exiting.                                              	|
| [Succeeder](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorators/Succeeder.cs) 	| Returns `Running` status if running otherwise returns the `Success` status. Never the `failure` status.     	|
| [Timer](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorators/Timer.cs)     	| Run the child node a specified amount of time in seconds.                                                   	|
| [UntilFail](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreevisualizer/Samples~/Standard%20Nodes/Decorators/UntilFail.cs) 	| Continues to run the child node until the child returns a status of `Failure`.                              	|
