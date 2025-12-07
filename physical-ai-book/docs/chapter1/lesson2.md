---
title: "Lesson 2: Your First Simulation"
---

## Objective

*Learn how to set up and run a simple simulation of a robot.*

## Concepts

*Simulations are a crucial part of Physical AI development. They allow us to test and debug our code in a virtual environment before deploying it to a physical robot. This saves time and prevents potential damage to hardware. We will be using the `pybullet` library for our simulations, although it is not installed yet.*

## Code Example

*This example demonstrates how you would set up a simple simulation. Note that this code will not run until `pybullet` is successfully installed.*

```python
# This code will create a simple simulation environment.
# Note: This requires the pybullet library.

# import pybullet as p
# import time
# import pybullet_data

# physicsClient = p.connect(p.GUI)
# p.setAdditionalSearchPath(pybullet_data.getDataPath()) 
# p.setGravity(0,0,-10)
# planeId = p.loadURDF("plane.urdf")
# cubeStartPos = [0,0,1]
# cubeStartOrientation = p.getQuaternionFromEuler([0,0,0])
# boxId = p.loadURDF("r2d2.urdf",cubeStartPos, cubeStartOrientation)
# for i in range (10000):
#     p.stepSimulation()
#     time.sleep(1./240.)
# cubePos, cubeOrn = p.getBasePositionAndOrientation(boxId)
# print(cubePos,cubeOrn)
# p.disconnect()

print("This is a placeholder for a pybullet simulation.")

```

## Exercises

1.  **Exercise 1**: Read the `pybullet` Quickstart Guide to understand the basic commands.
2.  **Exercise 2**: If you were to add another object to the simulation, what command would you use?
