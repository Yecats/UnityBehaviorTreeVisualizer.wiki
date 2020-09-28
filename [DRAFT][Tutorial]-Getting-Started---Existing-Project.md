This tutorial walks you through an example on how to setup an existing behavior tree to work with the tool.

## Install the package
There are multiple ways that you can install a package through Unity's Package Manager tool. For this project, you can either download the latest releases .zip from the [Releases](https://github.com/Yecats/UnityBehaviorTreeDebugger/releases) tab, or you can point Package Manager directly towards this repository. 

It's recommended that you point Package Manager to the repository, as you will automatically be notified of new releases that way. Here's how you can do it:

1. Go to **Window** > **Package Manager**.
2. Click on the **+** button and choose **Add Package from git URL**.
3. Enter the following URL: https://github.com/Yecats/UnityBehaviorTreeDebugger.git?path=/com.wug.behaviortreedebugger

{INSERT GIF}

The package comes with three optional components that you can install. While none are needed for this tutorial, they may still be useful for you:

1. **Standard Nodes** contains a set of standard behavior tree nodes that can be used for your game such as sequencer, selector, timer, etc. Read more [here](https://github.com/Yecats/UnityBehaviorTreeDebugger/wiki/Standard-Behavior-Tree-Nodes).
2. **NPC Behavior Tree - 2020.1** and **NPC Behavior Tree - 2019.4** are sample projects that gives an example on how a simple behavior tree can be setup. In the project, an NPC randomly walks to waypoints and searches for items around it to collect. There are two versions of this project for Unity 2019.4 and 2020.1 due to changes in navigation baking - otherwise everything else is the same. Both samples also require the **Standard Nodes** component to be installed.

## Generate the graph
Generating the graph requires a bit of refactoring so that the Behavior Tree Visualizer can detect your behavior trees. Your base Node class must inherit from [NodeBase](https://github.com/Yecats/UnityBehaviorTreeDebugger/blob/main/com.wug.behaviortreedebugger/Runtime/NodeBase.cs). This ensures that anything that the Behavior Tree Visualizer needs to run exists. It also contains the delegate that the tool looks for, which you'll need to trigger on your Node class. Let's take a look at what the class contains:

### Required
1. `LastNodeStatus` must be set to the last known status of the node. It's type is `NodeStatus`, which is an enum of status codes that all of your nodes should return. This is what will drive the visualization within the graph. 
2. `ChildNodes` is a list that should contain any child nodes that the node refers to. Do not add anything to the list, and it'll be ignored (and thus, treated as a leaf node). Decorators (inverter, untilfail, etc.) should only ever have one child and composites (sequencer, selector, etc.) can have as many as they need.

### Optional
1. `Name` should be set if you want to display a custom name on the title bar of a graph node. If not set, the tool will default to the file name.
2. `StatusReason` is the custom message that you want to display on the graph node. 
3. `m_LastStatusReason` can be used if you want to trigger the delegate to only send an update to the system if there's been a change. 

![](https://github.com/Yecats/UnityBehaviorTreeDebugger/blob/main/Wiki/Images/NodeLayout.png)

## Executing the tree


2. Inherit from NodeBase for your Node class
3. Update your Node classes to:
   1. Reference ChildNode property for children
   2. Reference NodeStatus for final status
   3. Reference StatusReason for any messages to be displayed
