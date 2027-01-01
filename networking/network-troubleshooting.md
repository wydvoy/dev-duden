# Network troubleshooting

Connection errors and the tools for finding their cause.

### network troubleshooting
**Meaning:** Finding why something on a network does not work by checking it step by step, typically cable or radio link first, then IP address, gateway, DNS, port and finally the application. Each test rules out one layer.
**Usage:** "Do the troubleshooting in order: link light, IP address, ping the gateway, then DNS."
**Related:** OSI model, ping, traceroute, network baseline
**Plain:** Tracking down a connection problem by testing one piece at a time until the broken one shows up.
**Simple:** When a lamp stays dark, you check the plug, then the bulb, then the fuse, instead of rewiring the house.

### no internet access
**Meaning:** A state where the device has a working local link and can usually reach its router, but nothing beyond it. Common causes are a provider outage, a wrong default gateway, broken DNS or a captive portal not yet accepted.
**Usage:** "It says no internet access, but I can still ping the router, so check the modem's status."
**Related:** default gateway, DNS, captive portal, ISP
**Plain:** Your device is connected to the Wi-Fi box, but the box or something behind it cannot reach the rest of the world.
**Simple:** You can walk to your own front door, but the road outside is closed.

### connection refused (ECONNREFUSED)
**Meaning:** The target machine answered a TCP connection attempt with a reset because nothing listens on that port, or a firewall is set to reject it. The host is reachable, so check whether the service runs and on which port and address.
**Usage:** "ECONNREFUSED on 5000 means the API isn't up, or it's listening somewhere else."
**Related:** TCP reset, listening socket, port, firewall
**Plain:** You reached the other computer, but no program there was waiting for your call, so it said no right away.
**Simple:** You ring the right building, but that apartment has no one living in it and the doorman sends you away.

### connection timed out (ETIMEDOUT)
**Meaning:** No answer arrived within the waiting time, so the connection attempt or an established connection was given up. Typical causes are a firewall silently dropping packets, a powered-off host, a wrong address or a broken path.
**Usage:** "We get ETIMEDOUT instead of a refusal, so I bet a security group is dropping the packets."
**Related:** firewall, TCP retransmission, connection refused, timeout
**Plain:** Your computer asked and waited, but nothing ever came back, not even a no.
**Simple:** You call a friend and it rings until you give up. You can't tell why nobody answers.

### connection reset by peer (ECONNRESET)
**Meaning:** An open TCP connection received a reset packet and was torn down at once. The other program may have crashed or closed with unread data, or a firewall, proxy or load balancer in between may have cut it.
**Usage:** "The ECONNRESET errors always start after five idle minutes, so the load balancer is probably killing the connections."
**Related:** TCP reset, keepalive, idle timeout, broken pipe
**Plain:** The conversation was going on, and then the other side, or something in the middle, hung up abruptly.
**Simple:** Someone slams the phone down in the middle of your sentence, without saying goodbye.

### no route to host (EHOSTUNREACH)
**Meaning:** The system or a router on the way reports that the target machine cannot be reached. Common causes are a host that is off on the local network, a routing mistake, or a firewall rejecting with an unreachable message.
**Usage:** "No route to host on the same subnet usually means the box is off or its IP changed."
**Related:** ARP, routing table, ICMP, network is unreachable
**Plain:** The network cannot find a way to deliver your message to that particular computer.
**Simple:** The delivery driver knows the town, but cannot get to that one house.

### network is unreachable (ENETUNREACH)
**Meaning:** The operating system has no route at all for the destination network, so the packet is not sent. Check that the interface is up with an address and default gateway, and whether IPv6 is tried without IPv6 connectivity.
**Usage:** "ENETUNREACH right after boot, the service started before the interface had a gateway."
**Related:** default route, routing table, network interface, no route to host
**Plain:** Your computer does not even know which direction to send the message, often because it is not properly connected.
**Simple:** You want to mail a letter abroad, but your village has no road leading out.

### address already in use (EADDRINUSE)
**Meaning:** A program tried to bind to an IP address and port that another socket already holds. Often an old instance is still running, or closed connections linger in TIME_WAIT and the server did not set the reuse option.
**Usage:** "EADDRINUSE on 3000, some old dev server is still hanging around."
**Related:** bind, port, TIME_WAIT, SO_REUSEADDR
**Plain:** Two programs want the same door number on a computer. Only one can have it, so the second gets an error.
**Simple:** You try to park where a car already stands. Move that car or pick another space.

### broken pipe (EPIPE)
**Meaning:** A program wrote to a connection that can no longer deliver, usually because the other side had already closed it. On Unix systems this can also raise the SIGPIPE signal, which ends the process unless it is ignored or handled.
**Usage:** "The server died with a broken pipe when a user closed the tab mid-download, ignore SIGPIPE and handle the error."
**Related:** SIGPIPE, connection reset, socket, half-open connection
**Plain:** The program keeps sending, but nobody is on the other end anymore.
**Simple:** You keep talking into the phone after your friend has already hung up.

### could not resolve host
**Meaning:** The name in an address could not be turned into an IP address, so no connection was attempted. Check the spelling, the configured DNS server, the search domain and whether a VPN is needed for internal names.
**Usage:** "curl says could not resolve host, are you sure you're on the VPN?"
**Related:** DNS, resolver, hosts file, NXDOMAIN
**Plain:** The computer could not find out which number belongs to the name you typed, so it did not know whom to contact.
**Simple:** You want to call a person, but their name is in no phone book, so you have no number to dial.

### DNS_PROBE_FINISHED_NXDOMAIN
**Meaning:** A Chrome error code saying the DNS lookup ended with the answer that the domain does not exist. Reasons include a typo, an expired or unconfigured domain, stale cached answers or a wrong DNS server.
**Usage:** "We moved the site and now get DNS_PROBE_FINISHED_NXDOMAIN, did anyone create the new record?"
**Related:** NXDOMAIN, DNS record, DNS cache, domain registration
**Plain:** Your browser asked where the website lives and was told that no website of that name exists.
**Simple:** Asking directory assistance for a shop and hearing that no shop with that name was ever listed.

### ERR_CONNECTION_REFUSED
**Meaning:** A Chrome error saying the server's address was reached but the connection to the requested port was rejected. The web server may be stopped, listening on a different port or behind a firewall that sends a rejection.
**Usage:** "Getting ERR_CONNECTION_REFUSED on the staging box, can someone check if nginx is running?"
**Related:** connection refused, web server, port 443, firewall
**Plain:** The browser found the computer that should serve the website, but it turned the browser away.
**Simple:** You arrive at a shop and the door is locked. The building is there, but nobody is serving.

### ERR_NAME_NOT_RESOLVED
**Meaning:** A Chrome error saying the host name could not be translated into an IP address. Besides a nonexistent domain, it can mean the DNS server is unreachable or the local resolver settings are broken.
**Usage:** "ERR_NAME_NOT_RESOLVED for every site, so it's the resolver, not the website."
**Related:** DNS lookup, resolver, flush DNS, could not resolve host
**Plain:** The browser could not turn the website's name into the number it needs to connect.
**Simple:** You have a friend's name but cannot look up their address, so you cannot drive there.

### destination host unreachable
**Meaning:** A ping result meaning no path or local answer exists for the target. If it comes from your own address, your machine could not find the host or a gateway. If it comes from a router, that router had no way to deliver the packet.
**Usage:** "Look at who sent the destination host unreachable, it's our own PC, so ARP got no answer."
**Related:** ping, ICMP, ARP, routing table
**Plain:** A reply saying your test message could not be delivered, and the reply tells you who gave up.
**Simple:** A letter comes back stamped "cannot deliver", and the stamp shows which post office sent it back.

### request timed out (ping)
**Meaning:** Ping sent an echo request and got no reply in time. The host may be down or the path broken, but many firewalls also discard ping while other services still work, so confirm with a port test.
**Usage:** "Request timed out doesn't mean it's dead, try port 443 before you panic."
**Related:** ping, ICMP, firewall, port test
**Plain:** A test message got no answer. The other computer might be off, or it might simply ignore this kind of message.
**Simple:** Nobody answers your knock. They may be out, or they may just not open for knocks.

### TTL expired in transit
**Meaning:** A router dropped a packet because its time to live counter reached zero and sent back an ICMP message. Seeing it for a normal destination usually points to a routing loop.
**Usage:** "TTL expired in transit and the traceroute bounces between two hops, that's a loop."
**Related:** TTL, routing loop, traceroute, ICMP
**Plain:** A message passed through so many network stations that it was thrown away, usually because it kept going in circles.
**Simple:** A parcel shuttled between two depots until a rule says to stop forwarding it.

### IP address conflict (duplicate IP)
**Meaning:** Two devices on the same network use one IP address, so replies reach one or the other unpredictably. It often happens when a fixed address is set inside the range the DHCP server hands out.
**Usage:** "The printer drops off randomly, I think someone gave it an IP from the DHCP pool."
**Related:** DHCP, static IP, ARP table, address pool
**Plain:** Two devices claim the same network address, so messages get mixed up between them.
**Simple:** Two houses on one street with the same number. The mail lands at one or the other.

### limited connectivity
**Meaning:** A Windows status saying the adapter is connected but got no usable network configuration, often because DHCP did not answer. The machine then typically has a self-assigned address starting with 169.254 and reaches only local devices.
**Usage:** "Limited connectivity and a 169.254 address, the DHCP server isn't answering."
**Related:** DHCP, APIPA, link-local address, ipconfig
**Plain:** Your computer is plugged in or on Wi-Fi, but was never given a proper address, so it cannot get very far.
**Simple:** You are inside the office but never received an employee badge, so most doors stay shut.

### ipconfig
**Meaning:** A Windows command that lists each network adapter's IP address, subnet mask and default gateway. With /all it also shows hardware addresses, DNS servers and DHCP details, so it is the usual first look at a connection problem.
**Usage:** "Run ipconfig /all and send me the output, I want to see which DNS server you got."
**Related:** ip addr, default gateway, subnet mask, DHCP
**Plain:** A Windows command that shows your computer's network settings, such as its address and which box it sends traffic through.
**Simple:** Looking at the label on your own mailbox before complaining that letters don't arrive.

### ipconfig /release, /renew and /flushdns
**Meaning:** Three Windows repairs. /release gives up the DHCP address, /renew asks for a new one and /flushdns empties the local name cache so names are looked up again.
**Usage:** "The record changed an hour ago, do an ipconfig /flushdns and try again."
**Related:** DHCP lease, DNS cache, TTL, ipconfig
**Plain:** Commands that make Windows ask for a fresh network address or forget remembered website addresses.
**Simple:** Tearing an old page out of your address book so you have to look the number up again.

### route table command (route print, ip route)
**Meaning:** Printing the routing table to see which interface and next hop the computer uses for each destination. The most specific matching entry wins, so an unexpected VPN or container route often explains traffic going the wrong way.
**Usage:** "route print shows a second default route with a lower metric, that's why traffic goes out the wrong adapter."
**Related:** routing table, metric, longest prefix match, next hop
**Plain:** A way to see the computer's list of directions, saying where to send data for each destination.
**Simple:** A signpost at a crossroads: you read it to learn why trucks keep turning left.

### arp -a
**Meaning:** A command that prints the ARP cache: IPv4 addresses on the local network and the hardware addresses the machine has learned for them. It helps spot duplicate addresses, wrong devices and missing neighbors.
**Usage:** "Run arp -a and see which hardware address answers for the gateway."
**Related:** ARP, MAC address, ARP cache, IP address conflict
**Plain:** It lists the nearby devices your computer has recently talked to, with their network address and built-in hardware number.
**Simple:** A note of which neighbor lives behind which door number, written down the last time you met them.

### lsof -i
**Meaning:** A Unix command that lists open network connections and listening ports with the process that owns each. Adding a port, as in lsof -i :8080, shows who occupies it. Seeing other users' processes needs elevated rights.
**Usage:** "lsof -i :8080 and kill whatever is still holding it."
**Related:** netstat, ss, process ID, address already in use
**Plain:** A command that tells you which program is using which network door on your computer.
**Simple:** Asking the front desk who is sitting in meeting room 8080 right now.

### pathping
**Meaning:** A Windows command that first traces the route to a target and then pings each hop repeatedly for a while, reporting delay and loss per hop. It helps locate where along the path packets go missing.
**Usage:** "Leave pathping running and see at which hop the loss starts."
**Related:** tracert, ping, packet loss, hop
**Plain:** A Windows tool that checks every stop on the way to a server and shows where messages get lost or slowed.
**Simple:** Sending many parcels along a route and counting at each depot how many made it there.

### Test-NetConnection
**Meaning:** A PowerShell command that tests reaching a host. Without a port it pings, and with -Port it tries a TCP connection and reports whether it succeeded, along with the address and interface used.
**Usage:** "Use Test-NetConnection with -Port 1433 to see if the database is reachable from there."
**Related:** ping, TCP port, PowerShell, port test
**Plain:** A Windows command that checks whether another computer answers, and whether a particular service on it accepts connections.
**Simple:** Before driving over, you check that the shop is there and that its side entrance opens.

### telnet port test
**Meaning:** Using the telnet client to open a TCP connection to a host and port just to see whether it is accepted. It is only a connectivity check, and tools such as nc do it more cleanly.
**Usage:** "Telnet to port 25 and see if you get a greeting."
**Related:** netcat, TCP, banner grabbing, Test-NetConnection
**Plain:** An old trick where a very simple chat program is used to check whether a service answers.
**Simple:** Knocking on one particular door just to hear whether anyone says hello.

### host command
**Meaning:** A small Unix command-line tool that looks up DNS information, such as the addresses of a name, its mail servers or the name belonging to an IP address. Its output is shorter than that of dig.
**Usage:** "Just run host on the domain and tell me which address comes back."
**Related:** dig, nslookup, DNS record, reverse lookup
**Plain:** A short command that asks the internet's name directory which address belongs to a website name.
**Simple:** A quick call to directory assistance: you give a name and get the number back.

### nmcli and NetworkManager
**Meaning:** NetworkManager is a service on many Linux distributions that manages wired, Wi-Fi, VPN and mobile connections as saved profiles. nmcli is its command-line client for listing, creating and activating them.
**Usage:** "Use nmcli to set the static address, if you edit the files by hand NetworkManager may overwrite them."
**Related:** netplan, systemd-networkd, connection profile, Wi-Fi
**Plain:** The part of Linux that takes care of getting you online, and the typed command to control it.
**Simple:** A house manager who remembers every Wi-Fi password, plus the intercom you use to give them orders.

### netplan
**Meaning:** Ubuntu's network configuration tool. Settings are written as YAML files under /etc/netplan and handed to NetworkManager or systemd-networkd, and netplan try applies them with an automatic rollback if you do not confirm.
**Usage:** "One wrong indent in the netplan file and the server comes up without a network."
**Related:** YAML, systemd-networkd, NetworkManager, static IP
**Plain:** On Ubuntu Linux you describe in a text file how the computer should connect, and netplan puts it into effect.
**Simple:** A written seating plan that staff follow to arrange the room, instead of you moving every chair.

### systemd-resolved
**Meaning:** A Linux service that handles name lookups for local programs, caching answers and choosing DNS servers per network interface. It commonly listens on 127.0.0.53, and resolvectl shows which servers are really in use.
**Usage:** "resolv.conf just says 127.0.0.53, run resolvectl status to see the real DNS servers."
**Related:** resolv.conf, DNS resolver, resolvectl, DNS cache
**Plain:** A background helper on Linux that finds the address behind a website name and remembers it for a while.
**Simple:** A secretary who looks up phone numbers for the whole office and keeps recent ones on a notepad.

### netsh
**Meaning:** A Windows command-line tool for viewing and changing network settings, including adapters, Wi-Fi profiles, firewall rules, port forwarding with portproxy and resets of the network stack. Many changes need an administrator prompt.
**Usage:** "You can export the Wi-Fi profile with netsh and import it on the other laptop."
**Related:** PowerShell, Windows Firewall, Winsock, ipconfig
**Plain:** A powerful Windows command for network settings that you cannot easily reach through the normal menus.
**Simple:** The maintenance panel behind the wall, with switches the front panel does not show.

### winsock reset
**Meaning:** The command netsh winsock reset restores the Windows socket catalog to its default, removing add-ons that software left behind. It fixes some cases where programs cannot connect although the link works, and needs a restart.
**Usage:** "After removing that old VPN client, a winsock reset got the browser online again."
**Related:** netsh, Winsock, socket, network stack
**Plain:** A repair that puts the part of Windows that programs use to talk to the network back to its factory state.
**Simple:** Restoring a phone's settings after an app messed them up, while your photos and files stay.

### localhost refused to connect
**Meaning:** A browser message meaning nothing on your own machine accepted the connection on that port. The development server is usually stopped, crashed, on another port, or listening only on IPv6 or only on IPv4.
**Usage:** "Localhost refused to connect, the dev server crashed, scroll up in the terminal."
**Related:** localhost, development server, port, connection refused
**Plain:** Your browser tried to reach a website running on your own computer, and nothing there was answering.
**Simple:** You call your own extension at work, but you never plugged in the phone.

### binding to 0.0.0.0 vs 127.0.0.1
**Meaning:** A server bound to 127.0.0.1 accepts connections only from the same machine. Bound to 0.0.0.0 it listens on every IPv4 interface, so other devices and container port mappings can reach it, subject to the firewall.
**Usage:** "Inside the container it has to bind to 0.0.0.0, otherwise the published port leads nowhere."
**Related:** localhost, network interface, port mapping, firewall
**Plain:** A program can take visitors only from its own computer, or from anyone who can reach that computer over the network.
**Simple:** A shop with only an inside door for staff, compared with one that also opens to the street.

### firewall blocking a port
**Meaning:** The service is running and listening, but a firewall on the host, router or cloud platform drops or rejects packets for its port. Compare a local test with a remote one, then check every rule set on the path.
**Usage:** "It works on the server itself but not from outside, so something is blocking the port."
**Related:** firewall rule, security group, port scan, connection timed out
**Plain:** The program is ready for visitors, but a guard in between does not let them through.
**Simple:** The shop is open, but a security guard at the mall entrance turns your customers away.

### slow internet (bottleneck search)
**Meaning:** Finding which part limits speed by testing separately: a wired test against Wi-Fi, the line against the plan, one server against several, and latency under load. Background uploads and weak radio signals are frequent causes.
**Usage:** "Plug in with a cable first, if it's fast then, the problem is the Wi-Fi."
**Related:** speed test, bandwidth, Wi-Fi interference, bufferbloat
**Plain:** Testing piece by piece to find out which part makes the internet feel slow.
**Simple:** Water dribbles from the tap, so you check the tap, then the hose, then the main pipe.

### intermittent connection (link flapping)
**Meaning:** A link or connection that repeatedly drops and comes back, shown in device logs as a port going up and down. Bad cables, faulty transceivers, power saving, duplex settings or weak radio are typical causes.
**Usage:** "The uplink flapped forty times overnight, swap the cable and the transceiver."
**Related:** route flapping, CRC errors, transceiver, syslog
**Plain:** The connection keeps cutting out and returning, which is harder to track down than one that is simply dead.
**Simple:** A lamp with a loose wire that flickers whenever someone walks past.

### packet drops
**Meaning:** Packets discarded by a device or host because a queue is full, the frame is damaged or a filter rejects it. Interface and firewall counters show which, and TCP reacts to loss by slowing down.
**Usage:** "The output drop counter keeps climbing during backups, that port is oversubscribed."
**Related:** packet loss, congestion, interface counters, tail drop
**Plain:** Some pieces of data get thrown away on the way, so they have to be sent again or are simply missing.
**Simple:** A mail room with a full inbox tray: new letters that don't fit end up in the bin.

### CRC errors
**Meaning:** Received frames whose checksum does not match their contents, so the device discards them. A rising count points to a physical problem such as a damaged cable, bad connector, dirty fiber or electrical interference.
**Usage:** "Port 12 is full of CRC errors, reseat the fiber and clean the connector."
**Related:** frame check sequence, interface counters, transceiver, duplex mismatch
**Plain:** Data arrives scrambled, the receiver notices and throws it out. The usual suspect is the cable or plug.
**Simple:** A scratched letter where the word count noted on the envelope no longer matches the page.

### runts and giants
**Meaning:** Interface counters for Ethernet frames outside the allowed size. Runts are shorter than the 64-byte minimum, often from collisions or faulty hardware. Giants exceed the maximum, often because jumbo frames or extra tags reach a port not set for them.
**Usage:** "We see giants on the storage port, someone enabled jumbo frames on only one end."
**Related:** Ethernet frame, MTU, jumbo frame, interface counters
**Plain:** Counters for data packages too small or too big to be valid, which hints at a fault or a mismatched setting.
**Simple:** A sorting machine rejects both tiny scraps and oversized boxes, and keeps a tally of each.

### late collision
**Meaning:** An Ethernet collision detected after the first 64 bytes of a frame were already sent. On half duplex links it signals a duplex mismatch, an over-long cable or faulty hardware, and it should never appear on a healthy full duplex link.
**Usage:** "Late collisions on that port, one side is probably forced to full while the other fell back to half."
**Related:** duplex mismatch, half duplex, auto-negotiation, CSMA/CD
**Plain:** Two devices talk over each other unusually late in a message, which tells you the line is set up wrong.
**Simple:** Someone cuts in at the end of your long sentence, long after they should have noticed you were speaking.

### network latency spike (lag spike)
**Meaning:** A short, sudden rise in delay on an otherwise normal connection. Causes include a burst filling a router's queue, Wi-Fi retransmissions or channel scans and route changes, and averages often hide it.
**Usage:** "Average ping is fine, but there's a lag spike every minute, probably the Wi-Fi scanning."
**Related:** jitter, bufferbloat, latency percentile, ping
**Plain:** For a moment everything sent over the network takes much longer, so games stutter and calls break up.
**Simple:** A smooth highway drive with one sudden jam that clears a few moments later.

### network baseline
**Meaning:** Recorded normal values for a network, such as typical traffic, latency, error counts and device load at different times. Without it you cannot tell whether a current reading is unusual.
**Usage:** "Is 80 percent on that link bad? Compare it with the baseline for month end."
**Related:** network monitoring, SNMP, anomaly detection, capacity planning
**Plain:** Notes on how the network behaves on an ordinary day, so you can recognize when something is off.
**Simple:** Knowing your usual resting pulse, so a high reading actually means something to you.

### network monitoring
**Meaning:** Continuously collecting data from devices, links and traffic through SNMP, logs, flow records and test probes, and alerting when something fails or crosses a threshold. The aim is to notice problems before users report them.
**Usage:** "Add the new switches to network monitoring before they go live."
**Related:** SNMP, syslog, NetFlow, alerting
**Plain:** Software keeps watching the network day and night and raises a warning when something goes wrong.
**Simple:** A smoke detector that stays alert so you don't have to keep sniffing the air.

### SNMP trap and polling
**Meaning:** The two ways a monitoring system learns about devices over SNMP. Polling means the server asks for values at intervals. A trap is a message the device sends on its own when something happens, faster but usually unacknowledged, so it can get lost.
**Usage:** "Poll the counters every minute and use traps for link down, so we hear about it right away."
**Related:** SNMP, MIB, inform, monitoring server
**Plain:** Either the watching system regularly asks a device how it is, or the device speaks up by itself when something happens.
**Simple:** A nurse doing rounds every hour, compared with a patient pressing the call button.

### syslog (network device logs)
**Meaning:** A standard format and protocol that routers, switches and firewalls use to send log messages, each with a severity level, to a central server. It keeps the history even when a device reboots or fails.
**Usage:** "Point the switch at the syslog server, we lost all the logs when it rebooted."
**Related:** log server, severity level, NTP, network monitoring
**Plain:** Network devices send notes about what happened to one central place, where you can search them later.
**Simple:** Every branch office mails its daily diary to headquarters, so nothing is lost if a branch burns down.

### PRTG, Zabbix and LibreNMS
**Meaning:** Monitoring tools for networks and servers that gather readings through SNMP, pings and agents or sensors, draw graphs and send alerts. PRTG is commercial, while Zabbix and LibreNMS are open source.
**Usage:** "LibreNMS found the switches by itself, and the traffic graphs were there the same afternoon."
**Related:** SNMP, network monitoring, alerting, dashboard
**Plain:** Programs that keep an eye on network equipment, show charts of how it is doing and warn you about failures.
**Simple:** A car dashboard for your network, with gauges and warning lights.

### Nagios-style check (reachability check)
**Meaning:** A small test run at intervals that reports OK, warning or critical, for example whether a host answers ping or a port accepts connections. Nagios and compatible systems can alert after repeated failures.
**Usage:** "Add a check for port 443 too, ping alone won't tell us the web server died."
**Related:** health check, Nagios, ping, alert threshold
**Plain:** An automatic test that keeps asking whether a computer or service is still there and sounds the alarm if not.
**Simple:** A night guard who rattles each door on a fixed round and reports any that don't respond properly.

### Smokeping
**Meaning:** An open source tool that probes targets with many pings at regular intervals and graphs delay, its spread and lost packets over time. It is useful for proving intermittent line problems.
**Usage:** "The Smokeping graph shows loss every evening, send that to the provider."
**Related:** ping, jitter, packet loss, network baseline
**Plain:** A program that keeps measuring how quickly places answer and draws it as a chart, so patterns become visible.
**Simple:** A weather station for your connection: one reading says little, a month of readings shows the pattern.

### NOC (network operations center)
**Meaning:** The team, and often the room, that watches a network's monitoring screens, handles alerts and tickets, fixes or escalates faults and coordinates with providers, frequently around the clock.
**Usage:** "Open a ticket with the NOC and give them the circuit ID."
**Related:** network monitoring, incident, escalation, ticketing system
**Plain:** The people whose job is to keep an eye on a network and act when something breaks, even at night.
**Simple:** An air traffic control tower, but for data connections.

### network outage
**Meaning:** A period in which a network, link or provider service is unavailable to its users. Typical causes are cut cables, power loss, hardware failure and configuration mistakes, and redundancy limits how far it spreads.
**Usage:** "There's a network outage at the provider, our failover line is carrying the office for now."
**Related:** redundancy, uptime, failover, incident
**Plain:** A stretch of time when the connection is down and people cannot get their online work done.
**Simple:** A power outage, but for the internet.

### root cause in network incidents
**Meaning:** The underlying reason an outage happened, as opposed to the visible symptom. Finding it means building a timeline from logs, monitoring and recent changes, and asking why safeguards did not catch the fault.
**Usage:** "Rebooting the core switch fixed it, but we still don't have a root cause."
**Related:** postmortem, change log, syslog, incident timeline
**Plain:** Working out what really started the trouble, so the same thing does not happen again.
**Simple:** Mopping the floor is not enough. You find the leaking pipe above it.

### BGP outage
**Meaning:** A failure caused by wrong or withdrawn route announcements between networks. If a network stops announcing its prefixes, or another announces them falsely, traffic cannot find it although its servers run.
**Usage:** "The servers are fine, it's a BGP outage and our prefixes aren't visible anymore."
**Related:** BGP, prefix, route leak, route filtering
**Plain:** The internet's directions get wrong or vanish, so people cannot find a service that is still running.
**Simple:** Someone removes every road sign to a town. The town is fine, but nobody can drive there.

### change window rollback (commit confirmed)
**Meaning:** A safeguard for remote changes: the device applies the new configuration and reverts automatically unless the engineer confirms in time. Juniper calls it commit confirmed, and several other vendors offer a similar revert timer.
**Usage:** "Use commit confirmed on that router, it's two hundred kilometers away."
**Related:** maintenance window, configuration backup, out-of-band management, rollback
**Plain:** If a remote change cuts you off, the device undoes it by itself after a few minutes.
**Simple:** A new screen setting that jumps back unless you click "keep", in case the picture went black.

### configuration backup
**Meaning:** A saved copy of a router's, switch's or firewall's settings, kept outside the device and ideally versioned. It lets you replace failed hardware quickly and see what changed before a problem started.
**Usage:** "Pull a configuration backup before you touch the ACLs."
**Related:** running config, version control, disaster recovery, network automation
**Plain:** A copy of a network box's settings stored somewhere safe, so you don't set up a replacement from memory.
**Simple:** A spare copy of your house key, kept at a friend's place instead of inside the house.

### running config vs startup config
**Meaning:** On many network devices the running configuration is what is active in memory, and the startup configuration is what loads after a restart. Changes are lost at reboot unless the running one is saved to startup.
**Usage:** "Did you write the running config to startup? The switch forgot everything after the power outage."
**Related:** configuration backup, NVRAM, reload, CLI mode
**Plain:** Settings take effect at once, but the device only remembers them after a restart if you save them.
**Simple:** Typing a document and closing without saving: it was on screen, but it is gone tomorrow.

### CLI mode (enable, configure terminal)
**Meaning:** The levels of a router or switch command line, as in Cisco IOS. User mode allows basic viewing, enable gives privileged mode and configure terminal enters configuration mode. The prompt shows which level you are in.
**Usage:** "You're still in user mode, type enable and then configure terminal."
**Related:** Cisco IOS, privileged mode, show commands, console port
**Plain:** A router's typed control panel has stages: first look only, then more rights, then actually changing things.
**Simple:** A museum: visitors look, staff open the display cases, and curators rearrange what's inside.

### show commands (show ip interface brief)
**Meaning:** Read-only commands on routers and switches that display current state, such as interfaces, routes, neighbors and counters. show ip interface brief lists each interface with its address and whether it is up.
**Usage:** "Paste the show ip interface brief output, I want to see which ports are down."
**Related:** CLI mode, interface, routing table, troubleshooting
**Plain:** Commands that let you look at what a network device is doing without changing anything.
**Simple:** Reading the gauges on a machine without touching a single lever.

### firmware update (router firmware)
**Meaning:** Installing newer software on a router, switch or access point to fix bugs and security holes. Read the release notes, back up the configuration and keep power stable, since an interrupted update can leave the device unbootable.
**Usage:** "That router hasn't had a firmware update in years, patch it before someone else finds the hole."
**Related:** firmware, vulnerability, configuration backup, maintenance window
**Plain:** Giving your network box its newest built-in software, so known faults and weak spots get fixed.
**Simple:** Having the lock maker replace a part that burglars learned to open.

### factory reset (router reset)
**Meaning:** Erasing a router's settings back to the shipped state, often by holding a recessed button. Wi-Fi name, passwords, port forwards and provider login are lost, so have them ready and change the default password afterwards.
**Usage:** "Nobody knows the admin password, so we'll have to factory reset it and set it up again."
**Related:** default router password, configuration backup, provisioning, router login page
**Plain:** Wiping the Wi-Fi box back to how it came out of the package, after which you set it up again.
**Simple:** Clearing a whiteboard completely: the clutter is gone, and so is everything you wanted to keep.

### throughput test between hosts
**Meaning:** Measuring the data rate two of your own machines actually achieve, usually with iperf3 running as server on one and client on the other. It separates network limits from disk and application limits.
**Usage:** "iperf3 gets full gigabit between the two boxes, so the slow copy is the disk."
**Related:** iperf3, throughput, bandwidth, bottleneck
**Plain:** Testing how fast two computers can really send data to each other, leaving the internet out of it.
**Simple:** Timing a runner between your own two buildings to learn whether the path or the parcel packing is slow.

### loopback test
**Meaning:** Sending data out of a network port or line and feeding it straight back, with a loopback plug or a setting at the far end, to check transmit and receive and narrow down where a fault lies.
**Usage:** "Put a loopback plug in the port, if the link comes up, the card is fine and it's the cable."
**Related:** loopback plug, transceiver, physical layer, provider circuit
**Plain:** A device sends a signal to itself to check that its sending and receiving parts work.
**Simple:** Speaking into a microphone while wearing headphones, to hear whether both work.

### it's always DNS
**Meaning:** A running joke among network people, because many outages that look like something else turn out to be name lookup problems: a wrong record, a long-cached answer or an unreachable resolver. The practical advice is to check DNS early.
**Usage:** "Three hours on the load balancer, and it was a stale record. It's always DNS."
**Related:** DNS, TTL, resolver, root cause
**Plain:** A joke that when something on the network breaks, the cause is often the system that turns names into addresses.
**Simple:** Like suspecting the battery first when the remote stops working, because it so often is the battery.

### works by IP but not by name
**Meaning:** When a server answers on its IP address but not on its host name, the network path is fine and name resolution is the suspect: a missing or stale record, the wrong DNS server or an entry in the hosts file.
**Usage:** "It works by IP but not by name, check what the internal DNS returns."
**Related:** DNS, hosts file, DNS cache, nslookup
**Plain:** You can reach a computer by its number but not by its name, so the name lookup is what is broken.
**Simple:** Your friend's number works when typed in, but the contact saved under their name holds an old one.
