Connecting Python with Unity was one of the crucial steps of this project. There is a number of ways to make such connection. As part of this project, we compare a well known in the Brain Computer Interface community LabStreamingLayer (LSL) and ZeroMQ. 

The first thing to note is that we were able to implement the ZeroMQ connection on Windows, Mac, and Ubuntu, while the LSL worked only on Windows. For LSL the following [project](https://github.com/labstreaminglayer/LSL4Unity) was used as a sample for the implementation and for ZeroMQ the implementation was based on the following [repository](https://github.com/off99555/Unity3D-Python-Communication). 

### Experiment Description

For the experiment, we send 50 messages from Python to Unity. We record the time stamp when the message was sent and the message itself. The messages are randomly generated 6-digit long combinations of letters and numbers. Then in Unity, the time when message was received is recorded together with the message received at the given time. Those information are saved into a csv file. The time is recorded up to milliseconds. The sending time is then subtracted from the received time of the same message and saved as the latency calculation. 

### Setup

#### Unity

A separate Unity project was implemented for this experiment. The project can be found in the `zeromq_vs_lsl` folder. The LSL4Unity asset was added to the project through a Git url link. ZeroMQ was added to the folder using .dll files. The `ReadLSL.cs` script corresponds to the LSL implementation. The following scripts are used for ZeroMQ:
* `HelloRequester.cs`,
* `ReadZeroMQ.cs`,
* `RunAbleThread.cs`,
with the `HelloRequester` recording the times and messages. 

#### Python

The Python script for this experiment can be found in the `python_scripts` folder. It is called `latency_experiment_send.py`. To run the experiment from the Python side, go to the `python_scripts` folder in the terminal. You can install all the required dependencies using `requirements.txt` located in the root folder of this project. With all the dependencies included you can type

    python latency_experiment_send.py <lsl/zeromq> <file_name.csv> <optional: num of messages you want to send>

lsl/zeromq depends on which technique you want to use to send the messages. Then you can pick a file name where you want to save the results and if you want to send a different number of messages than 50, you can also include a number of messages in the command. Remember that for ZeroMQ it is important to first run the Python script and only after "listening" is printed in the terminal window, start the Unity scene. For LSL starting Unity before the Python script is recommended. 
