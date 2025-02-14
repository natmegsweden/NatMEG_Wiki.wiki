# OPM MANUAL

## Introduction

This document explains the main steps you need to follow to run the Hedscan software.

Some utility scripts that will be mentioned in this document can be find the path "Home/opm-utility-scripts". 

If one wants to do an OPM recording in parallel with some recordi# OPM MANUAL

## Introduction

This document explains the main steps you need to follow to run the Hedscan software.

Some utility scripts that will be mentioned in this document can be find the path "Home/opm-utility-scripts". 

If one wants to do an OPM recording in parallel with some recording with the MEG scan, it is important that when defining the preparation, the "internal active shielding" is off. To check so, click to "change" in Acquisition and check that the bottom checkbox called "internal active shielding" is off. 


## Switching on the system

To turn on the system, you need to go behind the MEG room and find the Hedscan system.

In the figure the buttons that need to be turned on can be seen. However, it is important to follow the correct order.

\begin{figure}[H]
    \centering
    \includegraphics[width=0.25\linewidth]{Images/Imagen de WhatsApp 2025-01-16 a las 14.32.00_7b726733.jpg}
    \caption{Hedscan system}
    \label{fig:Hedscansystem}
\end{figure}

First, you needs to turn on the power button on the bottom left corner. Then, turn on the individual rack buttons (the ones on the right) one by one from top to bottom with a 3 seconds pause in between approximately. 

After that, you need to go back to the Hedscan host computer and open the Hedscan software (which you can find in the desktop). Once the software is open, it will detect that there is a HEDscan system that is on. If not, one may need to wait a few moments. Click on it and click to connect (see following figure). 

\begin{figure}[H]
    \centering
    \includegraphics[width=0.4\linewidth]{Images/Screenshot_2025-01-30_11-11-34.png}
    \caption{Screenshot of Hedscan UI when connecting with a Hedscan system}ng with the MEG scan, it is important that when defining the preparation, the "internal active shielding" is off. To check so, click to "change" in Acquisition and check that the bottom checkbox called "internal active shielding" is off. 


## Switching on the system

To turn on the system, you need to go behind the MEG room and find the Hedscan system.

In the figure the buttons that need to be turned on can be seen. However, it is important to follow the correct order.

\begin{figure}[H]
    \centering
    \includegraphics[width=0.25\linewidth]{Images/Imagen de WhatsApp 2025-01-16 a las 14.32.00_7b726733.jpg}
    \caption{Hedscan system}
    \label{fig:Hedscansystem}
\end{figure}

First, you needs to turn on the power button on the bottom left corner. Then, turn on the individual rack buttons (the ones on the right) one by one from top to bottom with a 3 seconds pause in between approximately. 

After that, you need to go back to the Hedscan host computer and open the Hedscan software (which you can find in the desktop). Once the software is open, it will detect that there is a HEDscan system that is on. If not, one may need to wait a few moments. Click on it and click to connect (see following figure). 

\begin{figure}[H]
    \centering
    \includegraphics[width=0.4\linewidth]{Images/Screenshot_2025-01-30_11-11-34.png}
    \caption{Screenshot of Hedscan UI when connecting with a Hedscan system}
    \label{fig:enter-label}
\end{figure}

## Starting up the sensors

### Overview

To use Hedscan with your participant you will need to correctly position the helmet on the person's head. In this helmet you will find different helmet slots (like holes) where the OPM sensors can be placed. The helmet slots are named as L/Ryyy where yyy is a number describing the location on the helmet. Then, sensors can be placed inside a helmet slot and wired to a specific electronic channel named sXX where XX is a number describing the location of the channel in the rack.

When the software is connected, you will see all the channels that have a sensor connected to it in the different sensor cards. Other important cards we may want to pay attention to are "digital in" and "HPI". 

The "digital in" receives triggers from the stimulation computer and can be enabled by double clicking on it. The "HPI" card shows the HPI channels and they can be turned on to enable the each channel by double clicking on them too. 

Regarding the buttons, there are 8 buttons in you interface that are very important and useful and can be subdivided into 3 groups:

\begin{itemize}
    \item The three buttons in the top left, which are the sequence for starting the system up (see number 1 in Figure \ref{fig:fig1}):
    \begin{itemize}
        \item "Restart sensors": button that restarts the sensors wired to those channels that are selected
        \item "Initialize system": button that initializes the sensors wired to those channels that are selected
        \item "Localize sensors": button that localizes the sensors wired to those channels that are selected.
    \end{itemize}
    \item The two buttons in the middle, which are for selecting channels and turning them off  (see number 2 in Figure \ref{fig:fig1}):
    \begin{itemize}
        \item "sensor select": button used to select the channels based on the state or selecting all of them. The "select all" option selects all the channels and the "deselect all" deselects all the selected ones. Then, there are different options for selecting the channels based on the state, for example "select orange" for selecting those channels that have an OPM sensor connected but not ready, the "select green" for selecting the channel with restarted sensors (sensor ready but not initialized), the "select blue" for selecting the initialized ones and the "select red" for selecting the error ones.
        \item "sensors off": button to turn off the sensors that are selected
    \end{itemize}
    \item The three top right buttons, which are to open other windows  (see number 3 in Figure \ref{fig:fig1}):
    \begin{itemize}
        \item "Data Vis": button to open the data visualization screen where the data of all the enabled channels is shown
        \item "Recorder" button to open the recorder screen to start a recording
        \item "settings" button to change the settings of the software.
    \end{itemize}
\end{itemize}

\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\linewidth]{Images/Screenshot_2025-01-20_10-13-09.png}
    \caption{Screenshot of the UI when you first opens the software}
    \label{fig:fig1}
\end{figure}

Make sure to enable the HPI coils and the "digital in".

Also, in the bottom left corner (see number 4 in Figure \ref{fig:fig1}) you can find the button to open the command window. 

### Restarting sensors
When you first open the software, all the channels will be in orange color, which means that an OPM sensor is connected to that channel but not ready. If a channel is gray it means there is no sensor connected to the channel. You now need to go to "sensor select" to select all the channels and restart the sensors wired to those channels by clicking on "restart sensors". The channels will start blinking until they stop and change to green (may taKe a few minutes). If a channel turns red, it means that there was an error. You can go to sensor select and select all the red channels, or just directly click on the red channel you want to restart and click to restart. If the channel persistently turns red, it may be preferable to turn it off. To do so, select the red channels and press "Sensors off". 

### Initializing sensors
Once all the channels are green (which means that there is a wired sensor ready but not initialized) you can click on "sensor select" to select the green channels and then click on initialize to initialize the sensors wired to those channels. 

It is important to mention that this process needs to be done with the MSR door closed.

Again, the channels will start blinking until they stop and turn blue. If some channel still remains green, you can select it and initialize it again.  If the problem persists, you may turn off the channel in question so it will not interfere with its neighbors.

\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\linewidth]{Images/Screenshot_2025-01-20_10-21-39.png}
    \caption{Screenshot of the UI when the sensors are green and some of them red.}
    \label{fig:enter-label}
\end{figure}

### Localizing the sensors
Once all the channels are blue you can select them and localize the sensors wired in those channels by clicking on "localize sensors". This will determine which sensor is in which helmet slot (physical location) as well as at which depth and orientation. Again, the channels will start blinking until they stop. You can check if all the sensors were localized if in the "localize sensors" button it appears (128/128) which means that the 128 sensors were localized. This number can vary depending on which sensors are initialized. 

Once the sensors are localized, in the ~/.local/share/HEDscan/helmetscan/ path a CSV is created with the sensor's location and orientation. In the utility scripts folder, there is a script called "plot-helmetscan-3D-vtk" that can be used to check in a 3D view layout which helmet slots have a sensor connected to which channel and which helmet slots are empty. To do so, when you run the code, it will ask you to select the CSV file with the sensors localizations. The channels that have a sensor connected and localized, will appear as white dots with the corresponding channel name, and those slots that are empty (there is no sensor in that helmet slot connected to a channel), will appear as read dots with the corresponding name of the helmet slot. This script allows one to detect if sensors in a region critical for the experiment are not working and replace it (they need to restart everything if they do so).


## Empty room recording

Once the sensors are localized you can click on "recorder". On "Folder"  (see number 1 in Figure \ref{fig:fig2}) you can see the main directory where it will be saved. Normally, this directory does not need to be changed. Inside that directory, there should be the project folder and the name of that folder should be written on "Project name"  (see number 2 in Figure \ref{fig:fig2}). If there is an existing project folder you should be careful to spell it correctly or a new folder will be created. Then the "operator" (which is optional) and the "Subject ID" (see numbers 3 and 4 in Figure \ref{fig:fig2}). Also, you need to write the "File" which normally corresponds to the name of the paradigm, for example, "EmptyRoom" (see number 5 in Figure \ref{fig:fig2}). 

Once all of these names are provided, you can click on "Record". If you know the exact recording time, you can turn on the "timed recording" and write the number of seconds before clicking on recording. The recording will then automatically stop once the timer runs out. Otherwise, you can stop the recording manually as needed. When clicking stop the file with the recorded data will be saved automatically. 

Probably, all the different recordings that you may want to record in a single session are related to the same project and participant. Thus, you can have the recording window open and just change the file name between recordings. 

\begin{figure}[H]
    \centering
    \includegraphics[width=0.6\linewidth]{Images/Screenshot_2025-01-20_11-41-49.png}
    \caption{Screenshot of the recording window}
    \label{fig:fig2}
\end{figure}


## Participant going inside the room

Once all the previous steps are done and the participant is prepared (with non metallic object and clothes, EEG cap if necessary..), the participant can already go inside the shielded room. However, it is important that before, all the sensors are turned off. 

Place the participant in the chair and connect all the necessary cables such as the EEG cap cable, the HPI coils cable (which goes into the HEDscan connector, not the conventional one) and the electrodes. Push the participant up into the helmet until they start feeling the curvature of the helmet. After that, the sensors can be pushed in, being careful about not applying too much pressure to the participant. Be more careful with those sensors that can directly touch the skin (mainly in the ears). If that is the case, push the sensor a little out to avoid direct contact with the skin. Give to the participant the alarm bubble, the ear plugs, if necessary, and other things as you would do in a conventional recording. Then, close the door and repeat the same procedure described in section 3. 


## HPI pre

Once the empty room is recorded, an HPI recoding needs to be carried out before the main recording. This is necessary since OPMs do not have as high bandwidth and thus, the HPI coils cannot be recorded at the same time as measuring brain activity.

To run the HPI coils, there is a .txt file in the desktop called "How to run HPI" with the steps that you needs to follow. First, start the recording, and then copy the terminal command line form the text file, paste it in the terminal console and press enter. The terminal console command can be found in the down left corner in the main window. 

The script will sequentially activate the HPI coils and stop the recording automatically. 

After that, one can also run the check-hpi.py script to make sure that the recording was good and if it shows bad fits, you should check if the hpi coils are properly connected. To do so, once the .fif file was created in the corresponding folder when running the "HPIpre", one can run check-hpi.py in the terminal and select the corresponding .fif file. 

## Recording

\textit{\textbf{\textcolor{red}{Make sure to check free disk space before starting a recording.}} The Hedscan software does not raise an error if it runs out of storage space. It will appear to continue recording but no more data is saved and the resulting file corrupted. As a rough rule of thumb assume you need around 2 GB for every 10 minutes of recording. If there is not enough space remove older recordings but make sure to back them up by copying to /data/temp/ on cerberos before deleting if unsure or if they are from another project.}

When all of the previous steps are done, you can actually start with the main recording and stop it whenever necessary. The data can be visualized in "Data Vis". 

When starting the recording check that triggers show up as expected. The triggers should be seen in "Data Vis", in a channel called di38. Throughout the recording monitor the participant.

Unlike TRIUX system, Hedscan system saves longer recordings in a single file (it does not split them into 2 GB files). Since this can create problems for some storage filesystems, we recommend limiting file sizes by adding breaks in the paradigm every 10-15 minutes during which a recordings can be stopped and new ones started. If recording HEDSCAN and TRIUX simultaneously, we recommend starting/stopping both systems to make stitching the data together afterwards simpler.

## Data Visualization
% missing more screenshots and scaling

"Data Vis" can be used to display the data of those sensors that are correctly initialized and localized. Each row corresponds to the data of a sensor. When doing a recording of an experiment that sends triggers to the OPM recording system, you need to make sure that you see those triggers that you expect in the data as vertical lines. 

On the top left part of the visualizer window you can find different icons. Some of the most relevant ones are mentioned below (see the image below).

\begin{figure}[H]
    \centering
    \includegraphics[width=0.5\linewidth]{Images/Screenshot_2025-01-30_11-32-23.png}
    \caption{Data visualization buttons.}
    \label{fig:enter-label}
\end{figure}


The second icon is used to apply some digital filters to the data. These filters are only for visualization purposes since those are not applied to the recorded data. This can help you to identify some specific patterns in your data. You need to select a filter (low pass, high pass...) and then you can choose the channel/s you will apply it to, the cut off frequency, the type and order (see the following figure). 

\begin{figure}[H]
    \centering
    \includegraphics[width=0.5\linewidth]{Images/Screenshot_2025-01-30_11-33-32.png}
    \caption{Filter selection.}
    \label{fig:enter-label}
\end{figure}

The third icon can be used to open the FFT visualizer of your data.

The fourth one, can be used to change the scaling of the visualization of the data. You can increase or decrease the space between each row in graph spacing. The time discretization of the visualization can be changed "time" and the scaling of the amplitude of the data can be changed in "major grid scaling". 

\begin{figure}[H]
    \centering
    \includegraphics[width=0.5\linewidth]{Images/Screenshot_2025-02-03_09-16-19.png}
    \caption{Scaling settings}
    \label{fig:enter-label}
\end{figure}

## HPI post

After all the recordings related to a participant, you can optionally run the post HPI. To do so, the same steps explained in the HPI pre section, need to be followed for the HPI post. 

Moreover, the add-hpi script (or add-hpi-multi if there are multiple recordings) can be run in order to add the device-to-head transformation that is needed for MNE python to the fif-file.
