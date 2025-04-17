# This is a Wiki for Assignment #11 in **Advanced Computer Networks (CS359)**  

## Weekly Progress  

### Week 1 _(Jan 26, 2025 - Feb 2, 2025)_  
- Read RFC 3168 and RFC 8511 and summarized their key concepts.  
- Understood that RFC 3168 introduces ECN for congestion signaling, while RFC 8511 proposes ABE to optimize congestion response.  
- Installed Linux and familiarized ourselves with fundamental aspects of NS-3.  

### Week 2 _(Feb 2, 2025 - Feb 9, 2025)_  
- Forked the ns3-dev repository and explored the Internet and IPv4 modules.  
- Reviewed the commit in ns-3: *"traffic-control: Add support for marking packets with ECN."*  
- Reviewed the *"ayush113/ComputerNetworks-SIM08"* repository on GitHub to understand previous work.  

### Week 3 _(Feb 9, 2025 - Feb 16, 2025)_  
- Ran the ns3-dev code and analyzed ECN implementation in IPv4.  
- Studied interactions between Internet and IPv4 modules in ns-3.  
- Executed ECN test cases and explored the IPv4 module functionality.  

### Week 4 _(Feb 16, 2025 - Feb 23, 2025)_  
- No progress due to mid-semester exams.  

### Week 5 _(Feb 23, 2025 - Mar 2, 2025)_  
- Planned ABE implementation in ns-3 using references from *"ayush113’s"* repository.  
- Added `EnableAbe` attribute to `tcp-socket-state.cc` and `.h` files, ensuring it can be enabled via simulation.  
- Created simulation code for ECN and ABE with identical topology and verified that `enableAbe` works via Config.  
- Implemented ABE equation in TCP-CUBIC and added `BetaEcn` attribute as specified in RFC 8511.  
- Integrated ABE equation into TCP-Linux-Reno, adding `BetaEcn` and `Beta` attributes, while reviewing teammates' work.  

### Week 6 _(Mar 2, 2025 - Mar 9, 2025)_  
- Added functions to:  
  - Log throughput  
  - Monitor queue size  
  - Trace congestion window (`cwnd`)  
- Set up a network with:  
  - TCP-CUBIC  
  - RED queue management  
  - ECN  
- Installed traffic applications and saved results for analysis.  
- Conducted simulation runs, logging performance metrics to output files.  
- No major update, continued working on ABE tests and explored the ECN test suite.  
- Analyzed TCP-BBR working examples and previous test cases.  
- Developing test cases and studying TCP-BBR implementations.  

### Week 7 _(Mar 9, 2025 - Mar 16, 2025)_  
- The simulation code was completed, refactored, and the basic `tcp-abe-test.cc` was written.  
- Test Suite for ABE has been created and added a test case related to TCP Cubic. Faced issues with how to configure and verify test cases.  
- The Test Suite has been updated, and additionally a test case related to TCP Linux Reno was added.  

### Week 8 _(Mar 16, 2025 - Mar 23, 2025)_  
- The `tcp-abe-test.cc` file was completed as a group and refactored. GitLab and GitHub were synced, and all work was committed to GitHub.  
- Test Suite for ABE has been updated in par with Cubic, and added another test case with no ABE. Checked whether they passed — as expected, they passed.  
- The ABE Test Suite has been updated to incorporate Linux Reno, along with an additional test case for no ABE. The tests were verified, passed successfully, and the changes were committed.  
- Changed the implementation of ABE accessor into a function so that ECN can be enabled before ABE. Also made changes to the implementation in TCP-Linux-Reno and TCP-CUBIC.  

### Week 9 _(Mar 23, 2025 - Mar 30, 2025)_  
- Simulated the BBR, Cubic, Cubic with RED, Cubic with ECN, and Cubic with ABE, and obtained the corresponding data files.  
- Made changes to the code of TCP-New-Reno to incorporate it with ABE.  
- Migrated the implementation of the getter and setter of `enable_abe` from `socket_state` to `socket_base`.  

### Week 10 _(Mar 30, 2025 - Apr 5, 2025)_  
- By using Gnuplot, plotted the graphs for all the simulations and made a presentation (PPT) based on the results.  
- Compared CWND reductions and throughput by plotting graphs from simulation results using Gnuplot.  
- Worked on simulation code of TCP-New-Reno.  
- Refined the Toggle Test case to check whether the attribute is correctly implemented or not.  

### Week 11 _(Apr 5, 2025 - Apr 12, 2025)_  
- Simulated CoDel, CoDel with ECN, and CoDel with ABE, and made a presentation (PPT) based on the simulation results.  
