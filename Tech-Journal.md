# Tech_Journal_HAMID-DIAZ
Tech Journal


### OCTOBER 25, 2020

PERSONAL AREA NETWORK (PAN)
  These are personal devices that can communicate in close proximity through wired or wireless networking. 
    Examples include cellphones, wireless mice or keyboards, headphones, even a TV is on a PAN. 
    
LOCAL AREA NETWORK (LAN)
  These are devices on the same network connected via ethernet or wireless.
    Examples include multiple computers in a classroom like Skiff or Foster

A Network is simply two+ computers sharing information. 

WAN is Wide Area Network, the largest network (the internet)

Wireless is the most popular type of network now a days (LinkNYC)

Wireless Mesh Networks are point to point communication like radio and emergency comms

Domains are more robust than Workgroups

Hubs broadcast all information received to all computers on a network, switches are the replacement for hubs because hubs are inefficient

Ethernet has a max length, cannot extend past 327 feet (100m) otherwise data flow becomes unstable

## OCTOBER 25, 2020

32-bit 
  32-bit Windows can have 32-bit or 64-bit processor
  4GB RAM MAXIMUM, NO EXCEPTIONS
  32-bits processed at a time, hence the name 32-bit
  No Kernal protection
  
64-bit
  64-bit processor only
  up to 2,048 GB RAM supported
  64-bits processed at a time, hence the name 64-bit
  DEP 24/7 protection (Data Execution Prevention)
  
End Of Life Concerns
  When an OS reaches the end of its life cycle, the company stops releasing security updates, and can no longer guarantee future apps will be compatible with the old software
  Too many vulnerabilities will start to appear, will cost too much to continue to operate at the same level of security. 
  
 Update Concerns are usually about insufficient hardware or incompatible hardware. Newer softwares require newer hardware.
 
 Forward compatibility is when a manufacturer allows an extension for newer softwares of the same kind, such as Windows 7 and Windows 10. An extensible system can be upgraded with newer hardware as well.
 
You can organize the options by icon size

Windows Registry
  The registry contains such things as folder and file property settings, port configuration, application preferences, and user profiles.
  The 5 subtrees are:
  
   Hkey_Local_Machine: Holds global hardware configuration. Included in the branch is a list of hardware components installed in the computer, the software drivers that handle each component, and the settings for each device. This information is not user specific.
   
   Hkey_Users: Keeps track of individual users and their preferences.
   
   Hkey_Current_User: Holds a specific user’s configuration, such as software settings, how the desktop appears, and what folders the user has created.
   
   Hkey_Current_Config: Holds information about the hardware profile that is used when the computer first boots.
   
   Hkey_Classes_Root: Holds file associations and file links. The information held here is what allows the correct application to start when you double-click a filename in Windows Explorer/File Explorer or My Computer/Computer (provided that the file extension is registered).
   

### NOVEMBER 1, 2020

Server-based network is where there is a main server computer, this computer is more powerful than the average home computer and can support hosting multiple other computer nodes on the network.

Workgroups are when computers create a virtual link between eachother and share information without the moderation of a central host/server computer.

COPPER MEDIA

Types of cables

  Twisted-Pair cables are as they sound, twisted. They can be shielded (STP) or unshielded (UTP). Shielded just provides an extra layer of foil to protect the cables
  Plenum cables are less of a firerisk
  
OSI (Open Systems Interconnect) Model

  Layer 1 (PHYSICAL)
    Defines how bits are transferred and received. Defines the network media, connectors, and voltage levels. Data at this level is called 
    bits. Hubs, cables, and NICs operate at this level.
  Layer 2 (DATA LINK)
    Encapsulates bits into frames. Can provide error control. MAC address is at this layer. 
  Layer 3 (NETWORK)
    Provides path selection between two networks. Routers reside at the network layer and send data toward the destination network. 
    Encapsulated data at this layer is called a packet.
  Layer 4 (TRANSPORT)
    Provides the mechanisms for how data is sent, such as reliability and error correction.
  Layer 5 (SESSION)
    Manages the communication and synchronization between network devices.
  Layer 6 (PRESENTATION)
    Translates data from one character set to another.
  Layer 7 (APPLICATION)
    Provides network services (file, print, and messaging) to any software application running on the network. Firewalls (devices or software 
    that inspect data for security purposes and filter traffic based on networking protocols and rules established by a network administrator) 
    operate at this layer.

  Each layer adds information to the data being sent across the network

## TCP/IP MODEL

  Application

  Transport

  Network Access

  Internet

## IPv4 

Class A networks are large while Class C are small

## NETWORKING STANDARDS
<pre>
  Standard

Purpose

802.11a

Came after the 802.11b standard. Has speeds up to 54 Mbps but is incompatible with 802.11b. Operates in the 5 GHz range.

802.11b

Operates in the 2.4000 and 2.4835 GHz radio frequency ranges, with speeds up to 11 Mbps.

802.11e

Provides standards related to quality of service.

802.11g

Operates in the 2.4 GHz range, with speeds up to 54 Mbps, and is backward compatible with 802.11b.

802.11i

Relates to wireless network security and includes AES (Advanced Encryption Standard) for protecting data.

802.11n

Operates in the 2.4 and 5 GHz ranges and is backward compatible with the older 802.11a, b, and g equipment. Speeds up to 600 Mbps using MIMO antennas. Maximum of four simultaneous data streams.

802.11ac

Operates only in the 5 GHz range, which makes it backward compatible with 802.11n and 802.11a. Speeds up to 6.93 Gbps. Maximum of eight simultaneous data streams using MU-MIMO antennas.

802.11ad

Also known as WiGig and works in the 60 GHz range. Speeds up to 6.76 Gbps.

</pre>








