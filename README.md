# macos-backgroundprocesses-investigation
Investigation of high-running CPU processes on a macOS (observed two 'xdclfilter' processes with user '_lp' causing loud fans to run)

#Source of the problem
-Using Activity Monitor identified processes using PID for indentification, % CPU for CPU usage
-Using the command 'lpstat -o' lended no results while 'lpstat -t' verified the print queue
-Able to verify the process as legitimate as opposed to malicious

#Solution
-Terminated the stuck/loop process using 'sudo pkill -f xdcfilter'
-Restarted printing system to normal process operation using 'launchctl stop/start org.cups.cupsd'
-Able to verify the CPU utilization rate as normal
