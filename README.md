# ARP Handling in SDN Networks

This project demonstrates ARP packet handling in Software Defined Networking using Ryu Controller and Mininet.

## Tools Used

* Ubuntu
* Mininet
* Ryu Controller
* Open vSwitch

## Topology

h1 --- s1 --- h2

## Controller Run Command

python3 -m ryu.cmd.manager arp_controller.py

## Mininet Run Command

sudo mn --topo single,2 --controller remote

## Test Command

h1 ping h2
