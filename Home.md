# This is a Wiki for Assignment #11 in **CS359**

## Weekly Progress
***

### Week 1 _(January 26, 2025 - February 2, 2025)_
- Read RFC 3168 and RFC 8511 and summarized their key concepts.
- Understood that RFC 3168 introduces ECN for congestion signaling, while RFC 8511 proposes ABE to optimize congestion response.
- Installed Linux and familiarized overselves with fundamental aspects of NS-3.
***
### Week 2 _(February 2, 2025 - February 9, 2025)_
- Forked the ns3-dev repository and explored the Internet and IPv4 modules.
- Reviewed the commit in ns-3: *"traffic-control: Add support for marking packets with ECN."*
- Reviewed the *"ayush113/ComputerNetworks-SIM08"* repository on GitHub to understand previous work.
***
### Week 3 _(February 9, 2025 - February 16, 2025)_
- Ran the ns3-dev code and analyzed ECN implementation in IPv4.
- Studied interactions between Internet and IPv4 modules in ns-3.
- Executed ECN test cases and explored the IPv4 module functionality.
***
### Week 4 _(February 16, 2025 - February 23, 2025)_
- No progress due to mid-semester exams.
***
### Week 5 _(February 23, 2025 - March 2, 2025)_
- Planned ABE implementation in ns-3 using references from *"ayush113’s"* repository.
- Added `EnableAbe` attribute to `tcp-socket-state.cc` and `.h` files, ensuring it can be enabled via simulation.
- Created simulation code for ECN and ABE with identical topology and verified that `enableAbe` works via Config.
- Implemented ABE equation in TCP-CUBIC and added `BetaEcn` attribute as specified in RFC 8511.
- Integrated ABE equation into TCP-Linux-Reno, adding `BetaEcn` and `Beta` attributes, while reviewing teammates' work.
***
### Week 6 _(March 2, 2025 - March 9, 2025)_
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
***