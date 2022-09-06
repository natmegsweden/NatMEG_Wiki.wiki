# Terminal does not open

In your local putty (Win) or Terminal (MacOS, Linux) once connected to the server:

1. Check if gnome-terminal is in /usr/bin:
`which gnome-terminal`

2. Check version of gnome-terminal:
`rpm -q gnome-terminal`

3. Verify gnome-terminal installation
`rpm -V gnome-terminal`

If any error messages contact NatMEG core team.

Disclaimer: The steps above worked for one user, but not 100% sure this was the solution.