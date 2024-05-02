* Establish a tunnel between your computer and bbserv:
   ```
   ssh -L 8080:localhost:<port> <username>@bbserv.mcmaster.ca /opt/HPC/paraview/5.11.1/bin/pvserver --sp=<port>
   ```
where `port` is a number between 1000 and 2000. Each user needs their own port, so if user a uses 1234, user b should use something else.
* Start paraview on your computer, then click on `file... Connect...`
 