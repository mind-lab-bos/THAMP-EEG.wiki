# THAMP EEG

Qualtrics EEG behavioral surveys (https://neu.co1.qualtrics.com/jfe/form/SV_3I2IzcMXI44PmXc)
Consent form (https://www.dropbox.com/preview/MINDLabWes/EthicsProtocols/NU%20IRB/Adult_IRB/ConsentForm_Adults.docx?context=standalone_preview&role=personal)

## EEG
The EEG is scheduled through the "TR2 (jam room with EEG system)" calendar through the mindlab gmail. If no one else is scheduled to use the large testing room, you can create an event at the time you want to run the EEG to reserve the space. 

## Update the Run Log
Update [this](https://www.dropbox.com/scl/fi/wnxbvpqxwqy5bmoeiyn60/THAMP_runlog.xlsx?dl=0&rlkey=ukpwd1unq7pbocmu0d2eotek7) sheet with the participant ID, research assistants present, and experimental notes. Song order and task order is also counterbalanced here.

## Testing Triggers on the EEG
You will also need to use the laptop with the mindlab sticker to test triggers for the EEG. Basically, you want to make sure that the signals being sent from the laptop during the EEG are being recorded properly. To do this, follow these steps:
1. Plug in the EEG battery into the EEG system in the booth
2. Open PyCorder on the desktop computer on the right side of the basement lab (app can be found on the desktop
3. In PyCorder, go to the box in the right corder of your screen and click on "Default Mode"
4. Go into the booth, and plug the lab laptop (the one with the sticker) into the black cord (the one connected with the arduino). **Make sure you plug the cord into the second port, not the first.** 
5. On the laptop, navigate to `/Desktop/Synchrony_Gamma/Experiment` and open `TriggerTestCode`
6. Next, open the PsychoPy app. Go to "View" at the top and click "Open Coder View". When the window comes up, press Return to start the Python session.
7. Copy and paste the three lines of code in the `TriggerTestCode` into PyCorder
8. Paste line three again and change the 1 to 23
9. Paste line three again and change the 1 to 156
10. Leave the booth to see if 1, 23, and 156 showed up at the bottom of the EEG screen. If they did, then you are good to go!
11. If there are many overlapping triggers being sent. Double check the connection of the pins in the arduino and try again.

## EEG Set up
* Open the [run sheet](https://www.dropbox.com/scl/fi/wnxbvpqxwqy5bmoeiyn60/THAMP_runlog.xlsx?dl=0&rlkey=ukpwd1unq7pbocmu0d2eotek7) on the desktop computer on the right side of the basement lab and update it with the participant ID
* Make note of the "Task Order" in the run log and the "Song Order"

* Take out gel, syringes, gloves, and paper towels and put them in the EEG booth
* Put EEG electrodes on the counter (box 1 to the left, box 2 to the right, ground in the middle). Put the styrofoam head in the middle of the two boxes. Take out the two laminated EEG guides. 
* Bring the measuring tape and caps upstairs with you so you can measure the participant's head right after the consent process

* **EEG Experiment:** Participants's EEG activity is recorded while completing the SART task and the 2BACK task while listening to music with and without the amplitude modulation effect.
On the day of, welcome the participant and tell them about the EEG and the two tasks they will be completing today. After showing a demo of the two tasks, have them complete the young adult consent form, and then start the Qualtrics behavioral surveys. After they sign the consent form, measure their head. While they are completing the surveys, prepare the appropriate cap with the both electrode boxes. 

Once finished gelling you can start the recording in pycorder. Open the first task as indicated in the run sheet. Plug the headphones into the computer. In Max, ensure the audio device is correct, the participant ID is entered, the sound is turned on, and the patch is in presentation mode and fullscreen. Hit 5 to start the patch and 1 for the response key. Continue the recording and run the second task. If the participant has finished the surveys they are then free to leave. Grant the credits and clean up.

## Saving to Discovery

Log into FileZilla on the desktop in the basement (the one you collected the EEG data from):
 
1. Open FileZilla.
2. In the Host field, type sftp://xfer.discovery.neu.edu
3. In the Username field, type your Northeastern username.
4. In the Password field, type your Northeastern password.
5. In the Port field, type 22

The documents and folders on the left are the documents on the desktop computer. The documents and folders on the right are the ones in discovery in `/work/mindlab`.

Navigate to the folder where you saved the data on the desktop (left side). Navigate to `/work/mindlab/Projects/GammaMBI/EEG Data/raw/` `pre` or `post` on discovery (right side). Drag the file from the left side of the screen to the right. Once the sync process is done, you can close FileZilla.

## Preprocessing

EEG data for the THAMP project can currently be processed manually using the GUI in EEGLAB in MATLAB. The steps for this manual process will be listed here. The processed data will be stored in ```/work/mindlab/Projects/THAMP/EEG Data/preprocessed```.

There will be an automatic pipeline created similar to the pipeline for gamma-mbi ["gamma-mbi" repo](https://github.com/mind-lab-bos/eeg-gamma-mbi)

Manual Steps
* Using Matlab either on a local machine or on Discovery open ``eeglab``.
* Check the event values through the Edit/Check_Values in the menu bar. Delete any extra triggers. A more detailed guide on which triggers are correct and which are extra will be included here soon.
* Get the channel locations by using Edit/Channel_Locations in the menu bar and using the default location file.
* Filter (.5Hz to 60Hz)
* Reref (TP9 and TP10)
* Resample (250)
* Reject (Noisy Channels)
* Interpolate (Rejected Channels)
* ICA Decomposition / ICA Label / Remove Components (Remove non-brain components)

Analysis
* Epoch
* PSD