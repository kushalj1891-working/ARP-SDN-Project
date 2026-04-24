# ARP Handling in SDN Networks

## Project Overview

This mini-project demonstrates how ARP packets are handled in a Software Defined Networking environment using a Ryu controller and Mininet. The controller monitors ARP traffic, learns MAC addresses, and assists packet forwarding between hosts.

## Objective

The objective of this project is to understand how ARP works inside SDN and how a centralized controller influences packet forwarding behavior.

## Technologies Used

* Ubuntu
* Mininet
* Ryu Controller
* Open vSwitch
* Python

## Network Topology

h1 ---- s1 ---- h2
|
Ryu Controller

* h1 = Host 1
* h2 = Host 2
* s1 = OpenFlow switch

## Project Workflow

1. Host1 sends an ARP request to discover Host2 MAC address
2. Switch receives packet
3. If no flow rule exists, switch sends packet to controller
4. Controller detects ARP packet
5. Controller learns MAC address and forwards traffic
6. Host communication becomes successful

## Controller Function

The Ryu controller:

* Detects ARP packets
* Displays source IP and destination IP
* Learns MAC-to-port mapping
* Sends forwarding action to switch

## Execution Commands

### Run Controller

python3 -m ryu.cmd.manager arp_controller.py

### Run Mininet

sudo mn --topo single,2 --controller remote

### Test Communication

h1 ping h2

## Sample Output

Successful ping output confirms host communication:

* 0% packet loss
* ARP packets detected in controller terminal

## Screenshots

* controller_output.png
* ping_result.png

## Learning Outcome

This project demonstrates how SDN separates control plane and data plane, and how ARP traffic can be monitored centrally using controller logic.
