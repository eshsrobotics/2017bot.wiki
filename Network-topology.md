==Introduction==

FRC introduced a new robot radio in 2017, the OM5P-AC, which only has two ports.  This vastly complicated the networking situation for our robot since we have up to three devices that need to be connected to the robot network at once.  This article will attempt to explain what devices we use, what the problem we encountered was, what our solution was, and how to connect the robot's components from scratch in case that needs to be done again.

==Devices==
# OM5P-AC Robot Radio (FRC standard.)
#* Serves as a DHCP and DNS server.
#* *When configured with the competition software*:
#** Has no driver-accessible wireless interface
#** Web interface is ''disabled'' (you must use the configuration utility to change its settings)
# RoboRIO (FRC standard.)
#* Hosts the WPILib robot code (usually Java-based, but not always.)