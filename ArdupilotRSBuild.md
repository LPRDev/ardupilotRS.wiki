
## Build Approach
The build approach chosen was building on Ubuntu Linux using APMRover2 version 2.50. We followed the approach described on the [Building ArduPilot for APM2.x on Linux with Make](http://dev.ardupilot.com/wiki/building-the-code-onlinux/) but switched to version 2.50 (git checkout APRover2-2.50) and used make apm2 to build the code. The current build of ArduPilot does not include an APM target for building since the ArdudRover has dropped support for the APM 2.X modules (event though APMRover2 states can still be used).   

## Notes on cloning
If you have previously cloned the Arupilot project (per the Building ArduPilot for APM2.x on Linux with Make instructions) the git checkout will switch you over the the code "tagged" as release 2.5. When one runs the make command a target called apm2 listed. Simply run apm2 and the project should build.

ArduPilotRS has been forked from the ArduPilot 2.5 tag, so if you are cloning the ArduPilotRS there is no need to checkout a tag. Building from master should work.

# References
* [Building ArduPilot for APM2.x on Linux with Make](http://dev.ardupilot.com/wiki/building-the-code-onlinux/)
* [APMRover2 binaries per version](http://firmware.diydrones.com/Rover/)
* [APM Rover 2 Doxygen Page](http://autotest.diydrones.com/docs/APMrover2/) (actually not very useful as of 1/2016 but can be if the Ardupilot community actually fills Doxygen compatible comments in the future.)