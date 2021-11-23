# Eye-tracker

For details on how to set-up Eye-tracker consult the [User manual](http://sr-research.jp/support/EyeLink%201000%20User%20Manual%201.5.0.pdf)

## Equipment required
- The screen
- Eye-tracker

## Before measurement
1. Put screen in correct position (see [Screen and projector](#screen-and-projector))
2. Start eye-tracker software by pressing the letter  *t*  on the keyboard, then press enter

> ! If you do not see a terminal on the eye-tracking PC when you turn on the screen
> - Check that the screen setting of the Stimulation PC is not set in dual screen mode and that the correct input channel is selected
> - Check that the eye-tracking computer is turned on. The computer is found at the bottom of the stimulation cabinet

> ! To start eye-tracker in simulation mode type *t -x* and press enter

3. Make sure you have the right configuration for your needs
4. Adjust eye-tracker by moving the arm or by tilting the screen a bit.
5. Make sure MISC-channels 1-6 are activated in Acquisition settings. This is where ET-data is stored.

## During measurement
1. Monitor eye-positions

> ! As participants tend to sink down a bit during recordings eye-tracking may be lost if not chair is raised properly<br>
> ! If using the table, make sure pads or participant's hands are not blocking the eye-tracker

2. Check calibration

## After measurement
1. Turn off eye-tracking software
2. Remove eye-tracker and put back in box

Eye-tracking data is saved accordingly:
* MISC001 = X Left
* MISC002 = Y Left
* MISC003 = Pupil Left
* MISC004 = X Right
* MISC005 = Y Right
* MISC006 = Pupil Right

## Issues

### The eye-tracking program is beeping and blinking
The eye-tracker has been disconnected from the cables in the MSR. Reconnect the eye-tracker or close the eye-tracking program.
