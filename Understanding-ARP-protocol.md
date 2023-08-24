Use the provided pcap file (Arp) to answer the following questions. 

**1.Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.**

**a.What is the 48-bit Ethernet address of your computer?**

![arp1a](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/b9b88427-0fc4-4e46-8cb5-130c31ba4964)

**b.What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?**

**No**, this address is not the ethernet address of gaia.cs.umass.edu. It is the ethernet address of the linksys router.

![arp1b](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/76536e0b-1120-4428-b8db-c8d673065574)

**c.Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?**

The upper layer corresponds to the IP layer as per the type field.
![arp1c](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/e709a261-914d-4672-a305-cbf4beec965c)

**2.Answer the following questions based on the contents of theEthernet frame containing the first byte of the HTTP response message.a.What is the value of the Ethernet source address?2.Answer the following questions based on the contents of theEthernet frame containing the first byte of the HTTP response message.**

**a.What is the value of the Ethernet source address?**

![arp2a](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/121f35af-be6f-4e50-9cbb-c02b2d4a8eb5)

**b.What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?**

yes this is the ethernet address of my computer.

![arp2b](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/0826eb30-0034-4f80-ab54-f48a1868afc0)

**c.Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?**

this upper layer protocol is corresponds to the network layer.

![arp2c](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/5d17479b-4f12-43a9-a8e0-7dc2beb2ea40)

**3.Answer the following questions based on the contents of the ARPRequestpackets.**

**a.What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?**

![arp3a](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/b3c61204-9943-48e4-9981-b8b76a337b48)

**b.Give the hexadecimal value for the two-byte Ethernet Frame type field.**

![arp3b](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/cb614482-9da5-4d37-9929-fa377f2d5455)

**c.How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?**

![arp3c](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/c07dad02-8d83-4377-ae82-9fa7d3787856)

**d.What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?**

![arp3d](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/3de2eedd-6e8c-47d4-878a-b0678da4b0e5)

**e.Does the ARP message contain the IP address of the sender?**

![arp3e](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/9eb5a6a6-5e86-43fb-ae5a-d27c5e6f16f5)

**f.Where in the ARP request does the “question” appear –the Ethernet address of the machine whose corresponding IP address is being queried?**

![arp3f](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/3f1339dc-e53f-474e-9cb9-077e170204d3)

**4.Answer the following questions based on the contents of the ARP Reply packets.**

**a.How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?**

![arp4a](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/fa47c2e7-695f-44c7-a017-2348c69e1501)
*b.What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?**[arp4b](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/dd5dd734-adcd-421a-ae7d-be12e786e4df)
**c.Where in the ARP message does the “answer” to the earlier ARP request appear –the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?**

![arp4c](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/bba125ca-8611-47e5-856a-0f36ca8e66f4)

**d.What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?**

![arp4d](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/c7ee0cc7-1281-4be6-8990-c61a284c758f)

**e.There is yet another computer on this network, as indicated by packet 6 –another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?**

![arp4e](https://github.com/aakashraajkumar/internet-protocol-task-6/assets/73184652/5db2998c-533e-4854-b112-ad368fb46d1b)



From the above screenshot since our Ip address 192.168.1.105 and arp reply for the packet number 6 is will be sent to 192.168.1.104. So there is no reply from these packet to our system.

 



