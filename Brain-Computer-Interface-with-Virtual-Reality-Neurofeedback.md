This project was developed as part of a Project Management in Software Development class at the Technical University of Munich in collaboration with Mentalab. The goal was to develop a virtual reality (VR) neurofeedback rehabilitation system for Parkinson'n patients in a form of a game. Neurofeedback is used as a technique to reinfoce healthy brain conditioning in a way similar to reinfercement learning, where the feedback is based on an award and punishment system. 

The components of the system are represented in the figure below.

[[https://github.com/marteczkah/neurofeedback_vr/blob/main/figures/tasks.png]]

The project was divided into 4 main tasks: 

1. EEG device to data processing module connection pipeline
2. Data processing module to Unity connection pipeline
3. Classification of the EEG data into 3 states: left, right, and rest
4. Development of the VR gameplay

**Harware Components:**

The hardware for the project was provided by Mentalab. Mentalab's EEG device was used for the brain signal acqusition. Unity was used as the game engine and Oculus Quest 2 as the VR headset. 

## EEG - Data Processing Unit (Python) Connection

The solution to the first task has been already implemented by Mentalab in a form of a Python library called `explorepy`. `Explorepy` was used for that step in the project.

[[https://github.com/marteczkah/neurofeedback_vr/blob/main/figures/mentalabs_pipeline.png]]

## Data Processing Unit (Python) - Game Engine (Unity) Connection

The connection pipeline implemented by Mentalab is only working between their EEG device and Python. Thus, it had to be extended to connect to Unity. The most important problem of this task was the difference in the programming languages between whose the data was send. The data from the EEG device was read in Python in a form of a Numpy array. Unity uses C#, which does not support Numpy. To overcome this problem the acquired EEG data was converted into a JSON format, that could be communicated between Python and C#. As the acquired data is multidimensional, read in a format of (number of channels) x (amount of data read (dependent on for how long the data has been read)), in C# it was transformed into a list of lists. 

ZeroMQ, an open-source universal messaging library, was used to implement the connection between Python (`pyzmq`) and C#. The data read by the Python file can be send to Unity in its original on processed form. 

[[https://github.com/marteczkah/neurofeedback_vr/blob/main/figures/pipeline_solution.png]]

## Classification

[[https://github.com/marteczkah/neurofeedback_vr/blob/main/figures/classification.png]]

## Virtual Reality Gameplay

[![Everything Is AWESOME](https://img.youtube.com/vi/-mjZAxHM7jU/0.jpg
)](https://www.youtube.com/watch?v=-mjZAxHM7jU "Everything Is AWESOME")








