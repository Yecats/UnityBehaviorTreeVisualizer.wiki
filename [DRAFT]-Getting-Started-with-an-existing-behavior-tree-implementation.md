This guide provides information on how to setup an existing behavior tree to work with the Behavior Tree Visualizer tool.

## Install the package
There are multiple ways that you can install a package through Unity's Package Manager tool. For this project, you can either download the latest releases .zip from the [Releases](https://github.com/Yecats/UnityBehaviorTreeDebugger/releases) tab, or you can point Package Manager directly towards this repository. 

It's recommended that you point Package Manager to the repository, as you will automatically be notified of new releases that way. Here's how you can do it:

1. Go to **Window** > **Package Manager**.
2. Click on the **+** button and choose **Add Package from git URL**.
3. Enter the following URL: https://github.com/Yecats/UnityBehaviorTreeDebugger.git?path=/com.wug.behaviortreedebugger

{INSERT GIF}

The package comes with three optional components that you can install. While none of these are required for this Getting Started, they may still be useful for you:

1. **Standard Nodes** contains a set of standard behavior tree nodes that can be used for your game such as sequencer, selector, timer, etc. Read more [here](https://github.com/Yecats/UnityBehaviorTreeDebugger/wiki/Standard-Behavior-Tree-Nodes).
2. **NPC Behavior Tree - 2020.1** and **NPC Behavior Tree - 2019.4** are sample projects that gives an example on how a simple behavior tree can be setup. In the project, an NPC randomly walks to waypoints and searches for items around it to collect. There are two versions of this project for Unity 2019.4 and 2020.1 due to changes in navigation baking - otherwise everything else is the same. Both samples also require the **Standard Nodes** component to be installed.

## Refactor your project
Generating the graph requires a bit of refactoring so that the Behavior Tree Visualizer can detect your behavior trees. You must:

1. Have your base class inherit from [NodeBase](https://github.com/Yecats/UnityBehaviorTreeDebugger/blob/main/com.wug.behaviortreedebugger/Runtime/NodeBase.cs).
2. Adjust all existing behavior scripts to reference the required properties and method (referenced below). 
3. Update your MonoBehavior to implement the `IBehaviorTree` interface and store a reference to your running behavior tree within the `BehaviorTree` property.

### Steps 1 and 2 - Inherit from NodeBase
Inheriting from NodeBase ensures that anything that the Behavior Tree Visualizer needs to run exists. It also contains the delegate that the tool looks for, which you'll need to trigger on your Node class. Let's take a look at what the class contains:

| Type           	| Name                                 	| Description                                                                                                                                                                                                                                                                                	| Required 	|
|----------------	|--------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|----------	|
| List<NodeBase> 	| ChildNodes                           	| Contains all child nodes of the node. Do not add anything to the list, and it'll be ignored (and thus, treated as a leaf node). Decorators (Inverter, UntilFail, etc.) should only ever have one child and Composites (Sequencer, Selector, etc.) can have as many as they need. 	| Yes      	|
| StatusReason   	| LastNodeStatus                       	| Reference to the last status of the node, such as `Success`, `Failure` or `Running`. Update this each time the node is run. The tool watches for this value and uses it to set the icon and border highlight.                                                                              	| Yes      	|
| string         	| Name                                 	| The friendly name of the title bar of the graph node. If not set, the tool will default to the file name.                                                                                                                                                                                  	| No       	|
| method         	| OnNodeStatusChanged(NodeBase sender) 	| Handles invoking the NodeStatusChangedEventHandler delegate. This should be called every time the `LastNodeStatus` or `StatusReason` properties change.                                                                                                                                    	| Yes      	|
| string         	| StatusReason                         	| Custom message that you want to display on the graph node.                                                                                                                                                                                                                                 	| No       	|

![](https://github.com/Yecats/UnityBehaviorTreeDebugger/blob/main/Wiki/Images/NodeLayout.png)

The [sample projects](https://github.com/Yecats/UnityBehaviorTreeVisualizer/tree/main/com.wug.behaviortreedebugger/Samples~) and [Standard Nodes](https://github.com/Yecats/UnityBehaviorTreeVisualizer/tree/main/com.wug.behaviortreedebugger/Samples~/Standard%20Nodes) scripts contain several examples of implementation. For ease, here's one of the scripts, [SetNavigationActivityTo](https://github.com/Yecats/UnityBehaviorTreeVisualizer/blob/main/com.wug.behaviortreedebugger/Samples~/NPC%20Sample%202020.1/Scripts/BehaviorTree/Custom/Actions/SetNavigationActivityTo.cs):

```csharp
    public class SetNavigationActivityTo : Node
    {

        private NavigationActivity m_NewActivity;

        public SetNavigationActivityTo(NavigationActivity newActivity)
        {
            m_NewActivity = newActivity;

            //Set the Name property on construction
            Name = $"Set NavigationActivity to {m_NewActivity}";
        }
        protected override void OnReset() { }

        protected override NodeStatus OnRun()
        {
            if (GameManager.Instance == null || GameManager.Instance.NPC == null)
            {
                //Set the StatusReason so a message is displayed if this is the reason of the failure
                StatusReason = "GameManager or NPC is null";
                //Return NodeStatus of Failure, which is set on Node base class
                return NodeStatus.Failure;
            }

            GameManager.Instance.NPC.MyActivity = m_NewActivity;

            //Return NodeStatus of Success, which is set on Node base class
            return NodeStatus.Success;
        }
    }
}

``` 
## Executing the tree


2. Inherit from NodeBase for your Node class
3. Update your Node classes to:
   1. Reference ChildNode property for children
   2. Reference NodeStatus for final status
   3. Reference StatusReason for any messages to be displayed
