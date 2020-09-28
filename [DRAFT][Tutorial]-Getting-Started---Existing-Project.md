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

## Inherit from NodeBase

## Update existing code

## Understanding the features

## Executing the tree


2. Inherit from NodeBase for your Node class
3. Update your Node classes to:
   1. Reference ChildNode property for children
   2. Reference NodeStatus for final status
   3. Reference StatusReason for any messages to be displayed
